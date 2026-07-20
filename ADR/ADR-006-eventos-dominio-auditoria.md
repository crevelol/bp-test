# ADR-006 — Eventos de Dominio y auditoría total

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Eventos |
| **Decisión** | El bus se nombra **Eventos de Dominio**. **Todos** los microservicios (y el Gateway en puntos de AuthZ relevantes) publican acciones auditables. Consumidores: Notificaciones y Auditoría. Kinesis solo en Deployment. |

### Flujo

```text
Microservicios / Gateway → Eventos de Dominio → Notificaciones
                                            → Auditoría → BD Auditoría
```

### Consecuencia en diagramas

C2: publicación teal hacia **Eventos de Dominio**. C3: [`../C3/Auditoria/`](../C3/Auditoria/) y [`../C3/Notificaciones/`](../C3/Notificaciones/). Deployment: Kinesis en [`../Deployment/deployment.mmd`](../Deployment/deployment.mmd).
