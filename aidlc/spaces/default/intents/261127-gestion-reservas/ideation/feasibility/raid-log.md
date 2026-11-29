# RAID Log — Servicio de gestión de reservas con autenticación y panel de administración

**Upstream**: `intent-statement` (etapa `intent-capture`).

## Risks

| ID | Risk | Severity | Source |
|---|---|---|---|
| RK-01 | El plan gratuito de Render Cloud puede suspender o limitar el servicio por inactividad o recursos | Medium | [Q7] |
| RK-02 | El pago simulado o manual puede no satisfacer la expectativa de "pago en línea" si se espera dinero real | Medium | [Q1] [Q10] |
| RK-03 | Sin plazo fijado, el proyecto puede crecer sin referencia de calendario | Low | [Q5] |

## Assumptions

| ID | Assumption | Source |
|---|---|---|
| A-01 | Cuenta de Render Cloud disponible y utilizable para el despliegue inicial | [Q7] |
| A-02 | El framework Python se podrá elegir en etapas de diseño sin bloquear el inicio | [Q4] |

## Issues

| ID | Issue | Status | Source |
|---|---|---|---|
| I-01 | Presupuesto y plazo sin definir | Abierto — bloquea la estimación económica y de calendario | [Q5] |

## Dependencies

| ID | Dependency | Type | Source |
|---|---|---|---|
| D-01 | Cuenta de Render Cloud en uso | Externa (proveedor) | [Q7] |
| D-02 | Normativa RGPD / LOPD en el diseño del registro de usuarios | Regulatoria | [Q3] |

## Assumptions & Open Questions

- [Q5] ¿Cuándo se fijan presupuesto y plazo? Abierto hasta que la persona los defina. `[assumption]`
