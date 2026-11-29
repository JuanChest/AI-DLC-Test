# Intent Capture & Framing — Questions

## Sources

- [desc] Initial description: "Quiero desarrollar un servicio de gestión de reservas con autenticación y panel de administración"
- [scope] Workflow-selected scope: `mvp`.

## Q1. [Producto] Problema de negocio

¿Qué problema de negocio resuelve este servicio de gestión de reservas con autenticación y panel de administración? (Por ejemplo: reservas gestionadas a mano, errores de doble reserva, falta de visibilidad de la disponibilidad.)

A. Reservas gestionadas a mano, con errores y pérdida de tiempo
B. Falta de visibilidad de la disponibilidad y del estado de las reservas
C. Experiencia deficiente para quien reserva
D. Gestión administrativa dispersa (hojas de cálculo, herramientas sueltas)
E. Not yet defined
X. Other (please specify)

[Answer]: B

## Q2. [Producto] Cliente y dolor

¿Quién es el cliente principal de este servicio (interno o externo) y qué dolor experimenta hoy?

A. Externos: personas u organizaciones que reservan un servicio
B. Internos: el equipo que gestiona y confirma las reservas
C. Ambos: clientes externos y equipo interno
D. Otro grupo
E. Not identified
X. Other (please specify)

[Answer]: B

## Q3. [Producto] Métricas de éxito

¿Qué métricas dirán que esta primera versión tuvo éxito?

A. Menos tiempo de gestión por reserva
B. Menos reservas duplicadas o perdidas
C. Más reservas completadas sin intervención manual
D. Satisfacción de quien reserva (facilidad y claridad)
E. Not yet defined
X. Other (please specify)

[Answer]: B

## Q4. [Producto] Disparador de la iniciativa

¿Qué desencadena esta iniciatura ahora? (presión del mercado, deuda tecnológica, regulación, oportunidad detectada)

A. Oportunidad: mejorar la experiencia de reserva
B. Limitaciones del proceso actual (hojas de cálculo o herramientas actuales)
C. Falta de información centralizada para tomar decisiones
D. Iniciativa planificada, sin un disparador puntual
E. Not identified
X. Other (please specify)

[Answer]: A

## Q5. [Partes interesadas] Stakeholders clave (select all that apply)

¿Quiénes son las partes interesadas clave y a qué le dan prioridad? (selecciona todas las que apliquen)

A. Dirección/propietario: ingresos y ocupación
B. Equipo de reservas/operaciones: facilidad de uso diaria
C. Equipo técnico: mantenibilidad del sistema
D. Clientes finales: rapidez y claridad al reservar
E. Not identified
X. Other (please specify)

[Answer]: B, C, D

## Q6. [Partes interesadas] Decisión e influencia

¿Quién decide el alcance y la prioridad de lo que se construye, y quién influye en esas decisiones?

A. Dirección/propietario decide; el equipo operativo influye
B. Una sola persona decide e influye
C. Varios deciden en conjunto (dirección, operaciones y técnico)
D. Todavía no está definido quién decide
E. Not identified
X. Other (please specify)

[Answer]: D

## Q7. [Partes interesadas] Comunicación y reportes

¿Qué requisitos de comunicación o cadencia de reportes debe cubrir el sistema?

A. Confirmaciones y recordatorios al cliente
B. Informes periódicos para dirección (ocupación, reservas)
C. Ambos
D. None
E. Not yet defined
X. Other (please specify)

[Answer]: A

## Q8. [Alcance] Límite de esta primera versión (select all that apply)

Con el alcance MVP ya elegido para este trabajo, ¿qué debería quedar FUERA de esta primera versión? (selecciona todas las que apliquen)

A. Pagos en línea
B. Integraciones externas (calendarios de terceros, pasarelas, APIs de terceros)
C. Aplicación móvil nativa
D. Notificaciones avanzadas (SMS, push)
E. None — nada más queda fuera
X. Other (please specify)

[Answer]: B, C, D

## Consolidated Summary Confirmation

- Problema principal: falta de visibilidad de la disponibilidad y del estado de las reservas (Q1)
- Cliente principal: interno — el equipo que gestiona y confirma las reservas (Q2)
- Métrica de éxito: menos reservas duplicadas o perdidas, con umbral de cero reservas duplicadas o perdidas por fallo de gestión (Q3, Q12)
- Disparador de la iniciativa: oportunidad de mejorar la experiencia de reserva (Q4)
- Partes interesadas: equipo de reservas/operaciones, equipo técnico y clientes finales (Q5)
- Quién decide el alcance y la prioridad: el equipo que gestiona y confirma las reservas; quién influye: aún no definido (Q15, Q6)
- Comunicación: confirmaciones y recordatorios al cliente por correo electrónico y notificación dentro de la aplicación (Q7, Q14)
- Fuera de esta primera versión: integraciones externas, aplicación móvil nativa y notificaciones avanzadas (SMS, push); no se excluye nada más de la especificación (Q8, Q13)
- Documento del proyecto: es la especificación; esta primera versión cubre lo confirmado en Q10 y Q11 (Q9, Q13)
- En esta primera versión entran: reglas de reserva (aforo limitado, restricción de edad y límite de entradas por persona), pago en línea dentro de la plataforma, entrada con código QR único con validación por escaneo el día del evento, y panel de administración con usuarios, roles, configuración, moderación de eventos y logs de auditoría (Q10)
- Roles del sistema: organizador, cliente/usuario, escaneador y administrador (Q11)
- Autenticación de usuarios (registro e inicio de sesión): dentro de esta primera versión (Q16)
- Alcance del trabajo elegido para este flujo: mvp
- Supuestos: ninguno pendiente; los 4 supuestos anteriores se resolvieron con Q12–Q15

- Looks correct
- Request changes

[Answer]: Looks correct

## Requested Changes Feedback

What should change?

[Answer]: analizar el documento PDF adjunto antes de confirmar el resumen

## Q9. [Producto] Papel del documento adjunto

El documento "Sistema-eventos-culturales-Ágora Ticket.pdf" describe una plataforma web de gestión de entradas y control de acceso para eventos culturales de la Casa de la Música. ¿Es este el proyecto que vamos a construir en este flujo?

A. Sí, es la especificación del proyecto que vamos a construir
B. Es la especificación, pero esta primera versión solo cubre una parte
C. Es una referencia de un sistema parecido, no este proyecto
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: B

## Q10. [Alcance] Elementos del documento en esta primera versión (select all that apply)

Del documento, ¿qué elementos forman parte de esta primera versión? (selecciona todos los que apliquen)

A. Reglas de reserva: aforo limitado, restricción de edad y límite de entradas por persona
B. Pago en línea dentro de la plataforma para eventos de pago
C. Entrada con código QR único y validación por escaneo el día del evento
D. Panel de administración: usuarios, roles, configuración, moderación de eventos y logs de auditoría
E. Not yet defined
X. Other (please specify)

[Answer]: A, B, C, D

## Q11. [Partes interesadas] Roles que operan el sistema (select all that apply)

¿Cuáles de estos roles del documento forman parte del sistema? (selecciona todos los que apliquen; en Other puedes añadir Visitante u otro rol)

A. Organizador: crea y gestiona los eventos (la Casa de la Música)
B. Cliente/usuario: se registra, reserva o compra entradas y asiste
C. Escaneador: valida las entradas el día del evento
D. Administrador: usuarios, roles, configuración, moderación y auditoría
E. Not identified
X. Other (please specify)

[Answer]: A, B, C, D

## Assumption Confirmation

- El umbral numérico de la métrica de éxito no está definido; se medirá contra el nivel actual de reservas duplicadas o perdidas. [assumption]
- Esta primera versión cubre solo una parte de la especificación; se asume que entra lo confirmado en Q10 y Q11 y que lo no listado queda para una versión posterior. [assumption]
- El canal de los recordatorios al cliente no está definido; SMS y push quedan fuera de esta versión. [assumption]
- No está definido quién decide el alcance ni quién influye; el mapa no asigna autoridad de decisión. [assumption]

A. Accept assumptions
B. Convert to follow-up questions

[Answer]: B. Convert to follow-up questions

## Q12. [Producto] Umbral de la métrica de éxito

Convertido del supuesto sobre la métrica de éxito: "menos reservas duplicadas o perdidas" (Q3). ¿Qué umbral numérico fija para esta primera versión?

A. Cero reservas duplicadas o perdidas por fallo de gestión
B. Reducir a la mitad las reservas duplicadas o perdidas respecto al nivel actual
C. Definir el umbral en la etapa de requisitos de este flujo
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A

## Q13. [Alcance] Qué queda fuera de esta primera versión

Convertido del supuesto sobre "solo una parte" de la especificación (Q9). Más allá de lo excluido en Q8, ¿qué queda fuera de esta primera versión?

A. Nada más: entra lo confirmado en Q10 y Q11, y quedan fuera lo excluido en Q8
B. Además quedan fuera funciones de la especificación que yo detallo en Other
C. Aún no está claro qué queda fuera
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A

## Q14. [Producto] Canal de confirmaciones y recordatorios

Convertido del supuesto sobre el canal de comunicación (Q7). ¿Por qué canal llegan las confirmaciones y recordatorios al cliente? (SMS y push quedan fuera, Q8)

A. Correo electrónico
B. Notificación dentro de la aplicación (in-app)
C. Ambos: correo electrónico y notificación in-app
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: C

## Q15. [Partes interesadas] Quién decide el alcance

Convertido del supuesto sobre quién decide (Q6). ¿Quién decide el alcance y la prioridad de lo que se construye?

A. Dirección o propietario de la institución
B. El equipo que gestiona y confirma las reservas
C. Una sola persona responsable del proyecto
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: B

## Q16. [Alcance] Autenticación de usuarios

La descripción inicial pide explícitamente autenticación. ¿El acceso/autenticación de usuarios (registro e inicio de sesión) entra en esta primera versión?

A. Sí, entra: registro e inicio de sesión de usuarios
B. No entra en esta primera versión; se aplaza
C. Solo el registro de usuarios, sin inicio de sesión todavía
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A
