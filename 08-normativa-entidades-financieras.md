# 8.1 Elementos normativos — Banca Internet BP

Respuesta al enunciado §8.1. Detalle de decisión: [ADR-013](ADR/ADR-013-elementos-normativos.md).

Marco de referencia: **Ecuador** (normativa vigente a julio 2026). No se usa la Ley 1581 de 2012 (Colombia).

## Elementos normativos relevantes

| Ámbito | Norma / control (Ecuador / industria) | Cómo lo cubre la arquitectura |
|--------|---------------------------------------|-------------------------------|
| **Datos personales** | **Constitución** art. 66 num. 19; **Ley Orgánica de Protección de Datos Personales (LOPDP)** (R.O. Suplemento 459, 26-may-2021, vigente); **Reglamento General** (Decreto Ejecutivo 904, R.O. Suplemento 435, 13-nov-2023); autoridad **SPDP**. Principios: minimización, finalidad, consentimiento / base legítima. | Identity DB solo mapeo de negocio (sin credenciales); Perfil Detalle bajo demanda; Preferencias como dueño de canal; secretos y PII fuera del código (KMS) |
| **Sistema financiero / canales digitales** | **Código Orgánico Monetario y Financiero (COMF)**; supervisión **Superintendencia de Bancos (SB)** — Codificación de Normas (canales electrónicos, seguridad de la información); **Ley Fintech** (servicios financieros tecnológicos, R.O. 215, dic-2022) cuando aplique. | API Gateway (JWT, rate limit, Correlation ID); WAF → ALB Multi-AZ en Deployment; BFF por canal; resiliencia ADR-007 |
| **Seguridad de la información** | Normas SB de seguridad en canales electrónicos (autenticación fuerte, cifrado en tránsito/reposo); **ISO 27001** como marco de controles; TLS 1.2+. | API Gateway; Secrets Manager + KMS; observabilidad (logs/traces); MFA / step-up en IdP |
| **Pagos / datos de tarjeta** | COMF (medios de pago); **PCI-DSS** si hay datos de tarjeta | Tokenización y ejecución monetaria en **Plataforma Core**; microservicios no almacenan PAN |
| **Autenticación fuerte** | Normas SB: autenticación fuerte en transacciones por canales electrónicos; LOPDP (datos biométricos como sensibles) | **IdP OAuth 2.0 + PKCE** (credenciales + MFA); biometría facial en onboarding vía proveedor; biometría local post-onboarding |
| **Notificación de movimientos** | Exigencia del enunciado + buenas prácticas SB de protección al usuario financiero; tratamiento de contacto bajo LOPDP | **Eventos de Dominio → Notificaciones** con mínimo 2 canales (Email y Push/SMS) según preferencias |
| **Auditoría y retención** | Trazabilidad para supervisión SB y ejercicio de derechos LOPDP; conservación según política interna / normativa aplicable | Contenedor **Auditoria** + **BD Auditoria** append-only |
| **Prevención de lavado (ALA/CFT)** | **Ley Orgánica de Prevención, Detección y Combate del Delito de Lavado de Activos y de la Financiación de Otros Delitos** (R.O. Suplemento 610, 29-jul-2024; sujetos obligados: bancos); **Reglamento General** (Decreto Ejecutivo 298, R.O. 216, 2-feb-2026) | FraudValidation / validaciones previas a saga; Correlation ID y auditoría de acciones; ejecución monetaria en Core |
| **Continuidad del negocio** | Expectativas de continuidad operativa SB / COMF; BCP/DR | HA Multi-AZ, backups cross-region / réplicas (Deployment) |

## Relación con garantías del enunciado §8.2

Las garantías de HA, tolerancia a fallos, DR, seguridad, monitoreo, excelencia operativa y auto-healing se materializan en la capa de Deployment y en políticas transversales ([ADR-007](ADR/ADR-007-resiliencia-y-correlacion.md)); no se modelan como nodos legales en C1/C2.
