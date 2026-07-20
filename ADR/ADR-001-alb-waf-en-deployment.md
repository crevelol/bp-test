# ADR-001 — ALB y WAF en Deployment (no en C2)

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Entrada API / modelado C4 |
| **Decisión** | En el **Container diagram (C2)**: `SPA \| App → API Gateway → BFF → microservicios`. En **Deployment (prod AWS)**: `WAF → ALB Multi-AZ → API Gateway → …`. Assets: `SPA → CDN → Object Storage` (ambos niveles). |

### Contexto

c4model.com indica que load balancers, clustering y failover varían por ambiente y van en **deployment diagrams**, no en el container diagram.

### Por qué

1. Cumple la regla oficial del Container diagram.
2. Sigue mostrando HA Multi-AZ donde corresponde (Deployment + texto del assessment).
3. Evita confundir assets SPA con tráfico API.

### Alternativa AWS nativa

```text
WAF → API Gateway → VPC Link → ALB → BFF (ECS/Fargate)
```

### Artefacto

Diagrama de Deployment (prod AWS, Multi-AZ): [`../Deployment/deployment.mmd`](../Deployment/deployment.mmd) · [`../Deployment/Deployment.drawio.xml`](../Deployment/Deployment.drawio.xml).
