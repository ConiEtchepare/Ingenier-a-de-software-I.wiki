## ADR-07: Internacionalización Dinámica (i18n) Desacoplada mediante Diccionarios JSON en CDN

### Estado
Aceptado.

### Contexto y Problema
Trotamundos opera a escala global y requiere soportar múltiples idiomas de forma dinámica sin modificar ni redesplegar la lógica de negocio (QA-07), manteniendo además el presupuesto de carga inicial (QA-01, FCP $\le 1,4\text{ s}$) y la eficiencia de caché.

### Suposiciones
* Los textos de la interfaz de usuario y los estados normalizados del sistema pueden representarse mediante claves estructuradas en archivos JSON.

### Alternativas Consideradas

1. **Textos Hardcodeados o Plantillas Compiladas por Idioma en el Backend:** Mantener cadenas de texto dentro del código fuente o generar compilaciones separadas por idioma.
   * *Pros:* No requiere descarga adicional de archivos de traducción en el cliente.
   * *Contras:* Viola QA-07; cualquier corrección ortográfica o incorporación de idioma exige modificar código y redesplegar servicios.

2. **Traducción Dinámica en el Servidor por Petición:** El backend traduce cada respuesta API según el encabezado Accept-Language antes de enviarla.
   * *Pros:* El cliente recibe los textos ya resueltos sin lógica adicional en frontend.
   * *Contras:* Añade sobrecarga de CPU en el servidor, incrementa el tamaño de los payloads JSON y fragmenta las entradas de caché por idioma.

3. **Diccionarios JSON Externos Servidos desde CDN y Resueltos en el Cliente:** Externalizar todas las cadenas en archivos locales/{lang}.json alojados en la CDN y resueltos dinámicamente por el Gestor i18n en el cliente.
   * *Pros:* **0 redespliegues** para agregar o editar idiomas (QA-07); descarga ultrarrápida desde CDN ($\le 40\text{ ms}$) y caché del navegador; mantiene intacta la caché de datos del backend.
   * *Contras:* Requiere disciplinar el uso de claves de traducción en toda la interfaz y solo aplica a etiquetas del sistema (no traduce contenido libre de correos externos).

### Decisión
Implementaremos **Diccionarios JSON Externos en CDN resueltos dinámicamente en el Cliente (Opción 3)**.

### Justificación
Se descartan las opciones 1 y 2 porque acoplan el ciclo de despliegue o penalizan la caché y CPU del backend. La Opción 3 cumple plenamente QA-07 con impacto mínimo en la latencia inicial (QA-01).