## Introducción
Trotamundos es una plataforma de gestión de viajes diseñada para centralizar todas las reservas de un usuario (vuelos, hoteles, transporte) en un único panel organizado por viaje. Su objetivo es evitar tener que revisar múltiples correos y aplicaciones, ofreciendo a los viajeros acceso tanto desde la web como desde dispositivos móviles.

A nivel técnico, el principal desafío de la arquitectura es la escala y la concurrencia: la plataforma debe dimensionarse para soportar 15 millones de cuentas registradas y 2 millones de usuarios activos por semana. Además, el sistema requiere una alta disponibilidad para mantenerse operativo durante picos de mucha demanda, produciendo resultados confiables.

## Objetivo
Este repositorio documenta las decisiones de diseño y la construcción de la arquitectura de software del sistema aplicando el método **ADD (Attribute-Driven Design)**. Aquí se capturan:
* El análisis inicial y los requerimientos priorizados (Drivers).
* Las iteraciones del proceso de diseño.
* Las decisiones arquitectónicas capturadas mediante ADRs (Architecture Decision Records) bajo el formato MADR.
* Las vistas arquitectónicas (módulos, componentes, despliegue).

## Integrantes del grupo
* ** Colonna Abril ** *
* ** Etchepare Constanza ** *
* ** Gil Agustina ** *
