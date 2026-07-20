# ADR-002 — Un C2 Container + Deployment oficial

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Modelado C4 |
| **Decisión** | Un solo **Container diagram** (capacidades). Infra AWS (ALB, WAF, Secrets, Cloud Map, Observabilidad, Kinesis, Multi-AZ) en **Deployment**. Flujos runtime en **Dynamic**. |

### Contexto

Un segundo “C2 técnico” no es un tipo C4. Mezclaba container e infraestructura.

### Consecuencia en el paquete

- Container: [`../C2/c2.mmd`](../C2/c2.mmd) (y variante [`../C2/SIMPLIFIED/`](../C2/SIMPLIFIED/)).
- Infra AWS y HA: [`../Deployment/`](../Deployment/) (`.mmd` + `.drawio.xml`; fuera del lienzo C2; ver ADR-001).
- Flujos runtime:
  - OAuth PKCE: [`../Dynamic/dynamic_oauth_pkce.mmd`](../Dynamic/dynamic_oauth_pkce.mmd) · [`../Dynamic/Dynamic_OAuth_PKCE.drawio.xml`](../Dynamic/Dynamic_OAuth_PKCE.drawio.xml)
  - Transferencia / saga: [`../Dynamic/dynamic_transferencia_saga.mmd`](../Dynamic/dynamic_transferencia_saga.mmd) · [`../Dynamic/Dynamic_Transferencia_Saga.drawio.xml`](../Dynamic/Dynamic_Transferencia_Saga.drawio.xml)
  - Detalle de componentes: C3 correspondientes.
