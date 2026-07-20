# ADR-010 — Notificaciones consulta Preferencias (no Prefs DB)

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Bounded context |
| **Decisión** | `Eventos de Dominio → Notificaciones → Preferencias Notificacion (API) → Prefs DB`. **Notificaciones** no accede a Prefs DB; **Preferencias Notificacion** es dueña de sus datos. |

### Consecuencia en C3

El componente `PrefsApiClient` consulta el contenedor **Preferencias Notificacion** por API; no hay relación directa Notificaciones → Prefs DB.
