# ADR-008 — Nombres portables en C1/C2; AWS en Deployment

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Modelado |
| **Decisión** | C1/C2: Email Provider, Push/SMS Provider, **Eventos de Dominio**, Contenido Estático. Deployment: SES, SNS, CloudFront, S3, ALB, Secrets Manager, etc. |

### Consecuencia en diagramas

Los lienzos C1/C2 del paquete usan nombres portables; los servicios AWS concretos viven en [`../Deployment/deployment.mmd`](../Deployment/deployment.mmd) (CloudFront, S3, WAF, ALB, SES, SNS, Kinesis, Secrets Manager, KMS, etc.).
