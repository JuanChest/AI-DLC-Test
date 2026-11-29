# Scope Document — Servicio de gestión de reservas con autenticación y panel de administración

**Upstream**: `intent-statement` (intent-capture); `feasibility-assessment` y `constraint-register` (feasibility).

## Scope Boundary

### En esta primera versión

- Reglas de reserva: aforo limitado, restricción de edad y límite de entradas por persona. [Q10]
- Pago simulado o manual dentro de la plataforma; no se procesa dinero real ni se integra una pasarela externa en esta versión. [Feasibility Q1]
- Entrada con código QR único y validación por escaneo el día del evento. [Q10]
- Registro e inicio de sesión de usuarios. [Q16]
- Panel de administración con usuarios, roles, configuración, moderación de eventos y logs de auditoría. [Q10]
- Roles: organizador, cliente/usuario, escaneador y administrador. [Q11]
- Confirmaciones y recordatorios por correo electrónico y notificación dentro de la aplicación. [Q7] [Q14]

### Fuera de esta primera versión

- Integraciones externas, incluidas pasarelas de pago y APIs de terceros. [Q8] [Feasibility Q1]
- Aplicación móvil nativa. [Q8]
- SMS y push avanzados. [Q8]

## Minimum Viable Scope

Todo lo confirmado en Q10, Q11 y Q16 forma el mínimo viable; no se recorta ni difiere ningún bloque dentro de esta primera versión. [Scope Q1]

## Priorities

- **Must-have**: autenticación y registro; reglas de reserva; pago simulado o manual; QR y escaneo; panel de administración; roles; logs de auditoría; comunicación por correo e in-app.
- **Priority sequence**: value-first. [Scope Q2]
- **First block**: autenticación y panel de administración, porque prioriza el uso interno del equipo que gestiona y confirma reservas. [Scope Q3]
- **Success threshold**: cero reservas duplicadas o perdidas por fallo de gestión. [Intent Q12]

## Delivery Approach

- Varias entregas pequeñas, cada una funcional. [Scope Q5]
- No se identifican dependencias más allá del orden técnico obvio. [Scope Q4]
- Render Cloud con plan gratuito es el destino inicial de despliegue. [Feasibility Q7]

## Assumptions & Open Questions

- Presupuesto y plazo siguen sin fijarse; no bloquean el alcance confirmado, pero impiden estimar calendario y coste. [Feasibility Q5]

None.
