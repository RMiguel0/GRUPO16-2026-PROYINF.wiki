En base a los nuevos requerimientos del cliente y la experiencia vivida en el proyecto durante Análisis y Diseño de Software se presenta el diagrama de contexto y modelo de dominio con modificaciones:

### Modelo de Dominio:

En vista de que ahora le tenemos que presentar al cliente que solicite un crédito una recomendación en base a su historial, se separa "historial" como atributo de "cliente" para ser una entidad propia, dado que ahora toma mas relevancia en distinas partes del negocio. No se considera necesario mas modificaciones ya que con las demás entidades definidas y relacionadas soporta al incorporación de los nuevos requerimientos.

[Modelo de dominio.pdf](https://github.com/user-attachments/files/26834420/Clase.UML.pdf)

### Diagrama de Contexto: 

Se agrega servicio OCR ya que se analizarán los documentos solicitados al cliente, donde hay que extraer toda la información necesaria en cada uno y analizarla; la extracción será realizada por una API con OCR. Ademas se elimina las instituciones finanacieras rivales para una comparación por lo siguiente: la única API que permitia una comparación directa esta fuera de servicio sin posibilidad de que sea levantada de nuevo, por ende ya no hay ningún servicio externo que otrogue esta informacion.

[Diagrama de contexto.pdf](https://github.com/user-attachments/files/26834246/Diagrams.de.contexto.pdf)
