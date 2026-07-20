# Banca Internet BP — Paquete C4

Arquitectura bajo el [modelo C4](https://c4model.com): contexto (C1), contenedores (C2) y componentes (C3).

**Documento consolidado (PDF):** [BP_Banca_Internet_Arquitectura_C4.pdf](BP_Banca_Internet_Arquitectura_C4.pdf) — arquitectura C4, ADRs, normativa y diagramas en un solo entregable.

**Enunciado:** [01-enunciado-reto-bp.md](01-enunciado-reto-bp.md)

---

## Respuestas explícitas al enunciado (§4)

### 1) Framework multiplataforma — 2 opciones y elección

| Opción | Rol | Justificación |
|--------|-----|---------------|
| **Flutter** | **Elección** | Un codebase Dart para iOS/Android, UI consistente, buen rendimiento y soporte maduro de biometría local + Keychain/Keystore (alineado con onboarding facial y métodos de ingreso). |
| **React Native** | Alternativa | Reutiliza talento JS/TS de la SPA React y ecosistema maduro; se descarta como primaria por preferir UI/runtime más homogéneo en Flutter. |

La SPA web permanece en **React**. En C2 el contenedor se etiqueta `App Movil [Container: Flutter]`.

Detalle: [ADR-012](ADR/ADR-012-framework-movil-flutter.md).

### 2) Mejor flujo OAuth 2.0

**Recomendación: Authorization Code + PKCE** (RFC 7636).

- SPA y App Móvil son clientes públicos: no pueden guardar un `client_secret` de forma segura.
- PKCE mitiga la interceptación del authorization code.
- Implicit está deprecado; Client Credentials no aplica a usuarios finales; ROPC no se recomienda.

En C2: `SPA` / `App Movil` → `IdP OAuth 2.0` con etiqueta `auth OAuth 2.0 + PKCE`; el **API Gateway** valida JWT.

Detalle: [ADR-011](ADR/ADR-011-oauth-authorization-code-pkce.md).

---

## Normativa (§8.1)

Documento dedicado: [08-normativa-entidades-financieras.md](08-normativa-entidades-financieras.md) · [ADR-013](ADR/ADR-013-elementos-normativos.md).

---

## Decisiones arquitectónicas (ADR)

Carpeta [ADR/](ADR/) — registro completo **ADR-001 … ADR-014** (paquete entregable):

| ADR | Tema |
|-----|------|
| [001](ADR/ADR-001-alb-waf-en-deployment.md) | ALB/WAF en Deployment |
| [002](ADR/ADR-002-c2-container-y-deployment.md) | C2 Container + Deployment |
| [003](ADR/ADR-003-saga-transferencias-pagos.md) | Saga Transferencias / Pagos |
| [004](ADR/ADR-004-idp-identity-db.md) | IdP vs Identity DB |
| [005](ADR/ADR-005-capa-integracion-core.md) | Integración delante del Core |
| [006](ADR/ADR-006-eventos-dominio-auditoria.md) | Eventos de Dominio / Auditoría |
| [007](ADR/ADR-007-resiliencia-y-correlacion.md) | Resiliencia y correlación |
| [008](ADR/ADR-008-nombres-portables.md) | Nombres portables vs AWS |
| [009](ADR/ADR-009-cache-solo-lecturas-estables.md) | Cache solo lecturas estables |
| [010](ADR/ADR-010-notificaciones-consulta-preferencias.md) | Notificaciones → Prefs API |
| [011](ADR/ADR-011-oauth-authorization-code-pkce.md) | OAuth Authorization Code + PKCE |
| [012](ADR/ADR-012-framework-movil-flutter.md) | Flutter vs React Native |
| [013](ADR/ADR-013-elementos-normativos.md) | Elementos normativos |
| [014](ADR/ADR-014-bff-por-canal.md) | BFF por canal |

Índice: [ADR/README.md](ADR/README.md).

---

## Estructura del paquete

```
C4 Diagrams/
  README.md                          ← este archivo (respuestas §4)
  BP_Banca_Internet_Arquitectura_C4.pdf  ← entregable consolidado
  01-enunciado-reto-bp.md
  08-normativa-entidades-financieras.md
  ADR/                               ← ADR-001 … ADR-014 (registro completo)
  C1/          *.mmd · *.drawio.xml · *.drawio.png
  C2/          *.mmd · *.drawio.xml · *.drawio.png
  C2/SIMPLIFIED/  idem
  C3/<Zoom>/   *.mmd · *.drawio.xml · *.drawio.png
  Deployment/  *.mmd · *.drawio.xml   ← infra AWS / HA Multi-AZ
  Dynamic/     *.mmd · *.drawio.xml   ← flujos runtime (OAuth, saga)
```

### Diagramas C3

| Zoom | Carpeta |
|------|---------|
| Identity | `C3/Identity/` |
| Onboarding | `C3/Onboarding/` |
| Biometric | `C3/Biometric/` |
| Datos Basicos | `C3/DatosBasicos/` |
| Movimientos | `C3/Movimientos/` |
| Perfil Detalle | `C3/PerfilDetalle/` |
| Transferencias | `C3/Transferencias/` |
| Pagos | `C3/Pagos/` |
| Notificaciones | `C3/Notificaciones/` |
| Auditoria | `C3/Auditoria/` |

### Deployment y Dynamic (complemento C4)

| Diagrama | Archivos | Cierra |
|----------|----------|--------|
| Deployment (prod AWS, Multi-AZ) | [`deployment.mmd`](Deployment/deployment.mmd) · [`Deployment.drawio.xml`](Deployment/Deployment.drawio.xml) | ADR-001, ADR-002, ADR-008 |
| Dynamic — OAuth + PKCE | [`dynamic_oauth_pkce.mmd`](Dynamic/dynamic_oauth_pkce.mmd) · [`Dynamic_OAuth_PKCE.drawio.xml`](Dynamic/Dynamic_OAuth_PKCE.drawio.xml) | ADR-002, ADR-011 |
| Dynamic — Transferencia / saga | [`dynamic_transferencia_saga.mmd`](Dynamic/dynamic_transferencia_saga.mmd) · [`Dynamic_Transferencia_Saga.drawio.xml`](Dynamic/Dynamic_Transferencia_Saga.drawio.xml) | ADR-002, ADR-003 |

Convención de naming alineada a C2: **Movimientos**, **Perfil Detalle**, **Plataforma Core**, **Sistema Detalle Cliente**, **Eventos de Dominio**, mismos colores C4 (contenedor `#23A2D9`, componente `#63BEF2`, Core/Detalle `#CCCCCC`, providers `#8C8496`, notas `#FFF2CC`).
