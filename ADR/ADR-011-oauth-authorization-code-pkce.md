# ADR-011 — Flujo OAuth 2.0: Authorization Code + PKCE

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Autenticación (enunciado §4) |
| **Decisión** | Recomendar **Authorization Code Flow con PKCE** (RFC 7636) para SPA y App Móvil. El IdP emite tokens; el API Gateway solo valida JWT (AuthZ). |

### Por qué

| Motivo | Detalle |
|--------|---------|
| Clientes públicos | SPA y app móvil no pueden guardar `client_secret` de forma segura. |
| PKCE | Evita interceptación del authorization code. |
| Vs Implicit | Deprecado. |
| Vs Client Credentials | Machine-to-machine, no usuarios finales. |
| Vs ROPC | No recomendado (expone credenciales al cliente). |

### Consecuencia en diagramas

- C2: etiquetas `auth OAuth 2.0 + PKCE` desde SPA / App Móvil hacia **IdP OAuth 2.0**.
- Gateway: `valida JWT` contra el IdP.
- Dynamic: [`../Dynamic/dynamic_oauth_pkce.mmd`](../Dynamic/dynamic_oauth_pkce.mmd) · [`../Dynamic/Dynamic_OAuth_PKCE.drawio.xml`](../Dynamic/Dynamic_OAuth_PKCE.drawio.xml).
