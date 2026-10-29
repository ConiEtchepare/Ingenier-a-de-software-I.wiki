# Iteración 3: Lectura, Presentación y Aislamiento Analítico

En esta tercera iteración, el diseño hace un "zoom" sobre el núcleo del sistema ("Servicio Central de Itinerarios") y su capa de persistencia de datos. El objetivo es resolver de forma táctica la latencia de cara al usuario final en las lecturas de itinerarios, la adaptación dinámica de la interfaz a diferentes idiomas y el aislamiento estricto de las cargas de trabajo analíticas pesadas para no impactar el rendimiento del sistema transaccional.

## Paso 2: Establecimiento del Objetivo de la Iteración
* Objetivo de la iteración: Diseñar la estrategia de persistencia, almacenamiento en caché y presentación del Servicio Central de Itinerarios para garantizar respuestas de lectura ultrarrápidas, soporte multi-idioma dinámico y aislamiento estricto de las cargas de trabajo analíticas.
* Impulsores seleccionados:
    * QA-01: Garantizar un tiempo de respuesta de lectura de itinerarios menor a 800 ms y un First Contentful Paint (FCP) de 1,4 segundos al cargar la interfaz.
    * QA-07: Internacionalización. Soporte dinámico para presentar contenido y etiquetas en múltiples idiomas sin alterar la lógica de negocio.
    * CRN-05: Aislamiento de la analítica pesada. Las consultas de reportes masivos no deben penalizar la base de datos transaccional ni aumentar la latencia del usuario final.

## Paso 3: Selección de los Elementos del Sistema a Refinar
De la arquitectura base definida en la Iteración 1, seleccionamos los siguientes elementos para descomponerlos e instanciarlos en Nivel 2:
* Servicio Central de Itinerarios
* Capa de Persistencia y Datos (Base de Datos)

## Paso 4: Identificación y Selección de los Conceptos de Diseño

A. Tácticas de Performance 
* **Maintain Multiple Copies of Data:** Implementación de una capa de Caché en Memoria para almacenar los itinerarios leídos con frecuencia. Esto reduce el acceso a disco y garantiza tiempos de respuesta inferiores a los 800 ms.
* **Reduce Computational Overhead:** Distribución de archivos estáticos de traducción e interfaz a través de una Red de Distribución de Contenido (CDN) cercana al usuario final, acelerando el FCP a 1,4 segundos.

B. Tácticas para el Aislamiento Analítico (Performance y Disponibilidad)
* **Maintain Multiple Copies of Data:** Uso de una Réplica de Lectura / Base de Datos OLAP separada físicamente de la base de datos transaccional (OLTP). El procesamiento pesado de analítica opera sobre la réplica, evitando el bloqueo de tablas en la base principal.

C. Tácticas de Modificabilidad
* **Parameterize Data:** Desacople de las cadenas de texto del código fuente mediante diccionarios de internacionalización (archivos JSON/i18n) cargados dinámicamente según la preferencia del usuario.
