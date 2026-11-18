## ADR-01: Adopción de Microservicios Orientados a Eventos (EDA) como Estilo Arquitectónico Principal

### Estado
Aceptado.

### Contexto y Problema
El sistema "Trotamundos" debe gestionar los itinerarios de una base proyectada de 15 millones de cuentas, con 2 millones de usuarios activos semanales y picos pronunciados de tráfico. Además, depende de APIs de terceros con tiempos de respuesta variables y propensas a caídas, mientras que el escaneo de correos (RF-01) y las consultas analíticas pesadas (RF-07) presentan perfiles de carga totalmente distintos a la lectura interactiva del panel (RF-04, RF-05).

El problema central es definir una estructura base que satisfaga simultáneamente:
* **Escalabilidad (QA-03):** Absorber ráfagas asimétricas de tráfico y procesamiento masivo sin degradar la experiencia del usuario.
* **Disponibilidad (QA-02):** Garantizar un máximo de 5 minutos de inactividad no planificada al mes (99,988 % de disponibilidad).
* **Aislamiento de fallos (CRN-02, CRN-05):** Evitar que las caídas de terceros o los reportes analíticos afecten el núcleo transaccional.

### Suposiciones
* La infraestructura en la nube permite el despliegue de contenedores con auto-escalado horizontal dinámico.
* El equipo cuenta con las capacidades técnicas para gestionar monitoreo distribuido y mensajería asíncrona.

### Alternativas Consideradas

1. **Monolito Modular con Workers Asíncronos:** Una única aplicación dividida lógicamente en módulos, apoyada en colas de trabajos en segundo plano para el escaneo de correos.
   * *Pros:* Latencia de comunicación interna mínima (< 1ms en memoria), transacciones ACID simples, bajo costo operativo y pipeline de despliegue único.
   * *Contras:* Escalado global ineficiente (escalar el parser de correos obliga a replicar todo el backend), un bloqueo de hilos o fuga de memoria en un módulo compromete todo el sistema, violando el límite de 5 minutos de caída mensual (QA-02).

2. **Service-Based Architecture (Macroservicios con Base de Datos Compartida):** División del sistema en 3 o 4 servicios grandes por dominio (Core, Ingesta, Analítica) que comparten un mismo clúster relacional central.
   * *Pros:* Separa el cómputo por dominio sin introducir la complejidad operativa de microservicios granulares.
   * *Contras:* La base de datos compartida actúa como punto único de falla (QA-02) y genera contención de bloqueos (*locks*) durante disrupciones masivas (QA-03), además de acoplar el esquema de datos entre módulos.

3. **Microservicios Orientados a Eventos (EDA) con Almacenamiento Desacoplado:** Descomposición en servicios independientes por dominio con almacenamiento propio (*Database per Service*), comunicados mediante un *Message Broker* persistente.
   * *Pros:* Escalamiento horizontal independiente según la demanda puntual de cada servicio (QA-03), aislamiento total de fallos para sostener el 99,988 % de disponibilidad (QA-02), el *Message Broker* actúa como buffer ante ráfagas de eventos.
   * *Contras:* Mayor complejidad operativa y de observabilidad distribuida, pérdida de transacciones ACID globales (consistencia eventual entre la recepción de un correo y su visualización en el panel, con ventana $\le\$ 5), latencia adicional por saltos de red y serialización ($\approx\$ 15-30 ms internos).

### Decisión
Implementaremos una **Arquitectura de Microservicios Orientados a Eventos (Opción 3)** con almacenamiento desacoplado por dominio. Los servicios de ingesta y conectores externos publicarán eventos en el *Message Broker*, mientras que los servicios centrales los consumirán de forma asíncrona e idempotente.

### Justificación
Se descartan las opciones 1 y 2 porque el acoplamiento a nivel de proceso o de base de datos impide garantizar el presupuesto máximo de 5 minutos de caída mensual ante picos climáticos o fallas externas. La Opción 3 sacrifica la simplicidad operativa y la consistencia inmediata a cambio de garantizar elasticidad independiente y aislamiento estricto de fallos.
