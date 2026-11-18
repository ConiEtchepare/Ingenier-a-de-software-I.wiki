## ADR-05: Estrategia de Caché en Memoria (Cache-Aside) y CDN para Optimización de Lectura y FCP

### Estado
Aceptado.

### Contexto y Problema
El sistema "Trotamundos" debe garantizar tiempos de respuesta inferiores a $800\text{ ms}$ en la consulta de itinerarios y un First Contentful Paint (FCP) máximo de $1,4\text{ s}$ (QA-01) para una base de 2 millones de usuarios activos semanales con picos pronunciados. Consultar directamente la base de datos relacional en cada lectura y servir activos estáticos desde un único origen compromete ambos umbrales bajo alta concurrencia.

### Suposiciones
* Los itinerarios activos tienen un patrón de lectura mucho más frecuente que de escritura, logrando una tasa de acierto de caché (*cache-hit*) esperada $\ge 85\$%.
* El Servicio Central de Itinerarios recibe eventos de actualización desde el Bus de Eventos que permiten invalidar entradas desactualizadas en caché.

### Alternativas Consideradas

1. **Lectura Directa en Base de Datos Relacional sin Caché:** Todas las peticiones de consulta van directamente a la base de datos transaccional y los activos web se sirven desde el servidor de aplicaciones.
   * *Pros:* Arquitectura simple sin problemas de invalidación de caché, consistencia fuerte en cada lectura.
   * *Contras:* Satura las conexiones y el I/O de disco en picos de tráfico, elevando la latencia por encima de los $800\text{ ms}$ y penalizando el FCP ($> 2\text{ s}$) en usuarios alejados geográficamente.

2. **Réplicas de Lectura SQL Exclusivamente:** Escalar únicamente mediante réplicas de solo lectura de la base relacional sin capa en memoria.
   * *Pros:* Mantiene el modelo de consultas SQL estándar sin introducir un motor clave-valor adicional.
   * *Contras:* Cada consulta sigue requiriendo parsing SQL, ejecución de joins y lectura en disco/buffer relacional ($\approx 40\text{–}120\text{ ms}$), además de no acelerar la entrega de activos estáticos para el FCP.

3. **Caché Distribuida en Memoria (Patrón Cache-Aside) + CDN para Activos Estáticos:** Almacenamiento clave-valor en memoria para itinerarios activos con invalidación dirigida por eventos, combinado con una CDN en borde para archivos estáticos.
   * *Pros:* Lecturas en caché en $< 5\text{ ms}$ (latencia total $\approx 125\text{ ms} \ll 800\text{ ms}$) y reducción del FCP a $\le 1,1\text{ s}$ (QA-01), descarga hasta un 85% del tráfico sobre la base principal.
   * *Contras:* Introduce complejidad para invalidar o actualizar entradas en caché ante cambios de reserva y requiere gestionar memoria RAM y políticas de expiración (TTL).

### Decisión
Implementaremos una **Caché Distribuida en Memoria bajo el patrón Cache-Aside combinada con una CDN (Opción 3)**.

### Justificación
Se descartan las opciones 1 y 2 porque no garantizan estabilidad bajo ráfagas de lectura ni optimizan la entrega estática inicial requerida para cumplir QA-01. La Opción 3 asegura holgura amplia frente a los $800\text{ ms}$ y $1,4\text{ s}$ exigidos.