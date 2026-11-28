Sistema web de gestión de entradas y control de acceso para
eventos culturales de Agora_Ticket
Descripción general del proyecto
El programa es una plataforma web con la que la Casa de la Música publica sus
eventos culturales y las personas se registran o compran su entrada sin pasar por
taquilla.
El organizador crea cada evento y deﬁne su fecha, su aforo limitado, si es gratuito
o de pago, el precio y si está restringido a mayores de edad.
El usuario se registra, explora la cartelera y elige un evento, y el sistema aplica las
reglas antes de aceptar la solicitud. Comprueba que la persona sea mayor de
edad cuando el evento lo exige, que aún queden cupos y que, en los eventos
gratuitos, no supere el límite de tickets por persona.
En los eventos de pago, el pago se realiza dentro de la misma plataforma, y solo
cuando se conﬁrma el sistema emite la entrada. Esa entrada se entrega como un
código QR único, vinculado a la persona y al evento, que el usuario consulta o
descarga desde su cuenta.
El día del evento, el escaneador lee el código con su dispositivo y el sistema
veriﬁca que la entrada exista, que corresponda a ese evento y que no haya sido
usada. Responde al instante si es válida, ya usada, de otro evento o inválida, y
marca como usada la que se acepta, de modo que una captura copiada no sirva
para entrar dos veces.
Todo esto funciona con roles diferenciados: el usuario compra y consulta sus
entradas, el organizador gestiona sus eventos y revisa ventas y asistencia, el
escaneador solo valida el ingreso, y el administrador controla usuarios, roles y
conﬁguración general. Así, el sistema cubre todo el recorrido de un asistente,
desde que descubre el evento hasta que entra, y le da a la institución control
sobre el aforo, los pagos y la asistencia real.
Roles Descripción
propuestos
Organizador Responsable de crear y gestionar los eventos creados.
Cliente/Usuario Persona registrada en el sistema que compra tickets y asiste a los
eventos.
Escaneador Personal de ingreso que valida las entradas el día del evento.
Administrador Encargado del control general del sistema, gestión de usuarios,
moderación de eventos (Cancelarlos si detecta inconsistencias) y
revisión de logs de auditoría.
Visitante Persona no autenticada que navega el sistema de forma libre.
