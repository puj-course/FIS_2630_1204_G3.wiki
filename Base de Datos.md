$ # Base de Datos de WiseTrip

Se encuentra la estructura de la base de datos de WiseTrip. El modelo está diseñado en PostgreSQL y centraliza toda la información necesaria para planificar viajes: usuarios, viajes, preferencias, itinerarios, gastos, reservas y notificaciones.

## ¿Qué información se almacena?

La base de datos está compuesta por 9 tablas:

- `usuario`: guarda la información de las cuentas y el rol de cada persona (cliente o administrador).
- `ciudad`: contiene los destinos disponibles, ubicación geográfica y costo promedio.
- `viajes`: centraliza cada viaje planificado por un usuario (fechas, presupuesto, destino).
- `preferencias`: registra los intereses asociados a cada viaje (aventura, cultura, gastronomía, etc.).
- `itinerario`: organiza las actividades planificadas dentro de un viaje.
- `gastos`: registra los gastos reales realizados durante el viaje.
- `reservas`: almacena las reservas relacionadas con un viaje (vuelos, hoteles, actividades).
- `canales_notificacion`: gestiona los medios de comunicación del usuario (correo, Telegram).
- `alertas`: registra las notificaciones generadas (clima, presupuesto, recomendaciones).

## Diagrama Entidad-Relación

![Diagrama ER de WiseTrip](https://raw.githubusercontent.com/wiki/puj-course/FIS_2630_1204_G3/Diagrama-ER-WiseTrip.svg)

## Supuestos adoptados por el equipo

- Cada correo pertenece a un único usuario; no pueden existir dos cuentas con el mismo correo.
- Un usuario solo puede tener un rol (`cliente` o `administrador`), que define sus privilegios.
- Cada viaje pertenece a un único usuario y no puede compartirse entre cuentas.
- Un usuario puede planificar múltiples viajes.
- Las preferencias están asociadas a un viaje específico, no a la cuenta completa, ya que los intereses pueden cambiar entre viajes.
- Un viaje puede tener varias preferencias, pero no se puede repetir la misma categoría dentro del mismo viaje.
- La contraseña se almacena inicialmente como texto plano; a largo plazo se implementará como hash.
- El presupuesto restante de un viaje se calcula a partir del presupuesto total menos la suma de los gastos registrados; no se almacena como campo aparte.
- Las alertas se asocian tanto al viaje que las origina como al canal por el que se envían.

## Reglas de negocio principales

- El correo del usuario es único (`UNIQUE`).
- `nombre`, `correo` y `contraseña` no pueden ser nulos.
- Un usuario inactivo no podrá iniciar sesión.
- `fecha_fin >= fecha_inicio` en un viaje.
- El presupuesto de un viaje debe ser mayor a 0.
- No se puede crear un viaje sin el `id_usuario` (FK not null).
- Si se elimina un usuario, sus viajes y canales de comunicación se eliminan en cascada.
- Si se elimina un viaje, se eliminan en cascada sus preferencias, itinerarios, gastos, reservas y alertas.
- No se puede repetir la misma preferencia dentro del mismo viaje.
- El monto de un gasto debe ser mayor a 0.
- El tipo de canal de notificación solo puede ser `correo` o `telegram`.
- El estado de una reserva solo puede ser `pendiente`, `confirmada` o `cancelada`.
- El tipo de alerta solo puede ser `clima`, `presupuesto` o `recomendacion`.

## Validaciones (CHECK constraints)

| Tabla                  | Constraint                  | Qué valida                                                  |
|------------------------|------------------------------|--------------------------------------------------------------|
| usuario                | `chk_usuario_rol`            | El rol solo puede ser `cliente` o `administrador`             |
| viajes                 | `chk_viajes_fechas`          | `fecha_fin` sea igual o posterior a `fecha_inicio`            |
| viajes                 | `chk_viajes_presupuesto`     | El presupuesto sea mayor a 0                                  |
| itinerario             | `chk_itinerario_costo`       | El costo estimado no sea negativo                             |
| gastos                 | `chk_gastos_monto`           | El monto del gasto sea mayor a 0                              |
| reservas               | `chk_reservas_estado`        | El estado sea `pendiente`, `confirmada` o `cancelada`         |
| canales_notificacion   | `chk_canal_tipo`             | El tipo de canal sea `correo` o `telegram`                    |
| alertas                | `chk_alerta_tipo`            | El tipo de alerta sea `clima`, `presupuesto` o `recomendacion`|
| alertas                | `chk_alerta_estado`          | El estado sea `pendiente` o `enviada`                         |

> Nota: algunas reglas de negocio (como la validez del formato del correo o la longitud mínima de la contraseña) no se representan como `CHECK` en la base de datos y deberán validarse desde el backend.

## Relaciones clave

- `usuario` → `viajes`: un usuario planifica múltiples viajes (`ON DELETE CASCADE`).
- `viajes` → `preferencias`, `itinerario`, `gastos`, `reservas`, `alertas`: un viaje puede tener múltiples registros asociados (`ON DELETE CASCADE`).
- `usuario` → `canales_notificacion`: un usuario puede tener varios canales activos (`ON DELETE CASCADE`).
- `canales_notificacion` → `alertas`: cada alerta se envía
