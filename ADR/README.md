# Decisiones arquitectónicas (ADR)

Registro completo de ADRs del paquete entregable C4 (`C4 Diagrams/`).

| ADR | Título | Citado / ámbito |
|-----|--------|-----------------|
| [ADR-001](ADR-001-alb-waf-en-deployment.md) | ALB y WAF en Deployment (no en C2) | [`../Deployment/`](../Deployment/) |
| [ADR-002](ADR-002-c2-container-y-deployment.md) | Un C2 Container + Deployment oficial | C2 + [`../Deployment/`](../Deployment/) + [`../Dynamic/`](../Dynamic/) |
| [ADR-003](ADR-003-saga-transferencias-pagos.md) | Saga en Transferencias y Pagos | C3 Transferencias/Pagos + [`../Dynamic/dynamic_transferencia_saga.mmd`](../Dynamic/dynamic_transferencia_saga.mmd) |
| [ADR-004](ADR-004-idp-identity-db.md) | IdP autentica; Identity DB solo negocio | C2, C3 Identity |
| [ADR-005](ADR-005-capa-integracion-core.md) | Capa de integración delante del Core | C2 / Plataforma Core |
| [ADR-006](ADR-006-eventos-dominio-auditoria.md) | Eventos de Dominio y auditoría total | C2, C3 Auditoría, C3 Notificaciones |
| [ADR-007](ADR-007-resiliencia-y-correlacion.md) | Resiliencia y correlación | C2, C3 Transferencias, C3 Pagos |
| [ADR-008](ADR-008-nombres-portables.md) | Nombres portables en C1/C2; AWS en Deployment | C1, C2, [`../Deployment/`](../Deployment/) |
| [ADR-009](ADR-009-cache-solo-lecturas-estables.md) | Cache solo lecturas estables | C3 Movimientos, C3 Perfil Detalle |
| [ADR-010](ADR-010-notificaciones-consulta-preferencias.md) | Notificaciones consulta Preferencias | C3 Notificaciones |
| [ADR-011](ADR-011-oauth-authorization-code-pkce.md) | Flujo OAuth 2.0: Authorization Code + PKCE | §4 + [`../Dynamic/dynamic_oauth_pkce.mmd`](../Dynamic/dynamic_oauth_pkce.mmd) |
| [ADR-012](ADR-012-framework-movil-flutter.md) | Framework móvil: Flutter vs React Native | Respuesta enunciado §4 |
| [ADR-013](ADR-013-elementos-normativos.md) | Elementos normativos | Enunciado §8.1 |
| [ADR-014](ADR-014-bff-por-canal.md) | BFF por canal (fan-out intencional) | C2 BFF Web / BFF Mobile |

Respuestas legibles al enunciado (sin abrir cada diagrama): [../README.md](../README.md).
