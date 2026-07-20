# ADR-014 — BFF por canal (fan-out intencional)

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Integración / canales |
| **Decisión** | Mantener **un BFF por canal** (Web y Mobile). El fan-out de BFF Mobile hacia Identity, Onboarding, Biometric, Datos Básicos, Movimientos, Transferencias, Pagos, Perfil Detalle y Preferencias es **intencional**: agregación y adaptación de payload por canal, sin estado de negocio en el BFF. |

### Por qué no descomponer

1. El BFF no orquesta sagas de dinero (eso vive en Transferencias/Pagos).
2. HA del BFF se resuelve en Deployment (réplicas Multi-AZ, health checks en [`../Deployment/deployment.mmd`](../Deployment/deployment.mmd)), no partiendo el contenedor.
3. Tolerancia a fallos hacia downstream: timeouts + Circuit Breaker por dependencia ([ADR-007](ADR-007-resiliencia-y-correlacion.md)).

### Consecuencia en diagramas

C2 conserva BFF Web / BFF Mobile como containers. No se añade C3 del BFF ni notas laterales nuevas en el diagrama.
