## Descripción general

Se diseñaron e implementaron **4 casos de prueba unitaria** usando Python y el 
framework `unittest`. La unidad bajo prueba es un **endpoint de la API REST** 
del backend. Se eligieron dos endpoints operativos, con 2 casos cada uno.

Los scripts y capturas de pantalla se encuentran en la carpeta `backend/src/tests/` del repositorio.

---

## Endpoint 1: `POST /api/applications`

**HU asociada:** Como solicitante, quiero enviar mi solicitud de préstamo y 
recibir una decisión preliminar automática basada en mis datos financieros 
y mi consentimiento de uso de datos.

### Lógica del endpoint

El endpoint recibe los datos del solicitante y calcula:
- **DTI** (Debt-to-Income): `(monto / ingreso mensual) * 100`
- **Score**: `650 + max(-100, 50 - DTI)`
- **Decisión**: `"pre-approved"` si score ≥ 620 **y** `dataConsent = true`, 
  `"referred"` en cualquier otro caso.

### Caso 1 — Pre-aprobado con consentimiento

| Campo | Valor |
|---|---|
| **Input** | `dataConsent: true`, monto: 100.000, ingreso: 1.500.000 |
| **Contexto** | DTI bajo → score alto (≥ 620) + consentimiento otorgado |
| **Salida esperada** | HTTP `201`, `decision: "pre-approved"` |
| **Resultado** | ✅ OK |

### Caso 2 — Referido por falta de consentimiento

| Campo | Valor |
|---|---|
| **Input** | `dataConsent: false`, mismos datos del Caso 1 |
| **Contexto** | Score sigue siendo ≥ 620, pero sin consentimiento la lógica fuerza derivación |
| **Salida esperada** | HTTP `201`, `decision: "referred"` |
| **Resultado** | ✅ OK |

### Flujo de ejecución
```mermaid
flowchart TD
    A[Test runner - unittest] --> B[setUpClass\nprepara payload base\nidentificación, ingreso, monto bajo]
    B --> C[test_caso1\nPOST /api/applications\ndataConsent: true]
    B --> D[test_caso2\nPOST /api/applications\ndataConsent: false]
    C --> C1[assert status == 201]
    C1 --> C2[assert decision == 'pre-approved']
    D --> D1[assert status == 201]
    D1 --> D2[assert decision == 'referred']
```

<img width="1467" height="297" alt="image" src="https://github.com/user-attachments/assets/65f3556c-fcd7-463b-96d4-949753321f08" />

## Endpoint 2: `POST /api/otp/verify`

**HU asociada:** Como solicitante, quiero verificar mi identidad mediante un 
código OTP enviado a mi correo antes de confirmar mi solicitud de préstamo.

### Lógica del endpoint

El endpoint valida en dos etapas:
1. **Parámetros:** Si falta `email` o `code` → `400 missing_params`
2. **Store de OTPs:** Busca el email en el registro interno. Si no existe 
   (no se llamó antes a `/api/otp/send`) → `404 not_found`

### Caso 3 — Parámetros incompletos

| Campo | Valor |
|---|---|
| **Input** | Solo `email`, sin `code` |
| **Contexto** | Validación de campos obligatorios antes de consultar el store |
| **Salida esperada** | HTTP `400`, `error: "missing_params"` |
| **Resultado** | ✅ OK |

### Caso 4 — Email sin OTP registrado

| Campo | Valor |
|---|---|
| **Input** | `email` nunca usado en `/api/otp/send` + `code: "999999"` |
| **Contexto** | Clase de equivalencia: email válido pero sin OTP activo en el store |
| **Salida esperada** | HTTP `404`, `error: "not_found"` |
| **Resultado** | ✅ OK |

### Flujo de ejecución
```mermaid
flowchart TD
    A[Test runner - unittest] --> B[setUpClass\ndefine email_sin_otp\ny codigo_cualquiera]
    B --> C[test_caso3\nPOST /api/otp/verify\nsolo email sin code]
    B --> D[test_caso4\nPOST /api/otp/verify\nemail sin OTP + código 999999]
    C --> C1[assert status == 400]
    C1 --> C2[assert error == 'missing_params']
    D --> D1[assert status == 404]
    D1 --> D2[assert error == 'not_found']
```

<img width="1457" height="302" alt="image" src="https://github.com/user-attachments/assets/c2d8fcad-6a09-4425-9cc7-725eb1642ff0" />

## Resumen de resultados

| Caso | Endpoint | Resultado | Status | Error/Decisión |
|---|---|---|---|---|
| 1 | `POST /api/applications` | ✅ OK | 201 | `decision: "pre-approved"` |
| 2 | `POST /api/applications` | ✅ OK | 201 | `decision: "referred"` |
| 3 | `POST /api/otp/verify` | ✅ OK | 400 | `error: "missing_params"` |
| 4 | `POST /api/otp/verify` | ✅ OK | 404 | `error: "not_found"` |

**Total: 4/4 tests pasados.**

---

## Cómo ejecutar las pruebas

Con Docker corriendo y dependencias instaladas:

```bash
pip install requests
cd backend/src/tests
python -m unittest test_applications.py -v
python -m unittest test_otp_verify.py -v
```