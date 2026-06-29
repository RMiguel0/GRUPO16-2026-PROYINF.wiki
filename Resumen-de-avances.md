
# Resumen de avance por Historia de Usuario

En esta sección se resume el avance realizado en las historias de usuario trabajadas durante el desarrollo del proyecto. Para cada HU se indica la fecha aproximada de trabajo, el tiempo aproximado invertido y un resumen general del resultado obtenido.

---

## HU 011 — Carga inicial y extracción OCR de documentos obligatorios post-simulación

**Issue asociada:** #11  
**Story Points:** 8 SP  
**Avance para hitos:** hito 3 y 5  
**Estado:** Avance funcional implementado   

**Avance realizado:**  
Se avanzó en la implementación del flujo de carga de documentos obligatorios para la solicitud de crédito. Se integró el procesamiento OCR/PDF para extraer información desde documentos como cédula de identidad, certificado AFP, informe CMF, liquidaciones de sueldo y antecedentes laborales. Además, se incorporó una revisión manual para que el usuario pueda corregir datos incompletos o mal extraídos.

**Resumen del resultado:**  
La HU cuenta con un flujo funcional para cargar, procesar y revisar documentos. El sistema permite extraer datos automáticamente y corregirlos manualmente cuando sea necesario. Queda pendiente seguir validando casos borde del OCR y distintos formatos de documentos.

_Detalles del avance en los comentarios de [HU 011](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/11)_

---

## HU 008 — Guardado de datos financieros

**Issue asociada:** #8  
**Story Points:** 3 SP  
**Avance para hitos:** hito 4  
**Estado:** Implementada  

**Avance realizado:**  
Se implementó el guardado persistente de datos financieros y documentos asociados al usuario. Esto permite reutilizar la información previamente cargada en nuevas simulaciones o solicitudes de crédito, evitando que el usuario tenga que volver a ingresar los mismos datos.

**Resumen del resultado:**  
La HU quedó implementada. El sistema permite guardar, recuperar y reutilizar información financiera del usuario. Además, se mantiene la posibilidad de editar manualmente los datos cuando estos estén incompletos o requieran actualización.

_Detalles del avance en los comentarios de [HU 008](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/8)_

---

## HU 009 — Panel de Estado Financiero / Mi Cuenta

**Issue asociada:** #9  
**Story Points:** 5 SP  
**Avance para hitos:** hito 4  
**Estado:** Avance funcional  

**Avance realizado:**  
Se desarrolló una primera versión del área privada del usuario. Esta sección permite acceder a información asociada a la cuenta, separando el flujo privado del usuario respecto al simulador público. Se incorporaron vistas como “Mis Créditos” y “Mis Documentos”, junto con mejoras de navegación dentro del perfil.

**Resumen del resultado:**  
La HU cuenta con una base funcional del panel privado. El usuario puede revisar secciones asociadas a sus documentos y créditos. Como trabajo pendiente, se debe fortalecer la conexión de “Mis Créditos” con créditos reales almacenados en la base de datos.

_Detalles del avance en los comentarios de [HU 009](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/9)_


---

## HU 007 — Oferta personalizada de crédito

**Issue asociada:** #7  
**Story Points:** 8 SP  
**Avance para hitos:** hito 4  
**Estado:** Avance funcional implementado  

**Avance realizado:**  
Se implementó la recomendación personalizada de crédito. El sistema utiliza antecedentes financieros del usuario para generar una sugerencia de monto, plazo, cuota estimada, probabilidad de aprobación y carga financiera. También se incorporó el manejo de casos donde faltan documentos o datos suficientes para calcular la recomendación.

**Resumen del resultado:**  
La HU cuenta con una recomendación personalizada funcional en base a la información financiera disponible del usuario. El sistema puede entregar una oferta sugerida o indicar que faltan antecedentes para calcularla. Queda pendiente validar con mayor profundidad la consistencia de la recomendación y su integración completa con el flujo final de aprobación.

_Detalles del avance en los comentarios de [HU 007](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/7)_

---

## HU 010 — Firma digital de contratos de crédito

**Issue asociada:** #10  
**Story Points:** 3 SP  
**Avance para hitos:** hito 5  
**Estado:** Implementada  

**Avance realizado:**
Se implementó el soporte para la firma digital de contratos de crédito, permitiendo que el usuario revise y formalice su solicitud de manera completamente digital. Para esto, se creó la tabla `signed_contracts`, encargada de almacenar la información asociada a cada firma, incluyendo datos del firmante, fecha de firma, evidencia técnica como `ip_address` y `user_agent`, y un hash SHA-256 de la firma como respaldo de integridad.


**Resumen del resultado:**
La HU quedó implementada. El sistema permite registrar contratos firmados digitalmente, asociando la firma a la identidad del usuario, la fecha del evento y evidencia técnica del proceso. Con esto, se entrega trazabilidad y respaldo al flujo de formalización digital de la solicitud de crédito.

_Detalles del avance en los comentarios de [HU 010](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/10)_
