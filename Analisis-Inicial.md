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


## Drivers Arquitectónicos Inmutables

### Performance
* **Fuente:** Sistemas de terceros y usuarios.
* **Estímulo:** Actualizaciones de reservas externas y solicitudes de acceso a la web o app móvil.
* **Entorno:** Operación normal.
* **Artefacto:** Sistema central e interfaces de usuario.
* **Respuesta:** El sistema procesa los datos externos y renderiza la información en la pantalla.
* **Medida de Respuesta:** Las actualizaciones deben reflejarse dentro de los 5 minutos posteriores a su generación, el tiempo de respuesta web debe ser máximo de 800ms, y el primer despliegue (FCP) en móviles menor a 1.4 segundos.

### Disponibilidad
* **Fuente:** Falla interna o de infraestructura de red.
* **Estímulo:** El sistema sufre una interrupción de recursos.
* **Entorno:** Operación continua de uso global.
* **Artefacto:** Arquitectura de servidores y despliegue.
* **Respuesta:** El sistema mantiene el servicio o conmuta rápidamente para mitigar la caída.
* **Medida de Respuesta:** Accesible en todo momento, tolerando un máximo de 5 minutos por mes de tiempo de inactividad no planificado.

### Escalabilidad
* **Fuente:** Base de 15 millones de cuentas de usuario.
* **Estímulo:** Picos de uso marcados y dramáticos ante eventos disruptivos masivos (ej. disrupciones climáticas).
* **Entorno:** Operación bajo sobrecarga extrema de tráfico.
* **Artefacto:** Infraestructura general de la plataforma.
* **Respuesta:** El sistema dimensiona sus recursos dinámicamente para absorber las conexiones entrantes.
* **Medida de Respuesta:** Capacidad operativa ininterrumpida para 2 millones de usuarios activos semanales y soporte total de los picos de tráfico.

### Interoperabilidad
* **Fuente:** Sistemas externos (aerolíneas, hoteles, arrendadoras, correos y redes sociales).
* **Estímulo:** Necesidad de escanear correos, obtener detalles de reservas o compartir itinerarios.
* **Entorno:** Tiempo de ejecución.
* **Artefacto:** Capa de integración y APIs externas.
* **Respuesta:** El sistema se comunica y acopla de forma fluida con las plataformas de terceros.
* **Medida de respuesta:** Integración exitosa comprobable a través del uso exclusivo de APIs estándar.

### Seguridad
* **Fuente:** Usuarios y proveedores de correo.
* **Estímulo:** Intento de acceso a información personal de correos y acciones para compartir itinerarios.
* **Entorno:** Operación normal.
* **Artefacto:** Módulo de autorización y gestión de accesos.
* **Respuesta:** El sistema valida credenciales y restringe la visibilidad de los datos.
* **Medida de Respuesta:** Garantiza acceso seguro y autorizado a los correos, asegurando que solo personas específicas designadas puedan visualizar los itinerarios compartidos.

### Evolucionabilidad y Mantenibilidad
* **Fuente:** Arquitectos y equipo de desarrollo de Trotamundos.
* **Estímulo:** Requerimiento futuro de integrar otros medios de transporte (trenes, autobuses).
* **Entorno:** Tiempo de diseño y evolución del código.
* **Artefacto:** Arquitectura general y especificaciones del sistema.
* **Respuesta:** La arquitectura permite extender el dominio agregando nuevos módulos sin reestructurar el núcleo existente.
* **Medida de Respuesta:** Alta trazabilidad del código y facilitación de evaluaciones futuras logradas mediante el uso de ADRs y desarrollo basado en contratos (Spec-driven).

### Usabilidad e Internacionalización
* **Fuente:** Usuario / viajero operando la plataforma.
* **Estímulo:** Uso del sistema en un mercado internacional desde un dispositivo móvil.
* **Entorno:** Operación normal multiregión.
* **Artefacto:** Interfaz de usuario (UI) y componentes nativos.
* **Respuesta:** El sistema adapta su operación a la región y aprovecha los recursos de hardware del dispositivo.
* **Medida de Respuesta:** Operación arquitectónicamente preparada para el mercado internacional, brindando una interfaz rica que explota capacidades nativas como el GPS en móviles.