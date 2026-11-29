# Intent Backlog — Servicio de gestión de reservas con autenticación y panel de administración

**Upstream**: `scope-document` y `intent-statement`.

## Prioritized Intent Backlog

| Order | Proto-Unit | Priority | Outcome | Dependencies |
|---|---|---|---|---|
| 1 | Autenticación y panel de administración | Must-have | El equipo interno puede acceder, gestionar usuarios y roles, moderar eventos y consultar logs | Ninguna declarada |
| 2 | Reglas de reserva y disponibilidad | Must-have | Los clientes pueden reservar dentro de aforo, edad y límites por persona | Ninguna declarada más allá del orden técnico obvio |
| 3 | Pago simulado/manual | Must-have | Una reserva puede pasar por la confirmación de pago dentro de la plataforma sin pasarela real | Reglas de reserva disponibles |
| 4 | Entrada QR y escaneo | Must-have | Cada reserva confirmada obtiene una entrada única verificable el día del evento | Reserva confirmada disponible |
| 5 | Comunicación de confirmación y recordatorio | Must-have | Confirmaciones y recordatorios llegan por correo e in-app | Reserva disponible |

## Priority Rationale

- Se prioriza value-first: primero el uso interno autenticado y el panel, seguido de las capacidades que habilitan el recorrido de reserva. [Scope Q2] [Scope Q3]
- Cada proto-Unit debe terminar en una entrega funcional pequeña. [Scope Q5]
- No se ha confirmado una dependencia adicional fuera del orden técnico obvio. [Scope Q4]

## Sequencing

El primer bloque es autenticación + panel de administración. El resto se encadena como entregas pequeñas: reservas y reglas, confirmación de pago simulada/manual, emisión y escaneo de QR, y comunicación por correo e in-app.

## Assumptions & Open Questions

None.
