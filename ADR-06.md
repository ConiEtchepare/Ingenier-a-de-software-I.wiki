## ADR-06: Separación Física de Cargas OLTP y OLAP mediante Replicación Asíncrona

### Estado
Aceptado.

### Contexto y Problema
El sistema debe permitir la extracción y procesamiento de métricas, tendencias y reportes analíticos (RF-07) sin penalizar la base de datos transaccional ni degradar los tiempos de respuesta del usuario final (CRN-05). Las consultas analíticas realizan escaneos extensos y agregaciones pesadas incompatibles con cargas transaccionales de baja latencia.

### Suposiciones
* Los consumidores analíticos y el Equipo de Datos toleran una latencia de replicación de segundos o pocos minutos respecto a las transacciones en vivo.

### Alternativas Consideradas

1. **Base de Datos Única Compartida (OLTP + Analítica):** Ejecutar los reportes y consultas analíticas directamente sobre la base de datos transaccional principal.
   * *Pros:* Sin costos adicionales de infraestructura ni mecanismos de replicación de datos.
   * *Contras:* Viola directamente CRN-05; los full table scans y agregaciones consumen CPU, memoria y bloquean tablas, degradando las lecturas y escrituras de los usuarios activos.

2. **Réplica de Lectura Relacional (Mismo Motor SQL):** Dirigir las consultas analíticas hacia una réplica de lectura síncrona o asíncrona del mismo motor transaccional.
   * *Pros:* Aísla el consumo de CPU del nodo primario sin cambiar de tecnología de base de datos.
   * *Contras:* Un motor orientado a filas (OLTP) es ineficiente para agregaciones masivas y, si la replicación es síncrona, sigue penalizando la latencia de escritura del primario.

3. **Almacén Analítico (OLAP) Físicamente Separado con Replicación Asíncrona:** Replicar de forma asíncrona (vía CDC / eventos) los datos hacia una base optimizada para analítica (OLAP) independiente.
   * *Pros:* **0% de impacto** en CPU, memoria o bloqueos sobre la base transaccional (CRN-05); consultas analíticas órdenes de magnitud más rápidas sobre almacenamiento columnar.
   * *Contras:* Mayor costo de infraestructura y almacenamiento; consistencia eventual entre el estado transaccional y los reportes analíticos.

### Decisión
Implementaremos un **Almacén Analítico (OLAP) Físicamente Separado alimentado mediante Replicación Asíncrona (Opción 3)**.

### Justificación
Se descarta la base compartida por violar CRN-05 y la réplica SQL convencional por su bajo rendimiento en agregaciones a escala de 15 millones de cuentas. La separación física OLTP/OLAP garantiza aislamiento total del núcleo operativo.

---