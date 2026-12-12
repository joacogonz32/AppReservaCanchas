# Prompts de Spec Kit por funcionalidad

Son la base de cada paso. El **checkpoint de decisiones** (`docs/prompt-checkpoint.md`) puede
ajustarlos según lo que se confirme o se decida de nuevo: si te da una versión ajustada, usá esa.

Los prompts de `/speckit-plan` son comunes a todas las funcionalidades más un agregado
específico.

## Agregado común para todos los `/speckit-plan`

Pegalo al principio de cada `/speckit-plan` y agregá después el texto específico de la
funcionalidad.

````text
Usá el stack confirmado en la sección 13 de la constitución y las decisiones de docs/decisiones.md. Fijá versiones exactas verificando la última estable de cada imagen y dependencia (PEND-03); nunca latest. Respetá la arquitectura de la sección 9, la estructura de la sección 11 y las convenciones de las funcionalidades anteriores. Incluí en el plan una tabla "RN → test" con las reglas que toca esta funcionalidad, y en el Constitution Check la Verificación de cada principio que aplique.
````

## 001 · fundaciones

**`/speckit-specify`**

````text
/speckit-specify Funcionalidad 001 "fundaciones" de AppReservaCanchas, según la constitución. Es la base del sistema: cualquiera puede levantar la aplicación completa con un único comando desde un clon limpio y ver la página pública con el nombre del club (CU-06 en su versión mínima). En el primer arranque el sistema crea el administrador inicial (RN-22) y la configuración del club con sus valores por defecto, y si faltan datos obligatorios no arranca y lo explica. Debe existir además un entorno de desarrollo con la base de datos, un servidor de email de prueba y un túnel público para recibir notificaciones externas, y un control automático en cada pull request que verifica formato, tests y construcción. Describí qué hace y por qué, sin nombrar tecnologías, con escenarios de aceptación y casos límite (variables faltantes, base de datos que tarda en arrancar, reinicio conservando los datos, segundo arranque sin duplicar el administrador).
````

**`/speckit-plan`** (agregado específico)

````text
Esta funcionalidad define la base técnica de todo el proyecto: estructura del monorepo; esqueleto de Spring Boot con Actuator, logs JSON, Flyway con la migración inicial (club settings, opening hours vacías, users) y creación del admin inicial; esqueleto de React + Vite + TypeScript con Tailwind, shadcn/ui, React Router, TanStack Query y la generación del cliente desde el OpenAPI; Dockerfiles multi-stage (Temurin JRE Alpine con capas; nginx-unprivileged con proxy de /api); compose.yaml (frontend, backend, db, perfil tunnel) y compose.dev.yaml (db, mailpit, cloudflared); .env.example con los nombres definitivos de las variables de la sección 10; .gitattributes; workflow de CI para push a dev y PR con Spotless, ESLint, Prettier, tests, cobertura con JaCoCo (umbral 80 % en servicios) y build de imágenes sin publicar.
````

## 002 · cuentas-y-roles

**`/speckit-specify`**

````text
/speckit-specify Funcionalidad 002 "cuentas y roles" de AppReservaCanchas, según la constitución. Cubre CU-01 a CU-05, CU-17 (solo textos legales), CU-18 y CU-22: registro de jugadores con nombre, email, teléfono y aceptación de términos y privacidad; verificación de email y reenvío; inicio de sesión con sesión que se renueva sola y cierre de sesión; bloqueo temporal por intentos fallidos; recuperación de contraseña; edición de perfil y cambio de contraseña; eliminación de cuenta con anonimización; alta, desactivación y reactivación de empleados por el administrador, que reciben un email para establecer su contraseña; edición de los textos legales. Los emails se envían en segundo plano sin bloquear la operación. Aplicá RN-09 y RN-22 a RN-28 y RN-36. Sin tecnologías. Incluí casos límite: email repetido con otra capitalización, link vencido o ya usado, cuenta bloqueada, empleado desactivado intentando entrar, sesión renovada en dos pestañas, cierre de sesión que revoca la renovación.
````

**`/speckit-plan`** (agregado específico)

````text
Definí Spring Security con JWT de acceso de 15 minutos y refresh token de 7 días en cookie HttpOnly, Secure, SameSite=Strict, limitada a /api/auth, con rotación, detección de reutilización y guardado como hash; BCrypt; bloqueo por intentos; tokens de verificación y recuperación de un solo uso; la cola de emails (EmailOutbox) con tarea programada y reintentos usando Spring Mail y Mailpit en desarrollo; plantillas de email en español; manejo del token de acceso en memoria en el frontend con renovación automática; tests de autorización por rol.
````

## 003 · canchas-horarios-y-bloqueos

**`/speckit-specify`**

````text
/speckit-specify Funcionalidad 003 "canchas, horarios y bloqueos" de AppReservaCanchas, según la constitución. Cubre CU-14, CU-15, CU-16, CU-17 (parámetros del club) y la parte pública de CU-06: el administrador crea, edita, activa, desactiva y elimina canchas con precio diurno y nocturno; define el horario semanal del club; crea y elimina bloqueos de una cancha o de todas con motivo; edita los datos y parámetros del club; cualquiera ve las canchas activas y la información del club. Aplicá RN-01, RN-02, RN-07 (sin la parte de reservas afectadas, que se completa en la funcionalidad de reservas), RN-08 y RN-12. Sin tecnologías. Incluí casos límite: nombre de cancha repetido, precio inválido, día con horario que no admite ningún turno, cierre después de las 24:00, bloqueo con fin anterior al inicio, intento de cambiar el deporte, acceso de un empleado o jugador a estas acciones.
````

**`/speckit-plan`** (agregado específico)

````text
Definí las migraciones de courts, opening_hours y court_blocks; el cálculo de la grilla de turnos por día de la semana como servicio puro y testeado con los ejemplos de RN-01; la validación del horario semanal; las pantallas de administración de escritorio con shadcn/ui; la vista pública mobile-first de canchas.
````

## 004 · reservas

**`/speckit-specify`**

````text
/speckit-specify Funcionalidad 004 "reservas" de AppReservaCanchas, según la constitución. Cubre CU-06 (disponibilidad completa), CU-07 (sin la integración real de pago, que se hace en la funcionalidad siguiente), CU-08 a CU-13 y CU-21: ver disponibilidad por cancha y fecha; reservar quedando pendiente de pago con plazo; aviso de no cancelable antes de pagar; mis reservas; cancelación por el jugador y por la gestión con motivo; grilla diaria de gestión; reservas telefónicas; marcar pagado en el club; reprogramación; bloqueos que cancelan las reservas afectadas; historial de cada reserva; emails de confirmación, cancelación y reprogramación. Aplicá RN-03 a RN-12, RN-15, RN-17 a RN-21, RN-28, RN-32, RN-33, RN-35 y la condición de RN-36. Sin tecnologías. Incluí casos límite: dos jugadores reservando el mismo turno al mismo tiempo, reserva contra un bloqueo creado en el mismo instante, reserva a menos de 30 minutos del inicio, último turno del día, límite de reservas activas, jugador con dos turnos superpuestos en canchas distintas, cancelación justo en el límite del plazo, cambio del plazo después de reservar, reprogramación a un turno con otro precio, reserva pendiente vencida.
````

**`/speckit-plan`** (agregado específico)

````text
Definí la restricción de exclusión por rango con btree_gist sobre las reservas PENDING_PAYMENT y CONFIRMED; el bloqueo pesimista de cancha y jugador al crear reservas, bloqueos y reprogramaciones; la expiración de pendientes vencidas en la misma transacción y por tarea programada; una interfaz PaymentGateway con una implementación simulada para esta funcionalidad; BookingEvent como historial; el Clock inyectable; los tests de concurrencia con Testcontainers; la grilla de gestión de escritorio y el flujo de reserva mobile-first.
````

## 005 · pagos-y-estadisticas

**`/speckit-specify`**

````text
/speckit-specify Funcionalidad 005 "pagos y estadísticas" de AppReservaCanchas, según la constitución. Cubre el pago online de CU-07, CU-19 y la parte de pagos de CU-20: pagar la reserva en la pasarela externa y volver a la app viendo el resultado; confirmación solo por notificación verificada; vencimiento de reservas no pagadas; pago tardío; pago de una reserva ya cancelada; reembolsos automáticos totales por cancelación del jugador, del club o por bloqueo; reembolsos fallidos visibles para el administrador; estadísticas de ocupación e ingresos para el administrador con gráficos y filtros por período. Aplicá RN-13 a RN-20, RN-29, RN-30, RN-34 y RN-37. Sin tecnologías. Incluí casos límite: notificación repetida, notificación con firma inválida, pago rechazado y reintento dentro del plazo, pago aprobado después del vencimiento con el turno ocupado y libre, reembolso rechazado, estadísticas de un período sin reservas.
````

**`/speckit-plan`** (agregado específico)

````text
Implementá PaymentGateway con el SDK oficial de Mercado Pago (Checkout Pro): creación de preferencias con back_urls y notification_url desde PUBLIC_BASE_URL, validación de la firma x-signature con MP_WEBHOOK_SECRET, consulta del pago a la API, idempotencia por providerPaymentId y reembolsos totales. Usá WireMock para simular Mercado Pago en los tests y documentá cómo probar con las credenciales y usuarios de prueba de Mercado Pago y el túnel de cloudflared. Definí las consultas de ocupación e ingresos (RN-29 y RN-30) y el dashboard con los componentes Chart de shadcn/ui (Recharts).
````

## 006 · publicacion-y-despliegue

**`/speckit-specify`**

````text
/speckit-specify Funcionalidad 006 "publicación y despliegue" de AppReservaCanchas, según la constitución. Cada cambio integrado a la rama principal y cada versión etiquetada publican las imágenes con etiquetas trazables; un chequeo fallido impide publicar. La aplicación se despliega con las mismas imágenes y el mismo archivo de orquestación en un entorno provisorio accesible públicamente por HTTPS, y queda documentado cómo hacerlo en el entorno definitivo cuando esté disponible (PEND-02). Los flujos clave (registrarse, reservar y pagar; grilla de gestión) se prueban de punta a punta en vista móvil y de escritorio. Se pueden cargar datos de demostración opcionales. El README explica cómo levantar, configurar, desarrollar y desplegar el sistema, e informa el tamaño de cada imagen. Sin tecnologías.
````

**`/speckit-plan`** (agregado específico)

````text
Definí el workflow de publicación en GHCR (etiquetas sha-<commit> y main en main; X.Y.Z y X.Y en tags vX.Y.Z; etiquetas OCI con versión, origen, revisión y fecha); cómo compose.yaml usa las imágenes publicadas; el perfil tunnel con cloudflared y un túnel con nombre para una URL estable; la guía de despliegue en Dokploy; los E2E de Playwright en CI contra el stack de Docker (viewports móvil y escritorio) con Mercado Pago simulado; la carga de datos de demostración con DEMO_DATA (S-06); la medición del tamaño de las imágenes contra los objetivos del principio II; el README final.
````
