## ADR-03: Estrategia de Caché Multinivel, Separación de cargas OLTP/OLAP e Internacionalización basada en CDN

**Estado:** 
Aceptado

## Contexto y Problema
El núcleo de "Trotamundos" (Servicio Central de Itinerarios) enfrenta el desafío de proveer una experiencia de usuario extremadamente rápida y fluida, al mismo tiempo que debe procesar consultas masivas para la generación de reportes analíticos. 

Específicamente, el diseño debe resolver la tensión entre los siguientes impulsores:
* **QA-01:** Los usuarios exigen tiempos de respuesta en la lectura de itinerarios menores a 800 ms y un First Contentful Paint de 1,4 segundos al cargar la aplicación.
* **CRN-05:** Las extracciones masivas de datos para reportes (analítica) amenazan con bloquear las tablas de la base de datos principal, penalizando la latencia del usuario final.
* **QA-07:** El sistema debe soportar el cambio dinámico de idioma en la interfaz sin sobrecargar el servidor de aplicaciones.

## Suposiciones 
* Los datos de un itinerario consolidado sufren más operaciones de lectura que de escritura.
* Un ligero retraso de sincronización (consistencia eventual) entre la base de datos principal y el almacén analítico es aceptable para la generación de reportes.

## Alternativas Consideradas

**Para la Latencia de Lectura y Carga Inicial:**
1. **Renderizado del Lado del Servidor:** El servidor procesa todo el HTML y las traducciones, y accede a disco por cada petición. Sin embargo genera alta carga de cómputo en el backend.
2. **Caché en Memoria y CDN:** Distribuir los archivos estáticos y diccionarios de idiomas a través de una Red de Distribución de Contenido (CDN) y usar una caché en memoria en el backend para servir los itinerarios sin ir a disco.

**Para el Procesamiento Analítico:**
1. **Base de Datos Única:** Ejecutar todas las consultas operacionales y de reportes en el mismo motor de base de datos relacional/transaccional.
2. **Separación OLTP / OLAP (Réplica Dedicada):** Mantener una base principal (OLTP) rápida para transacciones y replicar los datos asincrónicamente hacia una base secundaria (OLAP) optimizada para agregaciones y analítica.

## Decisión
Implementaremos una arquitectura de datos híbrida. 
1. Los activos estáticos de la interfaz y los archivos JSON de internacionalización (i18n) se distribuirán globalmente mediante una CDN.
2. El Servicio Central utilizará una Caché en Memoria para las consultas recurrentes de itinerarios. 
3. Se implementará una Réplica Analítica (OLAP), separada físicamente de la base de datos transaccional principal (OLTP) y alimentada de forma asincrónica.

## Justificación 
La decisión se alinea estrictamente con el catálogo de tácticas arquitectónicas:
* La CDN aplica la táctica Reduce Computational Overhead y Parameterize Data, liberando al servidor principal de procesar traducciones y garantizando que el usuario descargue la interfaz visual en menos de 1,4 segundos (FCP) desde el nodo geográfico más cercano.
* La Caché en Memoria aplica Maintain Multiple Copies of Data, permitiendo despachar el JSON del itinerario en milisegundos (< 800 ms), evitando el cuello de botella del acceso a disco.
* La Réplica OLAP también aplica Maintain Multiple Copies of Data, garantizando el cumplimiento de la preocupación CRN-05. Al desviar las consultas pesadas hacia la réplica, aseguramos que la base de datos transaccional principal nunca se bloquee, manteniendo la latencia baja para los usuarios móviles/web.

## Consecuencias e Implicaciones 

### Positivas:
* **Alta Performance Garantizada:** Se superan holgadamente las métricas de FCP (1,4s) y tiempo de respuesta (< 800 ms) requeridas.
* **Seguridad de Rendimiento Operacional:** Las cargas pesadas de analítica ya no representan una amenaza de denegación de servicio para el flujo de uso habitual de Trotamundos.
* **Escalabilidad de Idiomas:** Agregar un nuevo idioma es trivial; solo requiere subir un nuevo archivo JSON a la CDN sin redesplegar el código fuente del sistema.

### Negativas:
* **Complejidad de Sincronización:** Se debe implementar y monitorear un mecanismo de replicación asincrónica entre la base OLTP y OLAP.
* **Gestión de Invalidación de Caché:** Aumenta la complejidad lógica en las escrituras, ya que cada vez que un usuario modifica su viaje, el sistema debe asegurarse de invalidar o actualizar el dato en la caché en memoria para evitar servir información obsoleta.
