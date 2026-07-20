# ADR-005 — Capa de integración delante del Core

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Persistencia |
| **Decisión** | Core = sistema de registro monetario. Microservicios = integración/orquestación con Identity DB (negocio), Prefs DB, BD Auditoría y cache de lecturas estables. |

### Consecuencia en diagramas

C2/C3: la **Plataforma Core** permanece como sistema externo; los MS no sustituyen el libro mayor, solo orquestan e integran.
