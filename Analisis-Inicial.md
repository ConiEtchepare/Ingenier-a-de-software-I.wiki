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

## Drivers Arquitectónicos Inmutables
