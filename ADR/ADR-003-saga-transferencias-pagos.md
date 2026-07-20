# ADR-003 — Saga en Transferencias y Pagos

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Consistencia distribuida |
| **Decisión** | Orquestar transferencias y pagos con **Saga + compensaciones**. No va en el nombre del contenedor C2; se detalla en C3 y Dynamic. |

### Consecuencia en diagramas

- C2: contenedores **Transferencias** / **Pagos**.
- C3: `SagaOrchestrator` en [`../C3/Transferencias/`](../C3/Transferencias/) y [`../C3/Pagos/`](../C3/Pagos/).
- Dynamic: [`../Dynamic/dynamic_transferencia_saga.mmd`](../Dynamic/dynamic_transferencia_saga.mmd) · [`../Dynamic/Dynamic_Transferencia_Saga.drawio.xml`](../Dynamic/Dynamic_Transferencia_Saga.drawio.xml) (camino feliz + compensación).
