# ADR-009 — Cache solo lecturas estables

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Cache |
| **Decisión** | Redis (`Cache Lecturas Estables`) cachea **datos básicos, productos, catálogos y configs**. **No** se cachea el histórico de movimientos (consistencia financiera) ni el perfil detalle (bajo valor de hit / frescura). |

### Consecuencia en C3

- **Datos Basicos**: Cache-Aside + TTL + invalidación + Refresh-Ahead.
- **Movimientos** / **Perfil Detalle**: nota explícita “NO cache local (ADR-009)”.
