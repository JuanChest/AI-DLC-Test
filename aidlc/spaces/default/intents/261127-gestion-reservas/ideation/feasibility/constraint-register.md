# Constraint Register — Servicio de gestión de reservas con autenticación y panel de administración

**Upstream**: `intent-statement` (etapa `intent-capture`).

## Technical Constraints

| ID | Constraint | Source | Impact |
|---|---|---|---|
| T-01 | Stack en Python; el framework se propone en etapas de diseño | [Q4] | Condiciona el arranque del proyecto y la elección de librerías |
| T-02 | Sin integración con sistemas existentes: servicio nuevo e independiente | [Q2] | Sin contratos externos que respetar; también sin datos previos que reutilizar |
| T-03 | Sin pasarela de pago externa: el pago se confirma de forma simulada o manual dentro de la plataforma | [Q1] | El "pago en línea" de Q10 no procesa dinero real en esta versión |
| T-04 | Despliegue en Render Cloud, plan gratuito, con cuenta existente sin servicios desplegados | [Q7] | Límites de recursos y posible suspensión por inactividad en el plan gratuito |
| T-05 | Fuera de alcance: integraciones externas, aplicación móvil nativa, notificaciones SMS/push | [Q8] | El diseño no debe incorporar estos canales en esta versión |

## Organizational Constraints

| ID | Constraint | Source | Impact |
|---|---|---|---|
| O-01 | Sin presupuesto ni plazo fijados | [Q5] | No hay referencia para valorar calendario ni coste |
| O-02 | Sin bloqueadores organizativos conocidos (sin change freeze ni prioridades competidas) | [Q6] | No hay frenos internos que restrinjan el trabajo |

## Regulatory Constraints

| ID | Constraint | Source | Impact |
|---|---|---|---|
| R-01 | Protección de datos personales (RGPD / LOPD) aplicable | [Q3] | Registro de usuarios y gestión de reservas deben cumplir la normativa de datos personales |
| R-02 | PCI DSS no seleccionado; no hay procesamiento real de tarjetas en esta versión | [Q3] [Q1] | Sin requisitos de cumplimiento de pagos en esta versión |

## Assumptions & Open Questions

None.
