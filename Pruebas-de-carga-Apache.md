# Pruebas de Carga con Apache JMeter

## Herramienta utilizada

**Apache JMeter 5.6.3** — herramienta open source de la Apache Software Foundation orientada a pruebas de rendimiento y carga sobre servicios web. Permite simular múltiples usuarios concurrentes atacando uno o más endpoints y medir métricas como tiempo de respuesta, throughput y tasa de errores.

---

## Plan de Pruebas

Se diseñaron **3 pruebas de carga** sobre los endpoints más relevantes del sistema. En todos los casos se utilizó la siguiente configuración base:

| Parámetro | Valor |
|---|---|
| URL base | `http://localhost:3000` |
| Ramp-up | 30 segundos |
| Loops | 1 |
| Umbral de tiempo de respuesta esperado | < 1000 ms (< 2000 ms para servicio ML) |

---

### Prueba 1 — Estrés de Autenticación

| Campo | Detalle |
|---|---|
| **Endpoint** | `POST /api/auth/login` |
| **Archivo** | `loadtests/prueba1_login.jmx` |
| **Usuarios concurrentes** | 100 |
| **Ramp-up** | 30 segundos |
| **Umbral** | Respuesta < 1000 ms |
| **Requiere autenticación** | No |

**Descripción:**
Simula 100 usuarios enviando sus credenciales al endpoint de login simultáneamente. Este endpoint es crítico porque todo flujo del sistema comienza aquí: un tiempo de respuesta elevado en login impacta directamente la experiencia de todos los usuarios. Internamente, el endpoint verifica credenciales contra la base de datos y genera un token de sesión usando `crypto.randomBytes(32)`, por lo que involucra tanto I/O de BD como operaciones criptográficas.

**Body enviado:**
```json
{
  "email": "testuser@example.com",
  "password": "Password123!"
}
```

**Resultado esperado:** HTTP 200 (credenciales válidas) o HTTP 401 (credenciales de prueba), ambos en menos de 1000 ms.

---

### Prueba 2 — Carga sobre el Core del Negocio ✅ *(Prueba ejecutada)*

| Campo | Detalle |
|---|---|
| **Endpoint** | `POST /api/applications` |
| **Archivo** | `loadtests/prueba2_applications.jmx` |
| **Usuarios concurrentes** | 100 |
| **Ramp-up** | 30 segundos |
| **Umbral** | Respuesta < 1000 ms |
| **Requiere autenticación** | No (endpoint público) |

**Descripción:**
Simula 100 usuarios enviando una solicitud de préstamo al mismo tiempo. Este es el endpoint central del sistema: recibe los datos del solicitante, calcula el DTI (*Debt-to-Income ratio*), el score crediticio y devuelve la decisión (`pre-approved` o `referred`). Al ser el endpoint de mayor valor de negocio, es el más relevante para una prueba de carga.

**Body enviado:**
```json
{
  "identification": "12345678-9",
  "fullName": "Juan Pérez López",
  "email": "juan.perez@example.com",
  "phone": "+56912345678",
  "monthlyIncome": 1500000,
  "employmentStatus": "employed",
  "amount": 5000000,
  "termMonths": 24,
  "interestRate": 1.5,
  "dataConsent": true
}
```

**Lógica evaluada internamente:**
```
DTI   = (amount / monthlyIncome) × 100  →  333.33%
Score = 650 + max(-100, 50 - DTI)       →  550  (mínimo 550)
Decisión = score ≥ 620 && dataConsent   →  "referred"
```

**Resultado esperado:** HTTP 201 con `applicationId` y `decision` en el body, en menos de 1000 ms.

---

### Prueba 3 — Estrés al Servicio de Recomendación ML

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /api/profile/loan-recommendation` |
| **Archivo** | `loadtests/prueba3_loan_recommendation.jmx` |
| **Usuarios concurrentes** | 50 |
| **Ramp-up** | 30 segundos |
| **Umbral** | Respuesta < 2000 ms |
| **Requiere autenticación** | Sí (Bearer token) |

**Descripción:**
Simula 50 usuarios consultando la recomendación de monto y plazo generada por el modelo de machine learning (servicio FastAPI/Python). Este endpoint es el más costoso computacionalmente porque implica una llamada inter-servicio desde el backend Node.js hacia el microservicio ML. Por este motivo se usa un umbral de 2000 ms en lugar de 1000 ms. La prueba incluye un flujo encadenado: primero realiza login automáticamente para extraer el Bearer token y luego lo inyecta en el header `Authorization` de la llamada al endpoint ML.

**Flujo encadenado:**
```
1. POST /api/auth/login  →  extrae $.token del response
2. GET  /api/profile/loan-recommendation  →  usa Bearer ${token}
```

**Resultado esperado:** HTTP 200 con la recomendación del modelo en menos de 2000 ms.

---

## Prueba Ejecutada y Resultados

### ¿Por qué se eligió la Prueba 2?

Se eligió ejecutar la **Prueba 2** (`POST /api/applications`) por las siguientes razones:

1. **Relevancia de negocio:** es el endpoint central del sistema de préstamos de consumo. Medir su comportamiento bajo carga es la información más valiosa para evaluar la robustez de la plataforma.
2. **Endpoint público:** no requiere un usuario registrado en la base de datos, lo que permite ejecutar la prueba en cualquier entorno sin configuración adicional.
3. **Procesamiento determinístico:** toda la lógica es aritmética en memoria (DTI, score, UUID), lo que produce resultados limpios y reproducibles, facilitando el análisis.
4. **Comparabilidad:** al no depender de servicios externos (BD, ML), los resultados reflejan exclusivamente el rendimiento del servidor Node.js, aislando la variable bajo prueba.

---

### Gráfico de Response Time

<img width="1096" height="562" alt="image" src="https://github.com/user-attachments/assets/3abb9989-b023-4aef-86b7-af587ce8afb5" />


> **Figura 1.** Tiempo de respuesta (ms) del endpoint `POST /api/applications` bajo 100 usuarios concurrentes con ramp-up de 30 segundos.

---

### Análisis de Resultados

| Métrica | Valor |
|---|---|
| Usuarios concurrentes | 100 |
| Duración total de la prueba | ~30 segundos |
| Tiempo de respuesta inicial (arranque) | 159 ms |
| Tiempo de respuesta estabilizado | ~11 ms |
| Umbral definido | 1000 ms |
| Requests que superaron el umbral | **0 de 100** |
| Tasa de error | 0% |

**Interpretación del gráfico:**

- **16:36:10 — 159 ms:** Los primeros usuarios llegaron al servidor en frío. El tiempo más alto se explica por el arranque de Node.js: primera conexión establecida, compilación JIT y carga de módulos en memoria. Es un comportamiento esperado y no representa un problema real de rendimiento.

- **16:36:20 — ~11 ms:** El servidor ya estaba completamente caliente. El tiempo cayó drásticamente porque `POST /api/applications` ejecuta únicamente cálculos en memoria, sin ninguna consulta a la base de datos.

- **16:36:30 — ~11 ms:** El tiempo de respuesta se estabilizó. Incluso con los 100 usuarios concurrentes activos al final del ramp-up, el servidor mantuvo un rendimiento constante de ~11 ms por request.

---

### Conclusión

El resultado esperado **se alcanzó en el 100% de los casos**. El endpoint `POST /api/applications` respondió consistentemente muy por debajo del umbral de 1000 ms bajo una carga de 100 usuarios concurrentes.

**¿Por qué se alcanzó el resultado esperado?**

La razón principal es que este endpoint **no realiza ninguna operación de I/O**: no consulta la base de datos, no llama a servicios externos y no realiza operaciones de disco. Toda la lógica consiste en aritmética de punto flotante y la generación de un UUID con `crypto.randomUUID()`, operaciones que Node.js resuelve en microsegundos. Esto hace que el endpoint sea horizontalmente escalable de forma casi lineal, pudiendo atender miles de usuarios concurrentes sin degradación significativa del tiempo de respuesta.

En contraste, se espera que la **Prueba 3** (`/api/profile/loan-recommendation`) presente mayor latencia dado que involucra una llamada inter-servicio al microservicio ML en FastAPI, donde el modelo debe procesar la solicitud antes de responder.
