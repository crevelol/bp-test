# ADR-013 — Elementos normativos (entidades financieras)

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Cumplimiento (enunciado §8.1) — **Ecuador** |
| **Decisión** | La arquitectura asume controles normativos y de seguridad financiera **ecuatorianos**; se documentan aquí (no como nodos legales en C1/C2). |

| Ámbito | Elementos |
|--------|-----------|
| Datos personales | Constitución art. 66.19; **LOPDP** (R.O. 459, 2021) + Reglamento (D.E. 904, 2023); SPDP |
| Sistema financiero | **COMF**; normas **SB** (canales electrónicos); Ley Fintech (2022) si aplica |
| Seguridad | Normas SB + ISO 27001; TLS 1.2+; cifrado en reposo (KMS en Deployment) |
| Pagos | PCI-DSS si aplica; tokenización vía Core |
| Autenticación fuerte | MFA / step-up en IdP; biometría (datos sensibles LOPDP) |
| ALA/CFT | Ley lavado de activos (R.O. 610, 2024) + Reglamento (D.E. 298, 2026) |
| Auditoría | Trazabilidad append-only y política de retención en BD Auditoría |
| Continuidad | BCP/DR (backups cross-region / réplicas Multi-AZ en Deployment) |

Documento legible consolidado: [../08-normativa-entidades-financieras.md](../08-normativa-entidades-financieras.md).
