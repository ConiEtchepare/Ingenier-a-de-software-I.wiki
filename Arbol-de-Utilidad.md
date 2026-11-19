## Árbol de Utilidad

Con el objetivo de validar que las decisiones tomadas a lo largo de las 4 iteraciones cubren los atributos de calidad más críticos para el éxito del sistema, se sintetizan los escenarios arquitectónicos mediante un **Árbol de Utilidad**.

A través de esta estructura se explicitan las prioridades relativas de cada escenario según su impacto en el negocio y su complejidad técnica (Importancia, Dificultad), permitiendo verificar la trazabilidad directa entre los riesgos identificados al inicio del diseño y los mecanismos tácticos instanciados en cada iteración.

```mermaid
flowchart LR
    Utilidad(("Utilidad<br/>Trotamundos"))

    %% 7 Atributos de Calidad
    Utilidad --> Perf["Performance"]
    Utilidad --> Disp["Disponibilidad"]
    Utilidad --> Esc["Escalabilidad"]
    Utilidad --> Inter["Interoperabilidad"]
    Utilidad --> Seg["Seguridad"]
    Utilidad --> Evol["Evolucionabilidad"]
    Utilidad --> I18n["Internacionalización"]

    %% Refinamientos y Escenarios (QA-01 a QA-07)
    Perf --> RefPerf["Latencia de consulta y carga"]
    RefPerf --> QA01["QA-01: Lectura < 800 ms / FCP ≤ 1,4 s (H, H)"]

    Disp --> RefDisp["Tolerancia a fallos y continuidad"]
    RefDisp --> QA02["QA-02: ≤ 5 min caída/mes = 99,988% (H, H)"]

    Esc --> RefEsc["Concurrencia y ráfagas de tráfico"]
    RefEsc --> QA03["QA-03: 15M cuentas / 2M WAU en picos (H, H)"]

    Inter --> RefInter["Integración con proveedores"]
    RefInter --> QA04["QA-04: Esquema canónico multi-API (H, M)"]

    Seg --> RefSeg["Delegación y privacidad"]
    RefSeg --> QA05["QA-05: OAuth 2.0 solo lectura, 0 claves (H, M)"]

    Evol --> RefEvol["Extensibilidad de convenios"]
    RefEvol --> QA06["QA-06: Alta de agencias sin redespliegue (M, M)"]

    I18n --> RefI18n["Adaptación regional y lingüística"]
    RefI18n --> QA07["QA-07: Soporte multi-idioma i18n dinámico (M, L)"]

    classDef root fill:#1e293b,stroke:#0f172a,color:#fff,font-weight:bold;
    classDef attr fill:#e2e8f0,stroke:#64748b,color:#0f172a,font-weight:bold;
    classDef ref fill:#f8fafc,stroke:#94a3b8,color:#334155;
    classDef qaHigh fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef qaMed fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;

    class Utilidad root;
    class Perf,Disp,Esc,Inter,Seg,Evol,I18n attr;
    class RefPerf,RefDisp,RefEsc,RefInter,RefSeg,RefEvol,RefI18n ref;
    class QA01,QA02,QA03,QA04,QA05 qaHigh;
    class QA06,QA07 qaMed;
```

### Leyenda – Árbol de Utilidad:
- Priorización (Importancia de Negocio, Riesgo/Dificultad Técnica): H = Alta (High), M = Media (Medium), L = Baja (Low).
- Hojas amarillas (H, H / H, M): Escenarios críticos que impulsaron las decisiones estructurales de las Iteraciones 1, 2 y 3.
- Hojas azules (M, M / M, L): Escenarios de evolucionabilidad e internacionalización resueltos en las Iteraciones 3 y 4.