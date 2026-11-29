# Intent Statement — Servicio de gestión de reservas con autenticación y panel de administración

## Problem Statement

- Se pide desarrollar un servicio de gestión de reservas con autenticación y panel de administración. [desc]
- El problema de negocio: falta de visibilidad de la disponibilidad y del estado de las reservas, con reservas duplicadas o perdidas. [Q1] [Q3]
- El disparador es la oportunidad de mejorar la experiencia de reserva. [Q4]
- El servicio corresponde a la especificación del proyecto de gestión de entradas y control de acceso para eventos culturales; esta primera versión cubre solo una parte de esa especificación. [Q9]

## Target Customer

- Cliente principal (interno): el equipo que gestiona y confirma las reservas, que hoy sufre la falta de visibilidad de la disponibilidad y del estado de las reservas. [Q2] [Q1]
- Operan el sistema dentro de esta primera versión los roles organizador, cliente/usuario, escaneador y administrador. [Q11]
- Prioridades declaradas: facilidad de uso diaria para el equipo de reservas/operaciones, mantenibilidad para el equipo técnico y rapidez y claridad al reservar para los clientes finales. [Q5]

## Success Metrics

- Menos reservas duplicadas o perdidas que en el proceso actual. [Q3]
- Umbral de éxito de esta primera versión: cero reservas duplicadas o perdidas por fallo de gestión. [Q12]

## Initiative Trigger

- Oportunidad de negocio detectada: mejorar la experiencia de reserva. [Q4]
- La especificación del proyecto es la referencia de este servicio y esta primera versión toma solo una parte de ella. [Q9]

## Initial Scope Signal

- [scope] Workflow-selected scope: `mvp`.
- Alcance de producto cerrado: entra lo confirmado en Q10 y Q11, y queda fuera únicamente lo excluido en Q8; no se excluye nada más de la especificación. [Q13]
- Dentro de esta primera versión (confirmado): reglas de reserva con aforo limitado, restricción de edad y límite de entradas por persona; pago en línea dentro de la plataforma; entrada con código QR único con validación por escaneo el día del evento; panel de administración con usuarios, roles, configuración, moderación de eventos y logs de auditoría. [Q10]
- Roles incluidos: organizador, cliente/usuario, escaneador y administrador. [Q11]
- Acceso/autenticación de usuarios (registro e inicio de sesión): dentro de esta primera versión. [Q16]
- Fuera de esta primera versión (confirmado): integraciones externas, aplicación móvil nativa y notificaciones avanzadas (SMS, push). [Q8]
- Requisito de comunicación confirmado: confirmaciones y recordatorios al cliente por correo electrónico y notificación dentro de la aplicación. [Q7] [Q14]

## Assumptions & Open Questions

None.
