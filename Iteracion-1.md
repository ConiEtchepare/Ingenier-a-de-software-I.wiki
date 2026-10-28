# Iteración 1: Estructura Base y Patrón Arquitectónico Principal

En esta primera iteración se aplica el método ADD siguiendo estrictamente sus 7 pasos de diseño para establecer la estructura general del software "Trotamundos".

## Paso 1: Revisar Inputs
Antes de iniciar esta ronda de diseño, se verifican y revisan los impulsores arquitectónicos disponibles definidos en el Análisis Inicial:
* **Propósito de la ronda de diseño:** Definir la estructura base del sistema y la descomposición en elementos de nivel superior.
* **Requisitos funcionales principales:** RF-01 Procesamiento de Correo, RF-02 Filtros y Whitelists, RF-03 Integración con Terceros, RF-04 Gestión Manual, RF-05 Ciclo de Vida del Viaje, RF-06 Resolución de Problemas, RF-07 Analítica de Datos.
* **Escenarios de atributos de calidad:** QA-01 Performance, QA-02 Disponibilidad, QA-03 Escalabilidad, QA-04 Interoperabilidad, QA-05 Seguridad, QA-06 Evolucionabilidad, QA-07 Usabilidad.
* **Restricciones:** CON-01 Integración vía APIs Estándar, CON-02 Acceso y Privacidad de Correo, CON-03 Soporte Multi-Plataforma, CON-04 Despliegue Multiregión.
* **Preocupaciones:** CRN-01 Estructura Base del Sistema, CRN-02 Resiliencia ante APIs Externas, CRN-03 Gestión Segura de Delegación, CRN-04 Observabilidad y Monitoreo, CRN-05 Aislamiento de Carga Analítica.

## Paso 2: Establecimiento del Objetivo de la Iteración
* **Objetivo de la iteración:** Diseñar la arquitectura general y la descomposición modular del sistema para permitir escalabilidad ante picos masivos de tráfico, alta disponibilidad y aislamiento de fallas.
* **Impulsores seleccionados para esta iteración:**
  * **CRN-01:** Definir la estructura base del sistema y la estrategia de descomposición.
  * **QA-03:** Soportar 15 millones de cuentas y picos de uso marcados ante eventos disruptivos masivos sin colapsar el servicio.
  * **QA-02:** Garantizar operación continua con un máximo de 5 minutos por mes de inactividad no planificada.
  * **CON-03:** Exponer contratos e interfaces reutilizables para clientes Web y Móviles.

## Paso 3: Selección de los Elementos del Sistema a Refinar
Al tratarse de un desarrollo desde cero (greenfield), se establece el contexto del sistema y se selecciona el único elemento disponible para refinar mediante descomposición: el sistema "Trotamundos" en su totalidad.

## Paso 4: Identificación y Selección de los Conceptos de Diseño
### Patrones Arquitectónicos
* **Event-Driven Architecture (EDA) y Microservices Pattern:** Permite desacoplar los productores de eventos (ingesta de correos, notificaciones de aerolíneas) de los consumidores. Facilita la escalabilidad horizontal independiente de los módulos con mayor demanda sin sobredimensionar el núcleo.   
* **API Gateway Pattern:** Actúa como punto de entrada único. Centraliza autenticación, limita tasa de peticiones y adapta los contratos de datos para clientes Web y Móviles.   

### Tácticas de Atributos de Calidad 
A. Tácticas de Escalabilidad y Performance
* **Increase Resources:** Instanciación dinámica de réplicas de microservicios sin estado ante picos de demanda.   
* **Maintain Multiple Copies of Computation / Data:** Replicación de bases de datos y balanceo de carga para distribuir el tráfico transaccional.   
* **Manage Resource Demand:** Diferimiento de tareas pesadas (escaneo de correo y analítica) hacia colas de eventos asincrónicas para liberar el hilo principal de procesamiento web.   

B. Tácticas de Disponibilidad
* **Exception Control / Graceful Degradation:** Si el servicio de integración con una aerolínea o correo falla, el sistema degrada la funcionalidad mostrando la información en caché del itinerario en lugar de lanzar un error crítico al usuario.   
* **Removal from Service:** Aislamiento temporal de conectores de APIs externas caídas para prevenir el agotamiento de recursos del sistema.   

C. Táctica de Interoperabilidad y Modifiabilidad
* **Use an Intermediary:** Implementación de adaptadores/conectores como capa intermedia para aislar los modelos de datos internos de las diferencias de las APIs de terceros.