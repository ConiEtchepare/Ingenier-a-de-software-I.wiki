## ADR-10: Despliegue como Microservicio Stateless Independiente con Comunicación REST vía API Gateway

### Estado
Aceptado.

### Contexto y Problema
Al incorporar el **Asistente Virtual (Opción B)** en la segunda entrega, es necesario definir su ubicación topológica y protocolo de acceso. Durante eventos disruptivos masivos (tormentas, cancelaciones en cadena), miles de usuarios consultan simultáneamente el estado de sus viajes. Si el asistente comparte proceso con el *Servicio Central de Itinerarios* o mantiene conexiones afines con estado local, las ráfagas de soporte comprometerán la estabilidad y latencia del panel principal (QA-01, QA-03).

### Suposiciones
* El tráfico conversacional de soporte presenta picos pronunciados correlacionados con disrupciones climáticas.
* El *API Gateway* existente ya gestiona autenticación JWT y balanceo de carga HTTP/HTTPS.

### Alternativas Consideradas

1. **Módulo Embebido dentro del Servicio Central de Itinerarios:** Agregar las rutas y lógica del chat en el mismo binario/contenedor que gestiona el CRUD de reservas.
   * *Pros:* Cero latencia de red entre el chat y los datos de itinerarios; un único servicio para desplegar.
   * *Contras:* Viola el aislamiento de cargas (QA-03); un pico de consultas conversacionales consume CPU y memoria del núcleo transaccional, degradando el panel de viajes (QA-01).

2. **Microservicio Independiente con WebSockets y Sesiones en Memoria Local:** Exponer un servidor WebSocket dedicado manteniendo el historial de cada chat en la RAM de la instancia conectada.
   * *Pros:* Comunicación bidireccional en tiempo real sin *overhead* de cabeceras HTTP por turno.
   * *Contras:* Exige *sticky sessions* en el balanceador; ante un autoescalado o caída de un contenedor se pierden las conversaciones activas y se complica la reconexión en redes móviles.

3. **Microservicio Stateless Independiente Expuesto vía REST en API Gateway:** Desplegar el *Servicio de Asistente Virtual* como un microservicio sin estado local, accesible mediante endpoints REST estándar detrás del *API Gateway*.
   * *Pros:* Escalabilidad horizontal inmediata ante picos climáticos (QA-03); aislamiento total respecto al *Servicio Central*; reutiliza autenticación y *rate limiting* del Gateway con sobrecarga mínima ($\le 15\text{ ms}$).
   * *Contras:* Requiere externalizar el contexto de la conversación en una caché compartida y realiza un salto de red interno adicional ($\approx\$ 5 ms) para leer itinerarios.

### Decisión
Implementaremos el **Servicio de Asistente Virtual como un Microservicio Stateless Independiente expuesto vía REST a través del API Gateway (Opción 3)**.

### Justificación
Se descarta embeberlo en el *Servicio Central* para proteger el núcleo ante disrupciones masivas, y se descartan WebSockets con estado local por penalizar la elasticidad. La Opción 3 garantiza escalabilidad independiente y trazabilidad directa con api/openapi.yaml.