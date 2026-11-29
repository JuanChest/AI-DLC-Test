# User Flow — Servicio de gestión de reservas

**Upstream**: `intent-statement`, `scope-document`, `intent-backlog`.

## Cliente: reserva y entrada

```text
INICIO
  -> Registro o inicio de sesión
  -> Buscar evento
  -> Ver disponibilidad y reglas
  -> Seleccionar cantidad
  -> Revisar reserva
  -> Confirmar pago manual/simulado
  -> Reserva confirmada
  -> Emitir entrada QR única
  -> Guardar o mostrar entrada
  -> Llegada al evento
  -> Escaneo de entrada
  -> Resultado válido / usada / no válida
```

### Feliz recorrido

1. El cliente inicia sesión o crea cuenta.
2. Consulta eventos disponibles y sus restricciones.
3. Selecciona cantidad dentro del límite permitido.
4. Revisa el resumen y confirma el pago simulado/manual.
5. Recibe confirmación y entrada QR única.
6. Presenta o entrega el QR al escanear el día del evento.

### Rutas de error

- Aforo agotado: mostrar alternativa «Sin plazas» y volver a eventos.
- Edad no válida: explicar la restricción y bloquear la reserva.
- Límite por persona excedido: indicar el máximo y detener el flujo.
- Pago manual no confirmable: conservar el resumen y permitir reintento.
- QR usado o inválido: mostrar texto específico y opción de ayuda.

## Operador interno: administración

```text
INICIO SESIÓN ADMIN
  -> Panel de reservas
  -> Buscar o filtrar
  -> Abrir detalle
  -> Confirmar / cancelar / revisar
  -> Guardar cambio
  -> Mostrar resultado
  -> Crear/editar/moderar evento
  -> Consultar logs
```

## Escaneador: validar entrada

```text
INICIO SESIÓN ESCANEAR
  -> Abrir escáner
  -> Leer QR o introducir código
  -> Consultar reserva
  -> Mostrar estado
  -> Válida -> registrar entrada
  -> Usada/no válida -> impedir segunda validación
```

## Navegación y jerarquía

- Cabecera: logo, navegación principal y cuenta.
- Cliente: Eventos, Mis reservas, Cuenta.
- Administrador: Reservas, Eventos, Usuarios, Configuración, Logs.
- Escaneador: Validar entrada.

## Estados comunes

- Vacío: explicación y acción clara.
- Carga: indicador contextual.
- Éxito: confirmación textual y siguiente acción.
- Error: causa, consecuencia y recuperación.
- Parcial: preservar datos ya completados.

## Responsividad

- Escritorio y móvil tienen el mismo nivel de prioridad.
- Móvil: una columna, acciones principales visibles y navegación por secciones.
- Escritorio: navegación lateral para administración y tablas con filtros.

## Assumptions & Open Questions

- Flujo exacto de moderación de eventos pendiente de profundizar en mockups refinados. `[assumption]`
None.
