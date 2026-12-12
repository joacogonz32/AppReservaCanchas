<!--
Sync Impact Report
- Versión: 1.0.0 → 1.1.0 (MINOR): nueva sección §16.4 "Ramas e integración" y cambio de dos
  decisiones (D-55 → D-81, D-56 → D-82; ver docs/decisiones.md).
- Principios modificados:
  - VII. Integración y entrega continua: el CI también corre en cada push a `dev` y en los PR
    a `dev` o a `main`.
  - VIII. Idioma: commits y PR en español latinoamericano (tipo de Conventional Commits en
    inglés), antes en inglés.
- Secciones modificadas: §11 (comentario de workflows), §13 (fila Repositorio), §16.2 (el PR va
  a `dev`; se reubican las viñetas del ciclo que habían quedado bajo §16.3).
- Secciones agregadas: §16.4 Ramas e integración.
- Plantillas: ✅ plan-template.md (fila del principio VIII) · ✅ tasks-template.md (formato de
  commits) · ✅ spec-template.md y checklist-template.md (sin cambios necesarios).
- Documentos: ✅ docs/guia-paso-a-paso.md · ✅ docs/contexto-chat.md · ✅ docs/prompts-spec-kit.md
  · ✅ docs/decisiones.md.

Historial anterior:
- Versión: (plantilla) → 1.0.0 (ratificación inicial)
- Principios definidos: I a X (todos nuevos)
- Secciones: Visión, Glosario, Roles y permisos, Casos de uso, Modelo de dominio, Reglas de
  negocio, Alcance, Principios, Arquitectura, Configuración, Estructura del repositorio, API
  orientativa, Pantallas, Stack tecnológico, Pendientes, Supuestos, Flujo de desarrollo,
  Gobernanza.
- Decisiones: tomadas en la sesión de diseño del 2026-12-11 (D-01 a D-80); detalle y
  justificación en docs/decisiones.md. Se reconfirman en el checkpoint de cada funcionalidad
  (§16.3).
- Plantillas sincronizadas con esta constitución (2026-12-11, sin cambiar su contenido ni su
  versión):
  ✅ .specify/templates/plan-template.md (Technical Context con el stack de §13, Constitution
     Check con proceso, alcance y principios I a X, tabla "RN → test", estructura de §11)
  ✅ .specify/templates/spec-template.md (contenido en español, sin tecnologías, sección
     "Constitution References" con CU, RN, D y S)
  ✅ .specify/templates/tasks-template.md (tests obligatorios, rutas del proyecto, tareas de
     cierre según la definición de terminado)
  ✅ .specify/templates/checklist-template.md (genérica, sin cambios necesarios)
  ⚠ .claude/skills/speckit-*/SKILL.md: administradas por Spec Kit; no se modifican.
- Pendientes: PEND-01 (nombre del producto), PEND-02 (entorno de despliegue definitivo),
  PEND-03 (versiones exactas, se fijan en cada plan).
-->

# Constitución de AppReservaCanchas

## 1. Visión del producto

**AppReservaCanchas** (nombre provisorio, ver PEND-01) es una aplicación web para alquilar
canchas de **fútbol 5** y **pádel**. Cada club despliega **su propia instancia** (una instancia
por club, *single-tenant*) y la configura con su nombre, horarios, canchas y precios.

- Los **jugadores** se registran, consultan la disponibilidad, reservan y **pagan online con
  Mercado Pago**, y pueden cancelar con reembolso dentro del plazo permitido.
- La **gestión del club** tiene dos roles: el **administrador** configura todo y ve las
  estadísticas; el **empleado** (recepción) atiende la grilla del día, carga reservas
  telefónicas y registra pagos en el club.

**Objetivos del proyecto:** que sea un **producto real**, usable por un club, y un **proyecto de
portafolio** con código, contenedores, tests y documentación prolijos.

### 1.1 Criterios de éxito

| # | Criterio | Cómo se mide |
|---|---|---|
| OBJ-01 | Cualquiera levanta el sistema con solo Docker | Desde un clon limpio, con `.env` copiado de `.env.example`, `docker compose up` deja la aplicación funcionando |
| OBJ-02 | Un jugador reserva y paga rápido desde el celular | Registro, verificación de email, reserva y pago completados en menos de 3 minutos |
| OBJ-03 | No hay turnos vendidos dos veces | Tests de concurrencia y restricciones en la base lo garantizan |
| OBJ-04 | Los pagos son confiables | Ningún pago aprobado queda sin reserva confirmada o reembolso; los webhooks son idempotentes |
| OBJ-05 | Calidad verificable | CI en verde: linters, tests con cobertura ≥ 80 % en servicios del backend, E2E de flujos clave |
| OBJ-06 | Despliegue reproducible | Las imágenes publicadas en GHCR se despliegan sin reconstruir ni cambiar código |

## 2. Glosario

Los conceptos se nombran en español en la documentación y en inglés en el código.

| Concepto | Nombre en código | Significado |
|---|---|---|
| Club | `Club` / `ClubSettings` | El negocio dueño de la instancia. Hay uno solo por instancia. |
| Cancha | `Court` | Espacio reservable de un deporte. |
| Deporte | `Sport` (`FOOTBALL_5`, `PADEL`) | Determina la duración del turno. |
| Horario semanal | `OpeningHours` | Apertura y cierre por día de la semana. |
| Bloqueo | `CourtBlock` | Rango de fecha y hora en que una o todas las canchas no se pueden reservar. |
| Turno | `Slot` | Bloque reservable de una cancha (60 o 90 minutos). No se guarda: se calcula. |
| Reserva | `Booking` | Asignación de un turno a un jugador o a un cliente telefónico. |
| Pago | `Payment` | Cobro online (Mercado Pago) o registro de pago en el club. |
| Reembolso | `Refund` | Devolución total de un pago online. |
| Reserva activa | — | Reserva `CONFIRMED` futura o `PENDING_PAYMENT` vigente. |
| Gestión | `STAFF` | Administrador y empleado juntos. |

## 3. Roles y permisos

### 3.1 Roles

| Rol | Código | Cómo se crea |
|---|---|---|
| Anónimo | — | Visitante sin sesión. |
| Jugador | `PLAYER` | Registro público. |
| Empleado | `EMPLOYEE` | Lo crea el administrador. |
| Administrador | `ADMIN` | El primero se crea al iniciar, desde variables de entorno (RN-22). |

### 3.2 Matriz de permisos

| Acción | Anónimo | Jugador | Empleado | Admin |
|---|---|---|---|---|
| Ver club, canchas y disponibilidad | Sí | Sí | Sí | Sí |
| Registrarse, verificar email, recuperar contraseña | Sí | — | — | — |
| Reservar y pagar online | No | Sí (con email verificado) | No | No |
| Ver y cancelar sus reservas | No | Sí | — | — |
| Editar su perfil (nombre, teléfono, contraseña) | No | Sí | Sí | Sí |
| Eliminar su cuenta (RN-36) | No | Sí | No | No |
| Ver la grilla del día con datos de los clientes | No | No | Sí | Sí |
| Crear reservas telefónicas | No | No | Sí | Sí |
| Reprogramar una reserva (RN-35) | No | No | Sí | Sí |
| Marcar una reserva como pagada en el club | No | No | Sí | Sí |
| Cancelar cualquier reserva | No | No | Sí | Sí |
| Gestionar canchas y precios | No | No | No | Sí |
| Gestionar horario semanal y bloqueos | No | No | No | Sí |
| Editar la configuración y los textos legales del club | No | No | No | Sí |
| Gestionar empleados | No | No | No | Sí |
| Ver estadísticas | No | No | No | Sí |

## 4. Casos de uso de la versión 1

| # | Actor | Caso de uso |
|---|---|---|
| CU-01 | Anónimo | Registrarse con nombre, email, teléfono y contraseña, aceptando términos y privacidad |
| CU-02 | Jugador | Verificar el email con el link recibido (y pedir que se reenvíe) |
| CU-03 | Todos | Iniciar sesión, mantener la sesión y cerrarla |
| CU-04 | Anónimo | Recuperar la contraseña por email |
| CU-05 | Usuario | Editar su perfil y cambiar su contraseña |
| CU-06 | Todos | Ver la información del club, las canchas activas y la disponibilidad por fecha |
| CU-07 | Jugador | Reservar un turno y pagarlo con Mercado Pago |
| CU-08 | Jugador | Ver sus reservas (próximas e historial) y su estado de pago |
| CU-09 | Jugador | Cancelar una reserva (con reembolso si corresponde) |
| CU-10 | Gestión | Ver la grilla del día de todas las canchas |
| CU-11 | Gestión | Crear una reserva telefónica con nombre y teléfono del cliente |
| CU-12 | Gestión | Marcar una reserva como pagada en el club |
| CU-13 | Gestión | Cancelar cualquier reserva indicando el motivo |
| CU-14 | Admin | Crear, editar, activar, desactivar y eliminar canchas con sus precios |
| CU-15 | Admin | Definir el horario semanal del club |
| CU-16 | Admin | Crear y eliminar bloqueos de canchas |
| CU-17 | Admin | Editar la configuración del club y los textos legales |
| CU-18 | Admin | Crear, desactivar y reactivar empleados |
| CU-19 | Admin | Ver estadísticas de ocupación e ingresos |
| CU-20 | Sistema | Liberar reservas no pagadas a tiempo, procesar webhooks de pago y enviar emails |
| CU-21 | Gestión | Reprogramar una reserva a otro turno libre del mismo deporte |
| CU-22 | Jugador | Eliminar su cuenta |

## 5. Modelo de dominio

Tipos conceptuales; el modelo físico se define en `data-model.md` de cada plan.

**User**: id, name (2–80), email (único sin distinguir mayúsculas, se guarda en minúsculas),
phone (obligatorio para `PLAYER`), passwordHash, role (`PLAYER` | `EMPLOYEE` | `ADMIN`),
emailVerifiedAt (opcional), active, failedLoginAttempts, lockedUntil (opcional),
termsAcceptedAt, termsVersion, createdAt.

**Court**: id, name (único), sport (`FOOTBALL_5` | `PADEL`, no se modifica), dayPrice,
nightPrice, active.

**OpeningHours**: dayOfWeek (lunes a domingo), closed, opensAt, closesAt (como máximo 24:00).

**CourtBlock**: id, court (opcional: vacío significa todas las canchas), startsAt, endsAt,
reason, createdBy.

**Booking**: id, court, startsAt, endsAt (UTC), price, status (`PENDING_PAYMENT` | `CONFIRMED` |
`CANCELLED` | `EXPIRED`), source (`ONLINE` | `PHONE`), player (si es `ONLINE`), customerName y
customerPhone (si es `PHONE`), paymentExpiresAt (si es `PENDING_PAYMENT`), cancellationDeadline
(se calcula al crearla, RN-33), createdBy, createdAt, cancelledBy, cancelledAt,
cancellationReason.

**BookingEvent**: historial de cada reserva (creación, pago, reprogramación, cancelación,
vencimiento), con quién, cuándo y los datos anteriores.

**Payment**: id, booking, method (`MERCADO_PAGO` | `AT_CLUB`), status (`PENDING` | `APPROVED` |
`REJECTED` | `REFUNDED` | `REFUND_FAILED`), amount, currency (`ARS`), providerPreferenceId,
providerPaymentId (único), approvedAt, refundedAt, recordedBy (si es `AT_CLUB`).

**ClubSettings** (registro único): clubName, contactPhone, contactEmail, address,
maxAdvanceDays (14), maxActiveBookings (3), cancellationHours (24), minBookingLeadMinutes (30),
nightPriceStartsAt (18:00),
termsText, termsVersion, privacyText.

**Tokens**: refresh tokens, tokens de verificación de email y de recuperación de contraseña,
guardados como hash, con vencimiento y de un solo uso.

**EmailOutbox**: cola de emails pendientes con reintentos.

### 5.1 Ciclo de vida de la reserva

```
 Reserva online:
   crear ──► PENDING_PAYMENT ──pago aprobado (webhook)──► CONFIRMED ──cancelar──► CANCELLED
                 │   │                                        │
                 │   └─ vence el plazo de pago ──► EXPIRED     └─ pasa el turno: queda CONFIRMED
                 └─ el jugador la cancela ──► CANCELLED

 Reserva telefónica:
   crear ──► CONFIRMED (pago pendiente en el club) ──marcar pagada──► CONFIRMED + Payment AT_CLUB
```

`CANCELLED` y `EXPIRED` son estados finales.

## 6. Reglas de negocio

### Turnos y disponibilidad

- **RN-01 Duración:** fútbol 5 dura **60 minutos** y pádel **90 minutos**. Los turnos de cada
  día se generan en bloques consecutivos desde la apertura de ese día de la semana; el último
  termina a más tardar en el cierre. El sobrante no se ofrece. Ejemplo (sábado 09:00–23:00):
  pádel tiene 9 turnos, el último de 21:00 a 22:30.
- **RN-02 Horario semanal:** cada día de la semana está cerrado o tiene apertura y cierre, con
  apertura anterior al cierre y cierre como máximo a las **24:00** (no se cruza la medianoche).
  Un día abierto admite al menos un turno de 60 minutos.
- **RN-03 Sin superposición por cancha:** una cancha no puede tener dos reservas activas cuyos
  intervalos `[inicio, fin)` se superpongan. Se garantiza **en la base de datos** con una
  restricción de exclusión por rango sobre las reservas `PENDING_PAYMENT` y `CONFIRMED`. Si dos
  pedidos compiten, uno gana y el otro recibe "turno no disponible".
- **RN-04 Cambio de horario:** cambiar el horario no modifica las reservas existentes. La
  disponibilidad marca como ocupado cualquier turno que se superponga con una reserva o un
  bloqueo, aunque no coincida con la grilla nueva.
- **RN-05 Sin pasado:** no se reservan turnos cuyo inicio ya pasó, ni el turno en curso. Un
  jugador reserva online hasta **30 minutos antes** del inicio (`minBookingLeadMinutes`, rango
  0–240); más cerca del inicio, se reserva por teléfono con el club.
- **RN-06 Anticipación máxima:** un jugador reserva turnos cuya fecha (en la zona del club) sea
  como máximo hoy + `maxAdvanceDays`, **inclusive** (por defecto 14; rango 1–60).
- **RN-07 Bloqueos:** un bloqueo afecta a una cancha o a todas, en un rango de fecha y hora, con
  motivo obligatorio. Si el rango se superpone con reservas activas, la app las muestra antes de
  confirmar y, al confirmar, crea el bloqueo y **cancela esas reservas en la misma operación**,
  con reembolso automático (RN-19) y un email con el motivo del bloqueo. Los turnos bloqueados
  se muestran como no disponibles.
- **RN-08 Canchas:** el deporte no se modifica después de crear la cancha. Una cancha inactiva
  no se ofrece ni admite reservas nuevas; sus reservas futuras se mantienen salvo que la gestión
  las cancele. Una cancha con reservas (de cualquier estado) no se elimina: se desactiva. Una
  cancha sin reservas sí se puede eliminar.

### Reservas del jugador

- **RN-09 Email verificado:** un jugador necesita el email verificado para reservar.
- **RN-10 Máximo de reservas activas:** un jugador tiene como mucho `maxActiveBookings`
  reservas activas (por defecto 3; rango 1–10).
- **RN-11 Sin superposición por jugador:** un jugador no puede tener dos reservas activas que
  se superpongan en el tiempo, aunque sean en canchas distintas.
- **RN-12 Precio:** el precio es el diurno o el nocturno de la cancha según si el turno empieza
  antes o después de `nightPriceStartsAt` (por defecto 18:00). La reserva guarda el precio del
  momento en que se creó; cambiar precios no afecta reservas existentes.

### Pagos

- **RN-13 Pago online obligatorio:** toda reserva de un jugador nace `PENDING_PAYMENT`, bloquea
  el turno y tiene **10 minutos** para pagarse (`PAYMENT_HOLD_MINUTES`). El pago se hace con
  **Mercado Pago Checkout Pro** (redirección), por el **total**, en **ARS**.
- **RN-14 Confirmación solo por webhook:** la reserva pasa a `CONFIRMED` únicamente cuando el
  backend recibe la notificación de Mercado Pago, valida su firma y consulta el estado del pago
  en la API de Mercado Pago. La vuelta del navegador desde Mercado Pago solo muestra el estado;
  nunca confirma. El procesamiento es **idempotente** por `providerPaymentId`.
- **RN-15 Vencimiento:** una tarea programada pasa a `EXPIRED` las reservas `PENDING_PAYMENT`
  vencidas y libera el turno. Al crear una reserva, las pendientes vencidas de esa cancha se
  expiran en la misma transacción.
- **RN-16 Pago tardío:** si llega un pago aprobado de una reserva ya `EXPIRED`, se confirma si
  el turno sigue libre; si no, se **reembolsa automáticamente** y se avisa por email.
- **RN-17 Pago en el club:** las reservas telefónicas nacen `CONFIRMED` sin pago. La gestión
  las marca como pagadas en el club (`AT_CLUB`), registrando quién y cuándo.

### Cancelaciones y reembolsos

- **RN-18 Cancelación del jugador:** el jugador puede cancelar una reserva `PENDING_PAYMENT` en
  cualquier momento, y una `CONFIRMED` si faltan al menos `cancellationHours` horas para el
  inicio (por defecto 24; rango 0–168). Si estaba pagada online, se hace el **reembolso total
  automático**. Pasado el plazo no puede cancelar.
- **RN-19 Cancelación del club:** la gestión puede cancelar cualquier reserva que no haya
  empezado, con motivo obligatorio. Si estaba pagada online, el **reembolso total es automático
  siempre**, sin importar el plazo. El jugador recibe un email con el motivo.
- **RN-20 Reembolso fallido:** si Mercado Pago rechaza un reembolso, la reserva queda cancelada
  igual, el pago queda `REFUND_FAILED` y el administrador lo ve para resolverlo a mano.
- **RN-21 Reservas pasadas:** una reserva que ya empezó no se puede cancelar ni reprogramar.
- **RN-32 Aviso de no cancelable:** si al reservar el turno ya está dentro del plazo de
  cancelación, la pantalla de confirmación avisa claramente, antes de pagar, que la reserva no
  se podrá cancelar.
- **RN-33 Plazo fijado al reservar:** el límite para cancelar se calcula al crear la reserva
  (`cancellationDeadline`) con el `cancellationHours` vigente. Cambios posteriores del parámetro
  no afectan a reservas existentes.
- **RN-34 Pago de una reserva cancelada:** si llega un pago aprobado de una reserva que el
  jugador canceló mientras estaba pendiente, se **reembolsa automáticamente** y se avisa por
  email.
- **RN-35 Reprogramación:** la gestión puede mover una reserva `CONFIRMED` que no empezó a otro
  turno libre del **mismo deporte** (misma u otra cancha), respetando RN-03, RN-05 (sin el
  límite de 30 minutos), RN-07 y RN-08, y RN-11 si es de un jugador. Se **conserva el pago y el
  precio original** aunque el nuevo turno tenga otro precio, y el `cancellationDeadline` se
  recalcula desde el nuevo inicio con el plazo que tenía la reserva. El jugador recibe un email.
- **RN-36 Baja de cuenta:** un jugador sin reservas activas puede eliminar su cuenta. Sus datos
  personales se anonimizan (nombre, email y teléfono), se revocan sus sesiones y sus reservas
  pasadas se conservan sin datos personales para estadísticas e ingresos.
- **RN-37 Precio final y comprobante:** el precio publicado es el que paga el jugador; la
  comisión de Mercado Pago la absorbe el club. El comprobante es el email de confirmación más el
  de Mercado Pago; la app no emite facturas.

### Cuentas y seguridad

- **RN-22 Administrador inicial:** al iniciar, si no existe ningún `ADMIN`, el backend lo crea
  con `ADMIN_NAME`, `ADMIN_EMAIL` y `ADMIN_PASSWORD`. Si ya existe, no lo modifica. Si no existe
  y faltan las variables, el backend no arranca y lo explica en el log.
- **RN-23 Contraseñas:** de 8 a 72 caracteres. Se guardan con BCrypt.
- **RN-24 Bloqueo por intentos:** tras **5 intentos fallidos** seguidos, la cuenta queda
  bloqueada **15 minutos**. El mensaje de error de login es siempre genérico.
- **RN-25 Links por email:** el link de verificación vale 24 horas y el de recuperación de
  contraseña 1 hora; ambos son de un solo uso.
- **RN-26 Términos y privacidad:** el registro exige aceptar los términos y la política de
  privacidad del club; se guarda la fecha y la versión aceptada.
- **RN-27 Empleados y administrador:** hay **un único administrador**. El administrador crea
  empleados con nombre y email; el sistema les manda un link para establecer su contraseña. Un
  empleado desactivado no puede iniciar sesión. El administrador no se puede desactivar; si
  pierde el acceso, lo recupera con la recuperación de contraseña por email.

### Notificaciones y estadísticas

- **RN-28 Emails:** se envían emails de verificación, recuperación de contraseña, reserva
  confirmada, reserva cancelada (con el motivo si canceló el club o hubo un bloqueo), reserva
  reprogramada, reembolso realizado y empleado creado. Se envían en segundo plano desde una cola con reintentos; si un email falla,
  la operación que lo originó no falla.
- **RN-29 Ocupación:** porcentaje de horas reservadas (`CONFIRMED`) sobre horas ofrecidas (sin
  contar bloqueos), filtrable por período y agrupable por cancha, día de la semana y franja
  horaria.
- **RN-30 Ingresos:** suma de pagos aprobados menos reembolsos, filtrable por período y
  agrupable por cancha y medio de pago (online o en el club).

### Regional

- **RN-31 Zona horaria y moneda:** las fechas se guardan en UTC y se muestran en la zona del
  club, fijada por `CLUB_TIMEZONE` (por defecto `America/Argentina/Buenos_Aires`). La API usa
  ISO-8601 con desplazamiento. Los importes son en ARS con 2 decimales.

## 7. Alcance

### 7.1 Incluido en la versión 1

Todo lo de §4 y §6.

### 7.2 Fuera de alcance (versión 1)

Varios clubes por instancia · varios administradores · gestión o suspensión de jugadores ·
registro de ausencias (no-show) · factura electrónica · recargo por pago online · login con
Google u otros proveedores · cambio de email · deportes
configurables o distintos de fútbol 5 y pádel · horarios por cancha · cierre después de
medianoche · señas o pagos parciales · links de pago para reservas telefónicas · fotos de canchas
· turnos fijos semanales · lista de espera · estadísticas de cancelaciones y exportación a CSV ·
aplicación móvil nativa o PWA · escaneo de vulnerabilidades, SBOM y firma de imágenes ·
Prometheus, Grafana o Sentry · re-aceptación de términos al cambiar su versión.

Cualquier cosa fuera de §7.1 requiere una enmienda de esta constitución.

## 8. Principios fundamentales

Cada principio incluye su **Verificación**, que usa el Constitution Check de cada plan.

### I. Contenerización primero (NO NEGOCIABLE)

- Cada componente corre en su propio contenedor: **frontend** (Nginx con la SPA compilada),
  **backend** (Spring Boot) y **base de datos** (PostgreSQL oficial).
- El sistema completo se levanta con `docker compose up` en una máquina que solo tenga Docker.
- Un clon limpio más un `.env` copiado de `.env.example` alcanza para ejecutarlo.

**Verificación:** desde un clon limpio, los tres servicios llegan a *healthy* y la app responde.

### II. Imágenes livianas, reproducibles y seguras

- Dockerfiles **multi-stage**. Backend: build con Maven y JDK Temurin, ejecución con **Temurin
  JRE Alpine** usando las capas de Spring Boot. Frontend: build con Node, ejecución con
  **nginx-unprivileged Alpine**.
- Imágenes base con **versión exacta**; nunca `latest` (PEND-03).
- Las dependencias se resuelven en capas separadas del código, para aprovechar la caché.
- Contenedores con **usuario no root**, `.dockerignore` por componente, sin secretos ni fuentes
  innecesarias.
- `HEALTHCHECK` en cada servicio y etiquetas OCI (`version`, `source`, `revision`, `created`).
- Objetivos de tamaño: frontend **< 50 MB**, backend **< 250 MB**. Se documentan en el README.

**Verificación:** revisión de Dockerfiles; `docker image inspect` muestra usuario no root y
etiquetas; `docker images` confirma los tamaños.

### III. Configuración por entorno y portabilidad

- Toda la configuración va por **variables de entorno** (§10), documentadas en `.env.example`.
- Las **mismas imágenes y el mismo `compose.yaml`** sirven para el entorno local, el despliegue
  provisorio y el definitivo (Dokploy), sin cambiar código.
- El frontend llama a la API por la ruta relativa `/api`; Nginx hace de proxy al backend.
- Solo el frontend publica un puerto; backend y base quedan en la red interna.
- Los datos persisten en un **volumen nombrado**; el esquema se versiona con **Flyway** y se
  migra al iniciar el backend.
- Los servicios esperan a sus dependencias por healthcheck. Los logs van a stdout en JSON.

**Verificación:** sin secretos ni URLs fijas en código o imágenes; un solo puerto publicado;
recrear contenedores conserva los datos.

### IV. Seguridad

- Autenticación con **Spring Security**: token de acceso JWT de **15 minutos** (en memoria del
  frontend, encabezado `Authorization`) y token de renovación de **7 días** en cookie
  `HttpOnly`, `Secure`, `SameSite=Strict`, limitada a `/api/auth`, con rotación, guardado como
  hash y revocable al cerrar sesión.
- Contraseñas con BCrypt; nunca en respuestas ni en logs. Bloqueo por intentos (RN-24).
- Autorización por rol **en el backend** en cada endpoint; un jugador solo accede a sus datos.
- Validación de toda entrada en el backend (Bean Validation). CORS restringido.
- Webhooks de Mercado Pago con **firma validada** y estado consultado a la API (RN-14).
- Secretos solo por variables de entorno o secretos del CI.

**Verificación:** tests de autorización por rol y de acceso a datos ajenos; tests del webhook
con firma inválida; revisión de logs sin datos sensibles.

### V. Integridad de reservas y pagos

- Las reglas viven en la **capa de servicio** del backend; el frontend solo ayuda.
- Las operaciones sobre reservas, pagos y bloqueos son **transaccionales**. Crear reservas y
  bloqueos toma un bloqueo pesimista sobre la cancha (y sobre el jugador para RN-11).
- Restricciones en la base: email único, nombre de cancha único, exclusión por rango de
  reservas activas (RN-03), `providerPaymentId` único.
- Importes con `NUMERIC(12,2)` / `BigDecimal`; nunca punto flotante.
- Todo cambio de estado de reserva o pago queda registrado con quién y cuándo.

**Verificación:** cada restricción figura en una migración; tests de concurrencia (dos reservas
del mismo turno, reserva contra bloqueo) y de webhooks repetidos.

### VI. Calidad y testing

- Backend: JUnit 5, tests de integración con **Testcontainers (PostgreSQL)**, Mercado Pago y
  SMTP simulados. **Cobertura ≥ 80 %** en la capa de servicio; el CI falla por debajo.
- Cada regla RN-01 a RN-37 tiene al menos un test, incluidos sus casos límite.
- El tiempo se obtiene de un `Clock` inyectable.
- Frontend: **Vitest + Testing Library**; **Playwright** E2E de registrar, reservar y pagar
  (sandbox o simulado) y de la grilla de gestión, contra el stack de Docker.
- Formato y lint: **Spotless** (Java), **ESLint + Prettier** (TypeScript), chequeados en CI.

**Verificación:** tabla "RN → test" en cada plan; CI en rojo si falla un test, el lint o la
cobertura.

### VII. Integración y entrega continua

- **GitHub Actions**. En cada push a `dev` y en cada PR (a `dev` o a `main`): lint, tests,
  cobertura y build de imágenes, sin publicar.
- En `main`: además publica las imágenes en **GHCR** con etiquetas `sha-<commit>` y `main`.
- En tags `vX.Y.Z`: publica con etiquetas `X.Y.Z` y `X.Y`. `latest` nunca es la única etiqueta.
- Si falla cualquier chequeo, no se publica nada.

**Verificación:** GHCR muestra las etiquetas; un PR con un test roto queda en rojo.

### VIII. Idioma

- **Código en inglés**: clases, variables, métodos, endpoints, tablas y variables de entorno.
- **Commits y PR en español latinoamericano**, con Conventional Commits: el tipo en inglés y la
  descripción en español (§16.4).
- **Interfaz, mensajes al usuario, documentación, specs y esta constitución en español.**

**Verificación:** revisión de nombres, de textos de la interfaz y de los mensajes de commit.

### IX. Simplicidad

- Backend **monolítico en capas** (controller → service → repository), con interfaces para las
  integraciones externas (pagos, email) que permiten simularlas.
- Tareas en segundo plano con tareas programadas dentro del backend; sin Redis ni brokers.
- Herramientas estándar del ecosistema. Toda complejidad extra se justifica en el plan
  (*Complexity Tracking*). YAGNI.

**Verificación:** el plan no agrega servicios, librerías ni pantallas que no sirvan a §4.

### X. Producto usable

- **Mobile-first** para jugadores; la gestión se optimiza para escritorio.
- Accesibilidad básica: navegación por teclado, contraste suficiente, etiquetas en formularios.
- Mensajes de error claros y en español; estados de carga y vacíos explícitos.
- Las fechas y horas siempre en la zona del club, con formato argentino.

**Verificación:** revisión de pantallas en 375 px y en escritorio; los E2E corren en viewport
móvil y de escritorio.

## 9. Arquitectura

```
                         Navegador
                             │ HTTPS (Dokploy o Cloudflare Tunnel)
                             ▼
 ┌──────────────────────── red interna ──────────────────────────────┐
 │ frontend (nginx-unprivileged)                                     │
 │   ├─ /      → SPA React                                           │
 │   └─ /api/* → backend (Spring Boot) ──► db (PostgreSQL) ◄ volumen │
 └──────────────────────────────┬────────────────────────────────────┘
                                │ salientes
                ┌───────────────┴───────────────┐
                ▼                               ▼
         Mercado Pago API                  Servidor SMTP
         (y webhooks entrantes por /api/payments/webhook)
```

- **`compose.yaml`** (producción y pruebas como producción): `frontend`, `backend`, `db`.
  Perfil opcional `tunnel` con `cloudflared` para el despliegue provisorio.
- **`compose.dev.yaml`** (desarrollo): `db`, `mailpit` (SMTP de prueba con interfaz web) y
  `cloudflared` (para recibir webhooks). Backend y frontend corren en el IDE con recarga.
- Orden de arranque: `db` *healthy* → `backend` (migra, crea admin inicial y configuración) →
  `frontend`.

## 10. Configuración

Nombres orientativos; el plan de 001 los fija.

| Variable | Uso | Ejemplo |
|---|---|---|
| `WEB_PORT` | Puerto publicado por el frontend | `8080` |
| `PUBLIC_BASE_URL` | URL pública (links de emails, retorno y webhook de Mercado Pago) | `https://reservas.miclub.com` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Base de datos | `reservas` / `reservas` / `cambiar` |
| `JWT_SECRET` | Firma de tokens | valor largo y aleatorio |
| `JWT_ACCESS_TTL_MINUTES` | Vigencia del token de acceso | `15` |
| `JWT_REFRESH_TTL_DAYS` | Vigencia del token de renovación | `7` |
| `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Administrador inicial (RN-22) | — |
| `CLUB_NAME` | Nombre inicial del club | `Mi Club` |
| `CLUB_TIMEZONE` | Zona horaria (RN-31) | `America/Argentina/Buenos_Aires` |
| `CORS_ALLOWED_ORIGINS` | Orígenes permitidos | `http://localhost:8080` |
| `MP_ACCESS_TOKEN` | Credencial de Mercado Pago del club | — |
| `MP_WEBHOOK_SECRET` | Clave para validar la firma de los webhooks | — |
| `PAYMENT_HOLD_MINUTES` | Plazo para pagar (RN-13) | `10` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | Servidor de email | `mailpit` / `1025` en dev |
| `MAIL_FROM` | Remitente | `Mi Club <no-reply@miclub.com>` |
| `DEMO_DATA` | Carga datos de demostración | `false` |
| `TUNNEL_TOKEN` | Token de Cloudflare Tunnel (perfil `tunnel`) | — |

`.env` nunca se sube al repositorio; `.env.example` sí, sin valores reales.

## 11. Estructura del repositorio

```
AppReservaCanchas/
├── .specify/                  # Spec Kit: constitución, plantillas, scripts
├── .claude/skills/            # Skills /speckit-* (los crea specify init)
├── .github/workflows/         # ci.yml (push a dev, PR y main), release.yml (tags)
├── specs/NNN-nombre/          # spec, plan, research, data-model, contracts, quickstart, tasks
├── docs/                      # Guía, decisiones, prompts y contexto
├── backend/                   # Spring Boot, Maven wrapper, Dockerfile, .dockerignore
├── frontend/                  # React + Vite, nginx.conf, Dockerfile, .dockerignore
├── e2e/                       # Playwright
├── compose.yaml
├── compose.dev.yaml
├── .env.example
├── .gitattributes             # LF para scripts y Dockerfiles
├── .gitignore
└── README.md
```

## 12. API orientativa

El contrato real es el OpenAPI que genera el backend (springdoc); el frontend genera sus tipos
desde ahí.

| Método y ruta | Acceso |
|---|---|
| `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout` | Público / sesión |
| `POST /api/auth/verify-email`, `POST /api/auth/resend-verification` | Público / jugador |
| `POST /api/auth/forgot-password`, `POST /api/auth/reset-password` | Público |
| `GET/PATCH /api/me`, `PUT /api/me/password` | Usuario |
| `DELETE /api/me` | Jugador (RN-36) |
| `GET /api/club`, `GET /api/club/legal` | Público |
| `GET /api/courts`, `GET /api/courts/{id}/availability?date=` | Público |
| `POST /api/bookings`, `GET /api/bookings/mine`, `POST /api/bookings/{id}/cancel` | Jugador |
| `POST /api/bookings/{id}/checkout` | Jugador (link de pago de una reserva pendiente) |
| `POST /api/payments/webhook` | Mercado Pago (firma validada) |
| `GET /api/staff/bookings?date=`, `POST /api/staff/bookings` | Gestión |
| `POST /api/staff/bookings/{id}/mark-paid`, `POST /api/staff/bookings/{id}/cancel` | Gestión |
| `POST /api/staff/bookings/{id}/reschedule` | Gestión (RN-35) |
| `/api/admin/courts`, `/api/admin/opening-hours` | Admin |
| `/api/admin/blocks`, `POST /api/admin/blocks/preview` (reservas afectadas) | Admin (RN-07) |
| `/api/admin/settings`, `/api/admin/employees`, `/api/admin/refund-issues` | Admin |
| `GET /api/admin/stats/occupancy`, `GET /api/admin/stats/revenue` | Admin |

Errores en formato **Problem Details (RFC 9457)** con mensajes en español: `400` validación,
`401` sin sesión, `403` sin permiso, `404` inexistente, `409` conflicto de negocio, `423` cuenta
bloqueada, `429` demasiados intentos.

### 12.1 Pantallas

| Área | Pantallas |
|---|---|
| Pública | Inicio (club, canchas y disponibilidad), Registro, Login, Verificar email, Recuperar contraseña, Términos, Privacidad |
| Jugador | Confirmar reserva, Resultado del pago, Mis reservas, Perfil (con eliminar cuenta) |
| Gestión | Grilla del día, Nueva reserva telefónica, Reprogramar reserva |
| Admin | Canchas, Horarios, Bloqueos, Configuración y textos legales, Empleados, Reembolsos con problemas, Estadísticas |

## 13. Stack tecnológico (confirmado)

| Capa | Tecnología |
|---|---|
| Backend | Java 25 (LTS) + Spring Boot 4 (Web, Security, Data JPA, Validation, Actuator, Mail) |
| Build | Maven con wrapper |
| Acceso a datos | Spring Data JPA (Hibernate), con consultas nativas donde haga falta |
| Migraciones | Flyway con SQL plano |
| Base de datos | PostgreSQL, última versión mayor estable al hacer el plan (con `btree_gist` para la exclusión por rango) |
| Autenticación | Spring Security + JWT de acceso + refresh token en cookie HttpOnly; BCrypt |
| Pagos | Mercado Pago Checkout Pro (SDK oficial de Java) |
| Email | SMTP genérico por variables de entorno; Mailpit en desarrollo |
| Tareas en segundo plano | Tareas programadas de Spring + cola de emails en la base |
| Documentación de API | springdoc-openapi; cliente TypeScript generado desde el OpenAPI |
| Frontend | React + Vite + TypeScript |
| UI | Tailwind CSS + shadcn/ui; gráficos con Recharts (componentes Chart de shadcn/ui) |
| Datos y rutas en el frontend | TanStack Query + React Router |
| Servidor web | nginx-unprivileged (Alpine) |
| Tests | JUnit 5, Testcontainers, cobertura con JaCoCo; Vitest + Testing Library; Playwright |
| Calidad | Spotless; ESLint + Prettier |
| Orquestación | Docker Compose (`compose.yaml` y `compose.dev.yaml`) |
| CI/CD | GitHub Actions |
| Registry | GitHub Container Registry (GHCR) |
| Observabilidad | Logs JSON en stdout + Actuator (health y métricas) |
| Túnel | Cloudflare Tunnel (`cloudflared`) para webhooks en desarrollo y despliegue provisorio |
| Despliegue provisorio | Docker Compose local + Cloudflare Tunnel |
| Despliegue definitivo | Dokploy en el VPS de la institución (PEND-02) |
| Repositorio | GitHub público; ramas `main` (estable) y `dev` (integración), ver §16.4 |
| Asistente SDD | Claude Code con Spec Kit |

## 14. Pendientes

| # | Tema | Estado | Cuándo se resuelve |
|---|---|---|---|
| PEND-01 | Nombre definitivo del producto | Se usa "AppReservaCanchas" como provisorio. La interfaz muestra el nombre del club como título principal y el del producto solo en el pie, desde una única constante | Antes de la versión 1.0.0 |
| PEND-02 | Entorno de despliegue definitivo | Dokploy en el VPS de la institución, sujeto a permiso. Mientras tanto: Compose local + Cloudflare Tunnel | Cuando se confirme el acceso; luego enmienda MINOR |
| PEND-03 | Versiones exactas | Se fija la última estable de cada imagen y dependencia en el plan de cada funcionalidad | En cada `/speckit-plan` |

## 15. Supuestos a confirmar en `/speckit-clarify`

Valores por defecto razonables que no se discutieron en la sesión de diseño. Si
`/speckit-clarify` no los cuestiona, quedan como están.

| # | Supuesto |
|---|---|
| S-01 | Las reservas telefónicas respetan RN-03, RN-05, RN-07 y RN-08, pero no RN-06, RN-10 ni RN-11. |
| S-02 | La hora de inicio del precio nocturno es una sola para todo el club. |
| S-03 | El jugador puede volver a pedir el link de pago de una reserva pendiente mientras no venza. |
| S-04 | La grilla de gestión muestra reservas pendientes de pago, confirmadas, pagadas y bloqueos con colores distintos. |
| S-05 | El administrador inicial no tiene que verificar su email. |
| S-06 | Los datos de demostración (`DEMO_DATA=true`) incluyen 2 canchas de fútbol 5, 2 de pádel, horario semanal, 1 empleado, 3 jugadores verificados y reservas de las próximas dos semanas. |

## 16. Flujo de desarrollo

### 16.1 Funcionalidades (en este orden)

| # | Funcionalidad | Incluye |
|---|---|---|
| 001 | `fundaciones` | Estructura del repo, esqueletos de backend y frontend, Dockerfiles, `compose.yaml` y `compose.dev.yaml`, `.env.example`, Flyway, configuración inicial del club, admin inicial, logs JSON, healthchecks, generación del cliente OpenAPI, CI de PR (lint, tests, build) |
| 002 | `cuentas-y-roles` | Registro con términos, verificación de email, login, refresh, logout, bloqueo por intentos, recuperación de contraseña, perfil, baja de cuenta (la condición de "sin reservas activas" se completa en 004), gestión de empleados, cola de emails, textos legales |
| 003 | `canchas-horarios-y-bloqueos` | Canchas con precios diurno y nocturno, horario semanal, bloqueos (la cancelación de reservas afectadas se completa en 004), parámetros del club, vista pública de canchas |
| 004 | `reservas` | Disponibilidad, reserva del jugador (con la pasarela de pago simulada detrás de una interfaz), mis reservas, cancelaciones, aviso de no cancelable, grilla de gestión, reservas telefónicas, reprogramación, marcar pagado, bloqueos con reservas afectadas, historial de reservas, emails de reserva |
| 005 | `pagos-y-estadisticas` | Mercado Pago Checkout Pro, webhook con firma, idempotencia, vencimiento, pago tardío, pago de reserva cancelada, reembolsos y reembolsos fallidos; estadísticas de ocupación e ingresos |
| 006 | `publicacion-y-despliegue` | Publicación en GHCR, workflow de release, perfil `tunnel`, despliegue provisorio, guía de Dokploy, E2E con Playwright en CI, datos de demostración, README final con tamaños de imagen |

### 16.2 Ciclo por funcionalidad

**Checkpoint de decisiones** → `/speckit-specify` → `/speckit-clarify` → `/speckit-plan` →
`/speckit-tasks` → `/speckit-analyze` → `/speckit-implement` → verificación manual → PR con
squash a `dev` (§16.4).

- `/speckit-specify` describe qué y por qué, sin tecnologías.
- `/speckit-plan` usa el stack de §13 y fija versiones exactas (PEND-03).
- El **Constitution Check** verifica la Verificación de los principios I a X que apliquen, que
  no se sale de §7 y que cada RN tocada tiene su test.
- **Definición de terminado:** CI en verde, `docker compose up` funciona desde un clon limpio,
  `quickstart.md`, `.env.example` y `README.md` actualizados.

### 16.3 Checkpoint de decisiones

Antes de especificar cada funcionalidad se hace un checkpoint con el prompt de
`docs/prompt-checkpoint.md`:

1. El asistente lista las decisiones de `docs/decisiones.md`, las reglas de §6 y los supuestos
   de §15 que afectan a esa funcionalidad, y pide **confirmarlas o cambiarlas**.
2. Busca **decisiones nuevas**: casos límite o inconsistencias que la constitución no resuelve
   para esa funcionalidad, y las plantea como preguntas con opciones y recomendación.
3. Registra el resultado en `docs/decisiones.md` (con estado y fecha).
4. Si algo cambió, se enmienda esta constitución con `/speckit-constitution` (MINOR) antes de
   seguir.

No se ejecuta `/speckit-specify` de una funcionalidad sin su checkpoint hecho.

### 16.4 Ramas e integración

| Rama | Uso | Cómo se integra | Protección |
|---|---|---|---|
| `main` | Versión estable y rama por defecto; de acá se publican las imágenes y los tags | Solo por PR desde `dev`, con **merge commit** | PR obligatorio, solo merge commit, sin force push ni borrado |
| `dev` | Integración del desarrollo | PR con **squash** desde las ramas de funcionalidad, o push directo para cambios chicos | Sin force push ni borrado; se permite push directo |
| `NNN-nombre` | Una funcionalidad de Spec Kit; se crea desde `dev` | PR con squash a `dev` | — |
| `chore/…`, `fix/…`, `docs/…` | Cambios fuera de una funcionalidad | PR con squash a `dev` o push directo | — |

- Antes de `/speckit-specify` hay que estar en `dev` actualizada, porque Spec Kit crea la rama
  de la funcionalidad desde la rama actual.
- `dev` se pasa a `main` cuando hay una versión estable (como mínimo al cerrar cada
  funcionalidad) y después se crea el tag `vX.Y.Z` sobre `main`.
- Los mensajes de commit y los títulos de PR siguen **Conventional Commits** con el tipo en
  inglés (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `build`) y la descripción
  en **español latinoamericano**. Ejemplo: `feat: agrega la grilla de reservas del día`.

## 17. Gobernanza

- Esta constitución prevalece sobre cualquier otra práctica del proyecto.
- Toda enmienda se registra en el Sync Impact Report, en `docs/decisiones.md` y se versiona con
  **versionado semántico**:
  - **MAJOR:** se elimina o redefine un principio de forma incompatible.
  - **MINOR:** se agrega un principio, una sección o funcionalidad, o se resuelve o cambia una
    decisión.
  - **PATCH:** aclaraciones o correcciones de redacción.
- Las especificaciones, planes y tareas tienen que respetarla; cualquier desvío se justifica en
  el plan.

**Versión**: 1.1.0 | **Ratificada**: 2026-12-11 | **Última modificación**: 2026-12-11
