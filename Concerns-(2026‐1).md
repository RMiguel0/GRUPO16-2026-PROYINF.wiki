## Concern 1: Acceso diferenciado entre simulación general y oferta personalizada

La plataforma debe permitir que cualquier usuario, registrado o no, pueda realizar simulaciones generales de crédito. Sin embargo, las recomendaciones personalizadas estarán disponibles únicamente para usuarios registrados que cuenten con información financiera actualizada. Esto implica que el flujo de recomendación personalizada debe ser distinto al flujo de simulación tradicional, ya que requiere autenticación, validación de datos y uso de antecedentes financieros del solicitante.

**Impacto en las decisiones de diseño y desarrollo:**
Este concern impacta directamente en la separación de flujos dentro del sistema. La simulación general debe diseñarse como una funcionalidad pública, rápida y sin persistencia obligatoria de datos sensibles. En cambio, la recomendación personalizada requiere autenticación, acceso al perfil del usuario, validación de información financiera y, posiblemente, almacenamiento o actualización de antecedentes. Por lo tanto, las HUs relacionadas con simulación y recomendación no deberían tratarse como un único flujo, sino como funcionalidades relacionadas, pero con requisitos distintos.

**Análisis del diseño frente al concern:**
Como la recomendación requiere una serie de condiciones antes de poder ser entregada, es necesario asegurar que se cuente con toda la información financiera del usuario y, por lo tanto, con un perfil válido para generar dicha recomendación.

**Cambios necesarios:**
Las consideraciones sobre la información existente del usuario fueron tomadas en cuenta en el desarrollo de la [HU 007](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/7). Sin embargo, es necesario realizar una corrección en el primer criterio de aceptación, con el fin de enfatizar que la recomendación personalizada corresponde a una funcionalidad distinta e independiente del simulador.

Para el desarrollo de la funcionalidad se tuvo que implementar varios cambios en la arquitectura, la principal fue un microservicio con un modelo Random Forest entrenado para ser usado como auxiliar para la recomendación, además de la creación de la tabla `processed_documents` para el almacenado persistente de la información financiera del cliente.

**Trade-offs y riesgos:**
Al hacer independientes la simulación y la recomendación, se permite que usuarios no registrados puedan realizar simulaciones. Sin embargo, esto implica que, para acceder a la función de recomendación personalizada, el usuario debe realizar una serie de acciones previas, lo que puede generar fricción y una posible pérdida de interés.

Además, con el paso del tiempo, la información del cliente puede quedar desactualizada, por lo que la recomendación entregada podría dejar de ser adecuada respecto de la situación actual del solicitante. No obstante, exigir que todos los documentos sean recientes también puede transformarse en un problema para el usuario, debido a la repetida solicitud de documentación.

---

## Concern 2: Corrección manual de datos extraídos mediante digitalización de documentos

Dado que la digitalización o escaneo de documentos puede generar resultados incompletos, erróneos o parcialmente confiables, el sistema debe permitir la revisión y edición manual de los campos extraídos. Esto asegura que la información utilizada para la evaluación crediticia y la posterior solicitud de crédito sea correcta, completa y validada por el usuario antes de continuar con el proceso.

**Impacto en las decisiones de diseño y desarrollo:**
Este concern afecta el diseño del flujo de carga y validación de documentos. No basta con implementar un módulo que extraiga información automáticamente; también se debe considerar una etapa posterior donde el usuario pueda revisar, corregir y confirmar los datos obtenidos. Esto impacta en las HUs relacionadas con carga de documentos, extracción de información, edición de datos financieros y solicitud de crédito. Además, puede requerir guardar el estado de los datos como “extraídos automáticamente”, “editados manualmente” o “confirmados por el usuario”.

**Análisis del diseño frente al concern:**
El diseño debe considerar que los datos obtenidos mediante digitalización no siempre serán completamente confiables. Por ello, es necesario que exista una etapa de revisión donde el usuario pueda verificar la información extraída desde los documentos antes de que esta sea utilizada en la evaluación crediticia o en la solicitud del crédito.

**Cambios necesarios:**
En el planteamiento y desarrollo de la [HU 011](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/11), específicamente en el tercer criterio de aceptación, ya se aborda la posibilidad de que existan datos incompletos o mal extraídos desde los documentos, incorporando la opción de corregirlos o reemplazarlos por el valor correspondiente.
Además, se creó una tabla llamada "documents" en base de datos, en la cual por cada usuario se crea un registro en la misma. Este consta de un ID_user como PK, el rut del usuario como FK (lo que facilita la obtención de documentos por usuario), y el resto de las columnas un BJSON en el que se registra toda la data con respecto al documento. Siendo esto el cambio en la arquitectura del proyecto con respecto a instancias anteriores.

**Trade-offs y riesgos:**
Al permitir la modificación de datos extraídos, se pone en duda la fiabilidad de la información, ya que el usuario podría alterar manualmente datos relevantes para la evaluación. Sin embargo, en caso contrario, se reducen las posibilidades de corregir o completar información faltante en los documentos.

La extracción de información desde documentos implica que el usuario deberá buscar y cargar los archivos PDF necesarios, lo cual requiere tiempo y esfuerzo. Aun así, este proceso permite entregar mayor respaldo y veracidad a la información utilizada en la evaluación crediticia.

---

## Concern 3: Verificación de identidad para firma y formalización del crédito

Para firmar el contrato y hacer efectivo el crédito, el sistema debe incorporar un mecanismo de verificación de identidad del solicitante, como ClaveÚnica o reconocimiento facial, según la factibilidad técnica y legal del proyecto. Esta verificación es necesaria para asegurar que la persona que solicita y firma el crédito corresponde efectivamente al titular de la operación, reduciendo riesgos de fraude y permitiendo mayor seguridad en el proceso de contratación.

**Impacto en las decisiones de diseño y desarrollo:**
Este concern impacta en la etapa final del flujo de solicitud de crédito, específicamente antes de la firma del contrato y la formalización del préstamo. El sistema debe definir en qué momento se solicita la verificación de identidad, qué mecanismo se utilizará y qué ocurre si la verificación falla o queda incompleta. También afecta las HUs relacionadas con firma de contrato, validación de identidad, aprobación final y desembolso del crédito. A nivel de desarrollo, puede implicar integración con servicios externos, manejo de errores, almacenamiento del estado de verificación y control de acceso a la firma.

**Análisis del diseño frente al concern:**
Como se debe implementar una alternativa entre ClaveÚnica y reconocimiento facial para la verificación de identidad, se debe analizar la factibilidad técnica de ambas opciones. La opción de ClaveÚnica implica contar con autorización para el uso de su API, lo cual puede quedar fuera del alcance del MVP. Por esta razón, el diseño se orienta hacia la alternativa de reconocimiento facial como mecanismo de verificación de identidad.

**Cambios necesarios:**
En el desarrollo de la [HU 006](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/6), se planteó una solución coherente con el concern identificado, durante el desarrollo de dicha funcionalidad se implementó una capa con un serie de funcionalidades de comparación facial extraída de un repositorio open source y siendo integrada en el proyecto. Solo se realiza una pequeña corrección como aclaración respecto del tercer criterio de aceptación, para mantener consistencia con el alcance del MVP y la solicitud del cliente. Dado esto, no sería necesario realizar correcciones adicionales antes del desarrollo de la [HU 010](https://github.com/RMiguel0/GRUPO16-2026-PROYINF/issues/10).

**Trade-offs y riesgos:**
Como el reconocimiento facial se realiza comparando la imagen del usuario con la foto del RUT, existe el riesgo de que la persona actualmente luzca muy diferente a la fotografía del documento y, por lo tanto, no pase correctamente la verificación.

Además, con la implementación actual no se verifica si la muestra utilizada corresponde a una persona en movimiento o presente en tiempo real, lo que implica un riesgo de suplantación de identidad mediante una imagen estática. Sin embargo, corregir estos riesgos mediante mecanismos más robustos, como detección de vida o validaciones biométricas avanzadas, implica una complejidad técnica considerablemente mayor.