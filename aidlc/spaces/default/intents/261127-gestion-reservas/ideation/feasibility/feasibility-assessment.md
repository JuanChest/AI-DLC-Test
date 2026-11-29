# Feasibility Assessment — Servicio de gestión de reservas con autenticación y panel de administración

**Upstream**: `intent-statement` (etapa `intent-capture`) — problema, alcance confirmado (Q1–Q16) y métrica de éxito (cero reservas duplicadas o perdidas).

## Technical Viability

- Servicio nuevo e independiente, sin integración con sistemas existentes: no hay contratos externos que negociar ni sistemas legados que respetar. [Q2]
- Stack: Python confirmado; el framework se propone en etapas posteriores de diseño. [Q4]
- Funcionalidad pedida en esta primera versión (reglas de reserva con aforo, restricción de edad y límite de entradas; pago simulado o manual dentro de la plataforma; entrada con QR y escaneo; panel de administración; autenticación de registro e inicio de sesión) es construible con un solo servicio web convencional. [Q10] [Q11] [Q16] [Q1]
- Despliegue en Render Cloud con plan gratuito, con cuenta ya existente sin servicios desplegados: el proveedor es viable para el alcance mvp; el plan gratuito impone límites de recursos y de actividad que hay que tener en cuenta en el diseño (ver constraint-register). [Q7]
- Viabilidad técnica global: **viable**. No se detecta incertidumbre técnica significativa que bloquee el alcance mvp.

## Risk Analysis

- Riesgo principal: el pago queda confirmado de forma simulada o manual dentro de la plataforma, sin pasarela real; esto cierra el hallazgo R-04 de la etapa anterior pero significa que el "pago en línea" de Q10 no procesará dinero de verdad en esta versión. [Q1]
- El plan gratuito de Render Cloud puede suspender o limitar el servicio por inactividad o por recursos; es aceptable para una primera versión, pero condiciona cualquier demostración o piloto. [Q7]
- Sin presupuesto ni plazo fijados, no hay referencia con la que valorar el calendario; la viabilidad económica queda sin determinar. [Q5]
- RGPD / LOPD aplica por tratar datos personales de clientes; sin pasarela real no aplica PCI DSS. [Q3]

## Effort Estimate

- Alcance mvp con autenticación, reglas de reserva, QR, panel de administración y notificaciones por correo e in-app: esfuerzo de desarrollo moderado para un solo desarrollador o equipo pequeño, sin integraciones externas que alarguen el camino. [Q10] [Q11] [Q16] [Q7] [Q2]
- El esfuerzo exacto se estima en etapas posteriores (scope-definition y planificación por unidades).

## Integration Constraints

- Ninguna integración con sistemas existentes. [Q2]
- Integraciones externas, aplicación móvil nativa y notificaciones avanzadas (SMS, push) quedan fuera de esta primera versión. [Q8]
- Sin pasarela de pago externa en esta versión. [Q1]

## Regulatory Constraints

- Protección de datos personales (RGPD / LOPD) aplicable al registrar usuarios y gestionar reservas. [Q3]
- PCI DSS no seleccionado; sin procesamiento real de tarjetas en esta versión. [Q3] [Q1]

## Assumptions & Open Questions

- [Q5] Presupuesto y plazo sin fijar: la viabilidad económica y de calendario queda sin determinar hasta que se fijen. `[assumption]`
