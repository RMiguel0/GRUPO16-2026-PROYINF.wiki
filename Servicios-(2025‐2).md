# API Google Cloud Vision:
## 🌐 Base URL
- **Local:** `http://localhost:3000`  
- **Desde Docker (frontend):** `http://api:3000`

---

## ⚙️ Endpoints Principales

| Método | Ruta | Descripción |
|:--:|:--|:--|
| **GET** | `/api/health` | Verifica el estado del servicio. |
| **POST** | `/api/ocr` | Extrae *RUT/RUN* y *nombre completo* desde una imagen. |
| **POST** | `/api/applications` | Crea una solicitud de crédito y devuelve la preevaluación. |
| **POST** | `/api/otp/send` | Envía un código OTP por correo (SendGrid). |
| **POST** | `/api/otp/verify` | Valida un código OTP. |

---

## 🧾 Descripción de Servicios

### 🔹 `/api/ocr` – Reconocimiento de documento (Google Vision)

**Entrada:**  
`multipart/form-data` con campo `file` (imagen `.jpg`, `.png`, etc.)

**Salida:**
```json
{
  "identification": "21.832.633-1",
  "fullName": "VICTOR ALONSO CÁRDENAS QUINTEROS",
  "rawText": "...",
  "linesDbg": ["RUN 21.832.633-1", "NOMBRES", "VÍCTOR ALONSO"]
}
```

**Errores:**  
`400` archivo faltante │ `500` error OCR.

---
## 🧠 Ejemplo de uso desde el Frontend

```js
// src/utils/ocrService.js
export async function extractTextFromImage(file) {
  const fd = new FormData();
  fd.append('file', file);

  const resp = await fetch(`${import.meta.env.VITE_API_URL}/api/ocr`, {
    method: 'POST',
    body: fd,
  });

  if (!resp.ok) throw new Error(`OCR ${resp.status}`);
  return await resp.json(); // { identification, fullName, rawText }
}
```

```js
// Uso dentro de un componente React
async function handleImageUpload(event) {
  const file = event.target.files?.[0];
  if (!file) return;

  try {
    const result = await extractTextFromImage(file);
    console.log("✅ OCR resultado:", result);
  } catch (err) {
    console.error("❌ OCR Error:", err);
  }
}
```

---

## ⚡ Variables de Entorno Clave

| Variable | Descripción | Ejemplo |
|:--|:--|:--|
| `PORT` | Puerto del servidor backend | `3000` |
| `CORS_ORIGIN` | Origen permitido para peticiones del frontend | `http://localhost:5173` |
| `DATABASE_URL` | Conexión a base de datos (PostgreSQL stub) | `postgres://banco:banco@db:5432/banco` |
| `GOOGLE_APPLICATION_CREDENTIALS` | Ruta a la credencial JSON de Google Vision | `./keys/round-legacy-477423.json` |
---

## 🌍 Códigos de Estado Más Relevantes

| Código | Descripción | Caso de uso |
|:--:|:--|:--|
| **200** | OK | Petición procesada correctamente |
| **201** | Created | Solicitud o recurso generado |
| **400** | Bad Request | Datos inválidos o incompletos |
| **500** | Internal Server Error | Error interno del servidor o OCR |

---

## 🧩 Tecnologías Utilizadas

- **Backend:** Node.js + Express + Google Vision API  
- **Frontend:** React + Vite + Supabase  
- **Infraestructura:** Docker Compose (`api`, `web`, `db`)

---

# API OTP (Verificación por Correo)

## 🌐 Base URL
- **Local:** `http://localhost:3000`  
- **Desde Docker (frontend):** `http://api:3000`

---

## ⚙️ Endpoints Principales

| Método | Ruta | Descripción |
|:--:|:--|:--|
| **GET** | `/api/health` | Verifica el estado del servicio. |
| **POST** | `/api/otp/send` | Genera y envía un código OTP (6 dígitos) al email indicado usando SendGrid. |
| **POST** | `/api/otp/verify` | Valida el código OTP enviado previamente para ese email. |

---

## 🧾 Descripción de Servicios

### 🔹 `/api/otp/send` – Envío de código OTP

**Entrada (`application/json`):**
```json
{
  "email": "usuario@ejemplo.com"
}
```

**Salida – éxito (`200 OK`):**
```json
{
  "success": true
}
```

> **Nota (solo en desarrollo):** el backend puede incluir `code` para facilitar pruebas:
```json
{ "success": true, "code": "123456" }
```

**Errores:**
- `400 Bad Request`
  ```json
  { "success": false, "error": "invalid_email" }
  ```
- `502 Bad Gateway` *(fallo proveedor/credencial)*
  ```json
  { "success": false, "error": "provider_unavailable" }
  ```

**Comportamiento:**
- Genera OTP de **6 dígitos** con **vigencia de 10 min**.
- Persiste `{ email, code, expiresAt }` en memoria del proceso (para producción usar Redis/DB con TTL).
- Envía un correo con asunto `[[APP_NAME]] Tu código de verificación` desde `MAIL_FROM` vía **SendGrid Web API**.

**Ejemplo cURL:**
```bash
curl -X POST http://localhost:3000/api/otp/send   -H "Content-Type: application/json"   -d '{"email":"usuario@ejemplo.com"}'
```

---

### 🔹 `/api/otp/verify` – Verificación de código OTP

**Entrada (`application/json`):**
```json
{
  "email": "usuario@ejemplo.com",
  "code": "123456"
}
```

**Salida – éxito (`200 OK`):**
```json
{ "success": true }
```

**Errores:**
- `400 Bad Request` (faltan campos)
  ```json
  { "success": false, "error": "missing_params" }
  ```
- `404 Not Found` (no hay OTP vigente para ese email)
  ```json
  { "success": false, "error": "not_found" }
  ```
- `410 Gone` (OTP expirado)
  ```json
  { "success": false, "error": "expired" }
  ```
- `401 Unauthorized` (código incorrecto)
  ```json
  { "success": false, "error": "mismatch" }
  ```

**Ejemplo cURL:**
```bash
curl -X POST http://localhost:3000/api/otp/verify   -H "Content-Type: application/json"   -d '{"email":"usuario@ejemplo.com", "code":"123456"}'
```

---

## 🧠 Ejemplo de uso desde el Frontend

```js
// src/utils/otpService.js
const BASE = import.meta.env.VITE_API_URL || 'http://localhost:3000';

export async function sendOtp(email) {
  const res = await fetch(`${BASE}/api/otp/send`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email }),
  });
  let data;
  try { data = await res.json(); } catch { throw new Error(`OTP_SEND ${res.status}`); }
  if (!res.ok || !data?.success) throw new Error(data?.error || `OTP_SEND ${res.status}`);
  return data;
}

export async function verifyOtp(email, code) {
  const res = await fetch(`${BASE}/api/otp/verify`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, code }),
  });
  let data;
  try { data = await res.json(); } catch { throw new Error(`OTP_VERIFY ${res.status}`); }
  if (!res.ok || !data?.success) throw new Error(data?.error || `OTP_VERIFY ${res.status}`);
  return data;
}
```

---

## ⚡ Variables de Entorno Clave

| Variable | Descripción | Ejemplo |
|:--|:--|:--|
| `PORT` | Puerto del backend | `3000` |
| `CORS_ORIGIN` | Origen permitido (frontend) | `http://localhost:5173` |
| `SENDGRID_API_KEY` | API Key de SendGrid (Web API) | `SG.xxxxxx` |
| `MAIL_FROM` | Remitente verificado en SendGrid | `no-reply@tu-dominio.com` |
| `APP_NAME` | Nombre visible en el correo | `Grupo Estructura` |
| `OTP_TTL_MINUTES` *(opcional)* | Minutos de validez del OTP | `10` |

---

## 🌍 Códigos de Estado Más Relevantes

| Código | Descripción | Caso de uso |
|:--:|:--|:--|
| **200** | OK | Envío/validación correcta |
| **400** | Bad Request | Email inválido / faltan campos |
| **401** | Unauthorized | Código OTP incorrecto |
| **404** | Not Found | No hay OTP activo para ese email |
| **410** | Gone | OTP expirado |
| **502** | Bad Gateway | Error del proveedor (SendGrid) |
| **500** | Internal Server Error | Error inesperado del servidor |

---

## 🧩 Tecnologías Utilizadas

- **Backend:** Node.js + Express + **SendGrid Web API**  
- **Frontend:** React + Vite  
- **Infraestructura:** Docker Compose (`api`, `web`, `db`)
