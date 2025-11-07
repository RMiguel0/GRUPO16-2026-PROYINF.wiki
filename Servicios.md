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

# API
