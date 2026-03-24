# Análisis del Cumplimiento de los Objetivos del Proyecto

En esta sección se presenta un contraste directo entre los objetivos iniciales trazados para el producto y la realidad actual del desarrollo. 

Debido a contingencias técnicas recientes vinculadas a la caducidad de servicios de terceros (APIs), algunos objetivos que fueron alcanzados funcionalmente en iteraciones previas hoy se encuentran en un estado de degradación técnica o refactorización. A continuación, se detalla el estado de los objetivos principales desarrollados:

---

### 📷 Objetivo 1: Autocompletado mediante OCR (HU 003)
> [cite_start]**Objetivo Definido:** Implementar una funcionalidad de llenado automático de datos personales en el simulador digital de préstamos, mediante tecnologías OCR, con el fin de reducir el tiempo de ingreso manual y mejorar la experiencia del usuario. [cite: 3]
> [cite_start]**Criterio de Éxito:** Dar la opción al momento de llenar los datos apuntar con la cámara al documento (ej: carnet) y se llene automáticamente las casillas correspondientes. [cite: 4]

* **Estado Actual:** `Cumplido con degradación técnica (Fix needed)`
* **Análisis vs. Logrado:** La funcionalidad fue desarrollada y el criterio de éxito se alcanzó exitosamente en etapas tempranas. El sistema era capaz de procesar el documento y autocompletar la información. Sin embargo, actualmente el módulo se encuentra inoperativo debido a la expiración de la API de OCR (Reconocimiento Óptico de Caracteres). El objetivo se considera cumplido a nivel de desarrollo de la lógica interna, pero requiere una refactorización (*Fix needed*) para integrar un nuevo proveedor de servicios y restaurar su operatividad en el entorno de producción.

---

### 🗂️ Objetivo 4: Historial de Simulaciones (HU 002)
> [cite_start]**Objetivo Definido:** Diseñar una funcionalidad que registre y muestre el historial de simulaciones anteriores de préstamos, incluyendo cuotas, tasas de interés y meses de gracia, con el fin de facilitar la comparación entre opciones y mejorar la toma de decisiones del usuario. [cite: 12, 13]
> [cite_start]**Criterio de Éxito:** la implementación de un historial de simulaciones que ha hecho el usuario, incluyendo los datos ingresados (cuantas cuotas, taza de interés, meses de gracia). [cite: 14, 15]

* **Estado Actual:** `Cumplido y Operativo (Working 100%)`
* **Análisis vs. Logrado:** Este objetivo se cumplió a cabalidad y se mantiene totalmente estable en la versión actual del sistema. La funcionalidad de persistencia de datos opera de manera correcta, permitiendo al usuario revisar su historial exacto y contrastar sus simulaciones previas, aportando directamente al valor central del producto.

---

### 📊 Objetivo 5: Contraste con el Mercado (HU 005)
> [cite_start]**Objetivo Definido:** Diseñar una funcionalidad que permita contrastar las condiciones del simulador de préstamos con las de otros sistemas disponibles en el mercado, considerando variables como tasas de interés, plazos de pago y requisitos de postulación, con el fin de ofrecer al usuario una perspectiva comparativa que facilite su decisión. [cite: 16, 17, 18]
> [cite_start]**Criterio de Éxito:** Mostrar en la simulación como sería la comparación de la simulación de otros sistemas con los mismos datos ingresados. [cite: 19]

* **Estado Actual:** `Bloqueado / En Evaluación de Baja (Fix needed / Possible Deprecation)`
* **Análisis vs. Logrado:** A nivel de código base, la estructura para comparar opciones bancarias fue implementada. No obstante, al igual que en el Objetivo 1, el servicio externo (API) que alimentaba los datos del mercado se encuentra fuera de servicio. Debido a la alta complejidad y los costos asociados de encontrar un nuevo proveedor de datos bancarios en tiempo real, esta funcionalidad no solo necesita una reparación (*Fix needed*), sino que el equipo está evaluando formalmente su eliminación del alcance final del proyecto (*Deprecation*) para priorizar la estabilidad del resto del sistema.