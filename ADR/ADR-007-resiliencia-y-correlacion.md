# ADR-007 — Resiliencia y correlación (nota lateral en C2)

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada (alcance ampliado) |
| **Ámbito** | Cross-cutting |
| **Decisión** | **Timeout + Circuit Breaker + Retry** aplican a **todas** las salidas HTTP hacia sistemas externos (Core, Sistema Detalle, Red Interbancaria, Proveedor Facial, providers de notificación). **Idempotency Key** solo en escrituras (Transferencias / Pagos). En C2 la nota lateral existente sigue anclada a Transferencias/Pagos; el alcance transversal se declara aquí y se modela como componente `ResiliencePolicy` en los C3 afectados. Correlation ID y API versioning en el API Gateway. |

| Concern | Dónde |
|---------|--------|
| Circuit breaker + retry + timeout (lecturas y escrituras) | ADR-007 + C3: Transferencias, Pagos, Movimientos, Perfil Detalle, Biometric (y demás adapters HTTP externos) |
| Idempotency Key | Nota C2 + flujos de escritura (Transferencias / Pagos) |
| API versioning / routing / JWT / rate limit | API Gateway |
| Correlation ID | Gateway → cadena hasta Auditoría |
