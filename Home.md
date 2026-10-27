@startuml
skinparam rectangle {
    BackgroundColor White
    BorderColor Black
}

' Definición de las entidades
rectangle "EQUIPO DE DATOS" as Datos

rectangle "USUARIO" as Usuario

rectangle "\"TROTAMUNDOS\"\nsistema de gestión de viajes" as Sistema #D2E0FB

rectangle "REDES SOCIALES" as Redes

rectangle "SERVICIO DE CORREO\nELECTRÓNICO" as Correo

rectangle "APIs DE PROVEEDORES\nDE VIAJE" as APIs

rectangle "AGENCIA DE VIAJES\nPREFERIDA" as Agencia

' Flujos de datos con el Usuario
Sistema -> Usuario : Vista de panel de reservas
Usuario --> Sistema : Gestionar reserva\nRegistrar usuario\nFiltrar y crear whitelists de correo

' Flujos de datos con el Equipo de Datos
Datos --> Sistema : Consultar datos
Sistema -> Datos : Retornar datos para monetización

' Flujos de datos con Redes Sociales
Sistema -> Redes : Compartir itinerario

' Flujos de datos con el Correo Electrónico
Sistema --> Correo : Buscar y escanear correos de viajes
Correo -> Sistema : Retornar correos de viaje

' Flujos de datos con APIs de Proveedores
Sistema --> APIs : Consultas a traves de APIs estándar
APIs -> Sistema : Información de reservas

' Flujos de datos con la Agencia de Viajes
Sistema --> Agencia : Derivación de casos y detalles del usuario
Agencia -> Sistema : Resolución de casos
@enduml