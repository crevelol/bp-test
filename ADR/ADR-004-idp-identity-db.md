# ADR-004 — IdP autentica; Identity DB solo negocio

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Identidad |
| **Decisión** | Login y credenciales solo en el **IdP**. **Identity DB** guarda únicamente datos de negocio: `IdP subject` ↔ `Cliente BP`, estado onboarding, último login, dispositivo preferido. **No** usuarios completos, passwords ni MFA. |

### Consecuencia en diagramas

- Clientes → IdP: autenticación (OAuth 2.0 + PKCE; ver [ADR-011](ADR-011-oauth-authorization-code-pkce.md)).
- Gateway → IdP: validación JWT / JWKS.
- Identity → IdP: provision/enlace admin; Identity DB = mapeo de negocio ([`../C3/Identity/`](../C3/Identity/)).
