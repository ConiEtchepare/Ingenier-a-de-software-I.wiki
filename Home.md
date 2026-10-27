## Introducción
Trotamundos es una plataforma de gestión de viajes diseñada para centralizar todas las reservas de un usuario (vuelos, hoteles, transporte) en un único panel organizado por viaje. Su objetivo es evitar tener que revisar múltiples correos y aplicaciones, ofreciendo a los viajeros acceso tanto desde la web como desde dispositivos móviles.

A nivel técnico, el principal desafío de la arquitectura es la escala y la concurrencia: la plataforma debe dimensionarse para soportar 15 millones de cuentas registradas y 2 millones de usuarios activos por semana. Además, el sistema requiere una alta disponibilidad para mantenerse operativo durante picos de mucha demanda, produciendo resultados confiables.

## Objetivo
Este repositorio documenta las decisiones de diseño y la construcción de la arquitectura de software del sistema aplicando el método **ADD (Attribute-Driven Design)**. Aquí se capturan:
* El análisis inicial y los requerimientos priorizados (Drivers).
* Las iteraciones del proceso de diseño.
* Las decisiones arquitectónicas capturadas mediante ADRs (Architecture Decision Records) bajo el formato MADR.
* Las vistas arquitectónicas (módulos, componentes, despliegue).

## Diagrama de contexto
El siguiente diagrama establece los límites del sistema y sus interacciones con actores externos.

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