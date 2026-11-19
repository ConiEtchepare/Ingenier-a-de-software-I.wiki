# Análisis inicial y Drivers Arquitectónicos
Antes de iniciar el proceso ADD iterativo, establecemos los límites del sistema e identificamos los requerimientos funcionales y atributos de calidad críticos que servirán como drivers inmutables.

## Diagrama de contexto
El siguiente diagrama establece los limites del sistema y sus interacciones con actores externos. 

```mermaid
flowchart TD
    %% Entidades
    Datos["EQUIPO DE DATOS"]
    Usuario["USUARIO"]
    Sistema("TROTAMUNDOS\nsistema de gestión de viajes")
    Redes["REDES SOCIALES"]
    Correo["SERVICIO DE CORREO\nELECTRÓNICO"]
    APIs["APIs DE PROVEEDORES\nDE VIAJE"]
    Agencia["AGENCIA DE VIAJES\nPREFERIDA"]

    style Sistema fill:#D2E0FB,stroke:#333,stroke-width:2px

    %% Flujos con el Usuario
    Sistema -- "Vista de panel de reservas" --> Usuario
    Usuario -- "Gestionar reserva<br>Registrar usuario<br>Filtrar y crear whitelists" --> Sistema

    %% Flujos con el Equipo de Datos
    Datos -- "Consultar datos" --> Sistema
    Sistema -- "Retornar datos para monetización" --> Datos

    %% Flujos con Redes Sociales
    Sistema -- "Compartir itinerario" --> Redes

    %% Flujos con Correo Electrónico
    Sistema -- "Buscar y escanear correos" --> Correo
    Correo -- "Retornar correos de viaje" --> Sistema

    %% Flujos con APIs de Proveedores
    Sistema -- "Consultas a traves de APIs estándar" --> APIs
    APIs -- "Información de reservas" --> Sistema

    %% Flujos con Agencia de Viajes
    Sistema -- "Derivación y detalles del usuario" --> Agencia
    Agencia -- "Resolución de casos" --> Sistema
```

## Requerimientos Funcionales

* **RF-01 - Procesamiento de Correo:** Búsqueda y escaneo para agregar reservas automáticamente.
* **RF-02 - Filtros y Whitelists:** Creación de listas de remitentes seguros.
* **RF-03 - Integración con Terceros:** Conexión vía APIs estándar con intercambios de viajes para obtener detalles y actualizaciones.
* **RF-04 - Gestión Manual:** Capacidad de agregar, actualizar o eliminar reservas manualmente.
* **RF-05 - Ciclo de Vida del Viaje:** Agrupación de elementos por viaje y archivado automático al finalizar.
* **RF-06 - Resolución de Problemas:** Integración con la agencia de viajes preferida del usuario.
* **RF-07 - Analítica de Datos:** Recopilación de datos para consultas analíticas pesadas del equipo de datos.
* **RF-08 - Asistente Virtual:** Implementar un bot conversacional integrado que actúe como primer nivel de soporte iterativo para gestionar reprogramaciones, consultas de estado y problemas menores, delegando a la agencia preferida del usuario únicamente aquellos casos complejos.

## Escenarios de Atributos de Calidad

### QA-01 - Performance
* **Fuente de estímulo:** Sistemas de terceros y usuarios.
* **Estímulo:** Actualizaciones de reservas externas y solicitudes de acceso a la web o app móvil.
* **Entorno:** Operación normal.
* **Artefacto:** Sistema e interfaces de usuario.
* **Respuesta:** El sistema procesa los datos externos y renderiza la información en la pantalla.
* **Medida de Respuesta:** Las actualizaciones deben reflejarse dentro de los 5 minutos posteriores a su generación, el tiempo de respuesta web debe ser máximo de 800ms, y el primer despliegue (FCP) en móviles menor a 1.4 segundos.

### QA-02 - Disponibilidad
* **Fuente de estímulo:** Falla interna o de infraestructura de red.
* **Estímulo:** El sistema sufre una interrupción de recursos.
* **Entorno:** Operación normal.
* **Artefacto:** Servidores de red.
* **Respuesta:** El sistema prevee y detecta fallas manteniendo su propio funcionamiento con éxito.
* **Medida de Respuesta:** Accesible en todo momento, tolerando un máximo de 5 minutos por mes de tiempo de inactividad no planificado.

### QA-03 - Escalabilidad
* **Fuente de estímulo:** Base de 15 millones de cuentas de usuario.
* **Estímulo:** Picos de uso marcados y dramáticos ante eventos disruptivos masivos.
* **Entorno:** Operación bajo alta demanda.
* **Artefacto:** El sistema.
* **Respuesta:** El sistema proporciona soporte a las cuentas de usuario.
* **Medida de Respuesta:** Capacidad operativa ininterrumpida para 2 millones de usuarios activos semanales y soporte total frente a operaciones de alta demanda.

### QA-04 - Interoperabilidad
* **Fuente de estímulo:** Sistemas externos.
* **Estímulo:** Necesidad de escanear correos, obtener detalles de reservas o compartir itinerarios.
* **Entorno:** Tiempo de ejecución.
* **Artefacto:** Módulo de integración.
* **Respuesta:** El sistema se comunica y acopla de forma fluida con las plataformas de terceros.
* **Medida de respuesta:** Integración exitosa comprobable a través del uso exclusivo de APIs estándar.

### QA-05 - Seguridad
* **Fuente de estímulo:** Usuarios y proveedores de correo.
* **Estímulo:** Intento de acceso a información personal de correos y acciones para compartir itinerarios.
* **Entorno:** Operación normal.
* **Artefacto:** Módulo de autorización y gestión de accesos.
* **Respuesta:** El sistema valida credenciales y restringe la visibilidad de los datos.
* **Medida de Respuesta:** Garantiza acceso seguro y autorizado a los correos, asegurando que solo personas específicas designadas puedan visualizar los itinerarios compartidos.

### QA-06 - Evolucionabilidad y Mantenibilidad
* **Fuente de estímulo:** Equipo de desarrollo de Trotamundos.
* **Estímulo:** Requerimiento futuro de integrar otros medios de transporte.
* **Entorno:** Fase de desarrollo. 
* **Artefacto:** Arquitectura del sistema.
* **Respuesta:** La arquitectura permite extender el dominio agregando nuevos módulos sin reestructurar el núcleo existente.
* **Medida de Respuesta:** Alta trazabilidad del código y facilitación de evaluaciones futuras logradas mediante el uso de ADRs y desarrollo basado en contratos (Spec-driven).

### QA-07 - Usabilidad e Internacionalización
* **Fuente de estímulo:** Usuario.
* **Estímulo:** Uso del sistema en un mercado internacional desde un dispositivo móvil.
* **Entorno:** Operación normal.
* **Artefacto:** Interfaz de usuario.
* **Respuesta:** El sistema adapta su operación a la región y aprovecha los recursos de hardware del dispositivo.
* **Medida de Respuesta:** Operación arquitectónicamente preparada para el mercado internacional, brindando una interfaz que utiliza capacidades nativas.

## Restricciones 

* **CON-01 - Integración vía APIs Estándar:** La comunicación con proveedores de viaje y correo debe realizarse exclusivamente a través de sus APIs o protocolos estándar existentes, sin modificar los sistemas externos.
* **CON-02 - Acceso y privacidad de correo:** El escaneo de correos para extraer itinerarios depende del acceso autorizado mediante mecanismos de autenticación y delegación de permisos de terceros.
* **CON-03 - Soporte Multi-Plataforma:** La arquitectura del backend debe exponer contratos e interfaces reutilizables para clientes Web y clientes Móviles con soporte de capacidades nativas.
* **CON-04 - Despliegue Multiregión:** La infraestructura y la capa de datos deben estar preparadas para operar en un entorno distribuido globalmente para mantener baja latencia en distintos países.

## Preocupaciones Arquitectónicas (Concerns)

* **CRN-01 - Estructura Base del Sistema:** Definir el patrón arquitectónico principal que organice los componentes y permita escalar el software de forma independiente.
* **CRN-02 - Resiliencia ante APIs Externas:** Diseñar mecanismos de aislamiento para evitar que fallas en aerolíneas o correos afecten el panel central.
* **CRN-03 - Gestión Segura de Delegación:** Definir el almacenamiento y refresco seguro de tokens de acceso para el escaneo de correos, preservando la privacidad del usuario.
* **CRN-04 - Observabilidad y Monitoreo:** Implementar trazabilidad distribuida para detectar interrupciones de forma preventiva y no superar el máximo de 5 minutos de inactividad mensual. 
* **CRN-05 - Aislamiento de Carga Analítica:** Separar el procesamiento de consultas pesadas del Equipo de Datos para evitar degradar los tiempos de respuesta del cliente web/móvil.