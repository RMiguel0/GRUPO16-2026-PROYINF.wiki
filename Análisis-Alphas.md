# Análisis de Alphas del Proyecto (SEMAT)

Este documento detalla el estado actual de los Alphas del núcleo de SEMAT para nuestro proyecto, justificando el nivel alcanzado en cada una de las dimensiones (Cliente, Solución y Esfuerzo).

> **📌 Nota Aclaratoria: Asimetría de Madurez en los Alphas**
> Al revisar este análisis, es importante notar una brecha significativa entre el nivel de madurez del producto (*Software System* e *Interesados*) y el de los procesos internos (*Team* y *Way of Working*). Esto responde a que el proyecto cuenta con una base de código funcional e iteraciones validadas heredadas de un ciclo de desarrollo anterior. Sin embargo, debido a una reciente reestructuración del equipo humano, sumado a la caducidad temporal de integraciones críticas, nos encontramos atravesando una fase de transición organizacional. Actualmente, el producto tangible va "por delante" de nuestra estructura de equipo, la cual está siendo reiniciada y adaptada metodológicamente para poder sostener, refactorizar y escalar esta base tecnológica frente a los nuevos requerimientos.
---

## 👥 1. Stakeholders (Interesados)

**Justificación:**
> Tras una reciente sesión de validación y alineamiento con los *stakeholders*, hemos recopilado retroalimentación crítica para la mejora continua del sistema. Este levantamiento de información nos ha permitido identificar brechas entre la iteración actual y las expectativas finales, estableciendo así una nueva línea base de requerimientos que guiará los próximos ciclos de desarrollo.

**Criterios no alcanzados que justifican este estado:**
- [ ] **System ready for deployment:** Desde la perspectiva de los *stakeholders*, la versión actual del sistema aún no es candidata para un despliegue en un entorno de producción (*release* final). La liberación del producto queda estrictamente condicionada a la implementación, integración y posterior validación de los nuevos requerimientos funcionales levantados en la última mesa de trabajo.

---

## 🎯 2. Opportunity (Oportunidad)
**Estado Actual:** `4/6 - Viable (Viable)`

**Justificación:**
> Dentro de una reunión de grupo se llevo un análisis dentro de la "oportunidad". Como grupo consideramos que nos encontramos en la "tarjeta" número 4. Ya que la idea está identificada, la solución necesaria fue establecida y tenemos un valor de oportunidad establecido. Pero por ahora todavía no es "viable" ya que todavía no tenemos claro si el proyecto es rentable, los riesgos todavía no están aceptados y mucho menos son manejables a día de hoy y todavía no se tiene claro si la solución es capaz de desarrollarse dentro de las limitaciones establecidas.

**Criterios no alcanzados que respaldan este estado:**
- [ ] Solution possible within constraints: Todavía no hay indicadores de que el producto podrá ser desarrollado e implementado según las restricciones presentadas
- [ ] Risks acceptable & manageable: Los riesgos considerados no son ni aceptables ni manejables.
- [ ] Solution profitable: Los costes de solución no son menores al coste de oportunidad.

---

## 💻 3. Software System (Sistema de Software)
**Estado Actual:** `3/6 - Usable (Usable)`

**Justificación:**
> Actualmente, el sistema se encuentra en una etapa de refactorización forzada debido a la expiración y caducidad de los servicios de terceros (APIs) críticos para la operación. Esta contingencia nos obliga a evaluar e integrar nuevas alternativas de proveedores, lo que conllevará modificaciones significativas en la arquitectura y en la lógica de negocio actual del código base.

**Criterios no alcanzados que respaldan este estado:**
- [ ] System functionality tested: El sistema presenta incidencias funcionales directas derivadas de la inestabilidad y pérdida de acceso a las APIs externas. Esto genera fallos consistentes en los casos de prueba, impidiendo validar el correcto comportamiento de los flujos principales.
- [ ] System performance acceptable: El rendimiento y la viabilidad operativa del sistema se ven severamente comprometidos, dado que dos módulos *core* (la comparación de productos bancarios y el reconocimiento óptico de caracteres (OCR) para la validación del RUT) se encuentran inoperativos. Esta degradación bloquea funcionalidades clave y afecta críticamente la experiencia del usuario (UX).
- [ ] Defect levels acceptable: La gravedad de los defectos actuales supera los umbrales de tolerancia del proyecto. La resolución de estos bloqueos no se limita a correcciones menores (*bug fixing*), sino que exige cambios estructurales profundos para desacoplar los servicios obsoletos y conectar las nuevas integraciones, por lo que el nivel de defectos es temporalmente inaceptable para un entorno de producción.

---

## 📝 4. Requirements (Requisitos)
**Estado Actual:** `2/6 - Bounded (Delimitados/Acotados)`

**Justificación:**
> El cliente ha dejado claro que quiere lograr con el sistema y posibilidades de como abordarlo, dejando en claro que espera de nosotros como equipo. Ademas, esta informado como se hacen los avances del proyecto con el formato que se define en los hitos.

**Criterios alcanzados que respaldan este estado:**
- [ ] shared solution understanding exists: Algunas de las soluciones que propone el cliente con respecto al problema no son realistas con las capacidades y el alcance del proyecto, pidiendo usar herramientas o sistemas que tienen acceso restingido o que incluyen posibles problemas legales, tales como el uso de ClaveUnica.
- [ ] Constraints indetified & considered: Al ser un sistema que interactua con información delicada del usuario, no está considerado las normas legales y leyes que debemos de seguir en este proceso y las restricciones sobre el manejo de información comparado con la meta del cliente.

---

## 🛠️ 5. Work (Trabajo)
**Estado Actual:** `2/6 - Prepared (Preparado)`

**Justificación:**
> Debido a la actual fase de reestructuración interna del equipo y al levantamiento de nuevos requerimientos críticos por parte de los *stakeholders* (incluyendo la evaluación de nuevas APIs y restricciones normativas), el alcance definitivo de la próxima iteración aún se encuentra en etapa de definición. Si bien el marco general del proyecto y la disposición al trabajo están establecidos, la planificación operativa detallada se encuentra temporalmente bloqueada a la espera de la resolución de estas dependencias técnicas y organizacionales.

**Criterios NO alcanzados que justifican este estado:**
- [ ] **Cost and effort estimated:** Dada la incertidumbre técnica respecto a la integración de los nuevos proveedores de servicios (APIs) y la reestructuración de la capacidad del equipo, aún no es posible realizar estimaciones precisas de esfuerzo (*Story Points* / horas-hombre) ni dimensionar la carga de trabajo real para las nuevas funcionalidades.
- [ ] **At least one team member ready:** Dado que el Alpha de "Team" se encuentra en fase de diagnóstico (*Seeded*) y no se han formalizado los roles ni delineado las responsabilidades, actualmente no contamos con integrantes que estén habilitados, asignados o con el contexto técnico completo para iniciar el desarrollo inmediato de las tareas.
- [ ] **Integration points defined:** Al encontrarnos en una fase de investigación técnica (*Spikes*) para reemplazar servicios caducados y evaluar la viabilidad de requerimientos de alta complejidad (como las restricciones de privacidad y manejo de datos), la arquitectura de la solución no está consolidada. Por consiguiente, los puntos de integración técnicos entre los nuevos desarrollos y el código base heredado (*legacy*) aún no han sido definidos.
---

## ⚙️ 6. Way of Working (Forma de Trabajo)
**Estado Actual:** `2/6 - Foundation Established (Base Establecida)`

**Justificación:**
> Si bien el equipo cuenta con un marco de trabajo y prácticas organizacionales heredadas de la iteración anterior, la reciente incorporación de nuevos requerimientos y la necesidad de reemplazar integraciones críticas (APIs) exigen una reevaluación de nuestra arquitectura y herramientas operativas. Actualmente nos encontramos en una fase de investigación y descubrimiento técnico (*Spikes*), por lo que las prácticas específicas para abordar este nuevo alcance aún están en proceso de definición.

**Criterios no alcanzados que respaldan este estado:**
- [ ] Key practices & tools selected: Aún no se han definido ni seleccionado las herramientas o tecnologías específicas necesarias para desarrollar las nuevas funcionalidades propuestas por el cliente.
- [ ] Practices needed to start work agreed: El equipo todavía no ha acordado cómo será el enfoque técnico o los primeros pasos para implementar estos nuevos requerimientos, ya que están en fase de estudio.
- [ ] Integrated way of working available: Al desconocer las herramientas que se utilizarán para lo nuevo, aún no es posible integrarlas al flujo de trabajo actual ni saber cómo interactuarán con lo que ya se tiene.
- [ ] Non-negotiable practices & tools identified: Al no haber analizado a fondo las nuevas funcionalidades, todavía no se han determinado las restricciones técnicas, normativas de seguridad o herramientas de uso obligatorio que las nuevas funcionalidades exigirán para su desarrollo.

---

## 🤝 7. Team (Equipo)
**Estado Actual:** `1/5 - Seeded (Sembrado/Iniciado)`

**Justificación:**
> Actualmente nos encontramos en una fase de reestructuración y adaptación, dado que el equipo cuenta con una nueva conformación respecto al semestre anterior. Nuestro enfoque inmediato es realizar un diagnóstico interno para identificar las fortalezas, áreas de mejora y habilidades técnicas de cada miembro. Este análisis nos permitirá replantear nuestra dinámica operativa y establecer una base sólida para la correcta estructuración del equipo de cara a los nuevos desafíos del proyecto.

**Criterios no alcanzados que respaldan este estado:**
- [ ] Composition defined; Aún nos encontramos en la etapa de evaluación interna, por lo que no se han asignado formalmente los perfiles ni los roles específicos que cada integrante desempeñará durante el ciclo de desarrollo.
- [ ] Responsabilities outlined; En consecuencia de la falta de roles definidos y dado que los nuevos requerimientos del sistema aún están en fase de clarificación, actualmente no es factible delimitar las responsabilidades individuales ni las cargas de trabajo de manera precisa.