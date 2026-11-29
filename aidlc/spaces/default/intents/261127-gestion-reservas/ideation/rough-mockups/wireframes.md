# Wireframes — Servicio de gestión de reservas

**Upstream**: `intent-statement`, `scope-document`, `intent-backlog`.

## 1. Acceso y registro

```
+--------------------------------------------------+
| Logo / Inicio                                     |
| Iniciar sesión | Crear cuenta                     |
+--------------------------------------------------+
| [ Correo electrónico                            ] |
| [ Contraseña                                     ] |
| ¿Olvidaste tu contraseña?                         |
| [ Iniciar sesión ]                                |
+--------------------------------------------------+
```

Estados: registro, inicio fallido, recuperación y sesión expirada. En móvil los campos ocupan una sola columna; en desktop se centra el formulario.

Accesibilidad: h1 «Acceso»; header/main; entrada por el campo de correo; navegación básica por teclado.

## 2. Selección de evento y reserva

```
+--------------------------------------------------+
| Buscar eventos          Cuenta | Mis reservas     |
+--------------------------------------------------+
| [ Filtrar por fecha ] [ Filtrar por edad ]       |
| [ Evento A ] [ Evento B ] [ Evento C ]            |
+--------------------------------------------------+
| Evento seleccionado                                |
| Fecha | Lugar | Edad mínima | Entradas disponibles|
| Cantidad: [-][ 1 ][+]                             |
| [ Reservar ]                                      |
+--------------------------------------------------+
```

Estados: sin disponibilidad, límite alcanzado, restricción de edad y reserva duplicada evitada.

Accesibilidad: h1 «Eventos»; header/main/nav; entrada por el campo de búsqueda; controles +/- con nombres claros y navegación por teclado.

## 3. Confirmación y pago simulado/manual

```
+--------------------------------------------------+
| Resumen de reserva                                |
| Evento | Fecha | Cantidad | Precio                |
| Método: pago dentro de la plataforma (demo)       |
| [ Confirmar reserva ] [ Volver ]                  |
+--------------------------------------------------+
| Estado: Pendiente / Confirmada                    |
+--------------------------------------------------+
```

No se muestra tarjeta ni pasarela externa. El estado explica que esta primera versión confirma el pago manual/simulado sin cobrar dinero real.

Accesibilidad: h1 «Confirmar reserva»; header/main; entrada por el resumen; el botón de confirmación no se habilita si faltan datos.

## 4. Entrada QR

```
+--------------------------------------------------+
| Mi reserva confirmada                             |
| Evento | Fecha | Cantidad                         |
|         [ Código QR único ]                       |
| Estado: válida para el evento                     |
| [ Descargar / volver ]                            |
+--------------------------------------------------+
```

Estados: confirmada, usada, no válida o reserva anulada.

Accesibilidad: h1 «Mi entrada»; header/main; el QR incluye texto alternativo con identificador legible y fecha.

## 5. Panel de administración

```
+--------------------------------------------------+
| Logo | Reservas | Eventos | Usuarios | Logs       |
+----------------+---------------------------------+
| Menú lateral   | Reservas                         |
|                | [ Buscar ][ filtros ]            |
|                | Tabla: usuario|evento|estado|... |
|                | Confirmar | Cancelar | Ver detalle|
+----------------+---------------------------------+
```

Incluye configuración, moderación de eventos y gestión de usuarios/roles.

Estados: sin datos, carga, filas parciales, permisos insuficientes y error de operación.

Accesibilidad: h1 «Administración»; header/nav/main; entrada por el enlace «Saltar al contenido» y navegación por teclado en menú/tablas.

## 6. Escaneo de entrada

```
+--------------------------------------------------+
| Validar entrada                                   |
| [ Activar cámara / pegar código ]                 |
| Resultado:                                      |
| válida | usada | no encontrada | fuera de fecha   |
| [ Confirmar entrada ] [ Intentar de nuevo ]       |
+--------------------------------------------------+
```

Accesibilidad: h1 «Validar entrada»; header/main; resultado expresado con texto además de color; entrada por el campo/cámara.

## Sistema visual propuesto para explorar

- Opción A: interfaz corporativa clara con navegación lateral y tabla compacta.
- Opción B: interfaz más abierta, con tarjetas y pasos grandes orientados al cliente.
- Opción C: navegación neutra de bajo contraste visual, optimizada primero por legibilidad y consistencia.

Estas opciones no fijan todavía una identidad final.

## Assumptions & Open Questions

- La revisión visual posterior decidirá qué dirección visual se adopta. `[assumption]`
- El soporte QR y cámara se mostrará como interfaz conceptual hasta validar permisos y hardware. `[assumption]`
