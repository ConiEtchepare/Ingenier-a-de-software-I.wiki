## ADR-11: Gestión Efímera de Contexto Conversacional en Caché Distribuida con TTL

### Estado
Aceptado.

### Contexto y Problema
Para que el *Servicio de Asistente Virtual* sea completamente *stateless* (ADR-10) y pueda responder preguntas de seguimiento, necesita recordar el contexto reciente de la sesión entre mensajes consecutivos sin introducir consultas pesadas a la base de datos transaccional (QA-01, QA-03).

### Suposiciones
* Una sesión de soporte de primer nivel tiene una duración activa acotada (típicamente menor a 15–20 minutos).
* El historial completo solo requiere persistirse de forma permanente si el caso escala a una agencia de viajes (RF-06).

### Alternativas Consideradas

1. **Persistencia de Cada Mensaje en Base de Datos Transaccional (OLTP):** Guardar cada turno de chat en tablas relacionales de la base principal.
   * *Pros:* Historial conversacional duradero e indefinido para auditoría.
   * *Contras:* Agrega escrituras continuas sobre la base transaccional durante ráfagas de soporte (QA-03) y suma latencia de disco en cada turno (QA-01).

2. **Contexto Enviado Íntegramente por el Cliente en Cada Petición:** Hacer que la app web/móvil reenvíe todo el historial del chat en cada POST.
   * *Pros:* Cero almacenamiento del lado del servidor.
   * *Contras:* Aumenta el tamaño del *payload* en redes móviles y permite que un cliente manipule el historial previo de estados resueltos.

3. **Almacenamiento Temporal en Caché en Memoria Distribuida con TTL (30 min):** Guardar el objeto de sesión (chat:session:{id}) en la caché clave-valor distribuida con expiración automática tras inactividad.
   * *Pros:* Lectura y actualización en 5ms (QA-01), 0% de carga sobre la base OLTP (QA-03), liberación automática de memoria mediante TTL ($\approx 400\text{ MB}$ para $100.000$ sesiones activas).
   * *Contras:* Si el usuario retoma la conversación pasados 30 minutos de inactividad, inicia una sesión nueva sin contexto previo.

### Decisión
Implementaremos el **Almacenamiento Temporal del Contexto Conversacional en la Caché en Memoria Distribuida con TTL de 30 minutos (Opción 3)**.

### Justificación
Se descarta la base OLTP para no penalizar escrituras transaccionales en picos, y el envío completo desde el cliente por seguridad y ancho de banda móvil. La caché distribuida ofrece latencia sub-milisegundo y limpieza automática.