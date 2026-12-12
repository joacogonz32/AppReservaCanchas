# Registro de decisiones

Decisiones de diseño de AppReservaCanchas. La constitución
(`.specify/memory/constitution.md`) las incorpora como reglas y principios; este archivo guarda
qué se eligió, qué se descartó y en qué parte de la constitución impacta.

- **Estados:** `CONFIRMADA`, `PENDIENTE`, `CAMBIADA` (indicar por cuál se reemplazó).
- **Checkpoint:** antes de cada funcionalidad se reconfirman las decisiones que la afectan
  (constitución §16.3, `docs/prompt-checkpoint.md`). Las decisiones nuevas se agregan al final
  con el siguiente número libre.
- Fecha de la sesión de diseño inicial: **2026-12-11**.

## Producto y alcance

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-01 | Nombre del producto | Provisorio "AppReservaCanchas"; el definitivo se elige más adelante | Nombre fijo ahora | §1, PEND-01 | PENDIENTE |
| D-02 | Deportes | Fútbol 5 (60 min) y pádel (90 min), fijos | Agregar tenis; deportes configurables | RN-01 | CONFIRMADA |
| D-03 | Clubes por instancia | Uno (single-tenant) | Multi-club | §1 | CONFIRMADA |
| D-04 | Objetivo | Producto real para un club y proyecto de portafolio | Solo aprendizaje | §1, principio X | CONFIRMADA |
| D-05 | Pagos | Pago total online con Mercado Pago | Sin pagos; seña | RN-13 | CONFIRMADA |
| D-06 | Emails | Confirmación, cancelación y recuperación de contraseña (más verificación) | Solo recuperación; sin emails | RN-28 | CONFIRMADA |
| D-07 | Disponibilidad pública | Se ve sin sesión; reservar pide sesión | Todo con sesión | §3.2 | CONFIRMADA |
| D-08 | Reservas telefónicas | La gestión reserva con nombre y teléfono del cliente, sin cuenta | Solo para registrados; no permitir | CU-11, RN-17 | CONFIRMADA |
| D-63 | Extras de la versión 1 | Entran las estadísticas; quedan afuera fotos, turnos fijos y lista de espera | — | §7 | CONFIRMADA |
| D-65 | Estadísticas | Ocupación e ingresos | Cancelaciones; exportar CSV | RN-29, RN-30 | CONFIRMADA |
| D-66 | Acceso a estadísticas | Solo el administrador | Admin y empleado | §3.2 | CONFIRMADA |
| D-75 | Gestión de jugadores | No en la versión 1 | Listado y suspensión | §7 | CONFIRMADA |
| D-79 | Ausencias (no-show) | No se registran en la versión 1 | Marcar "no se presentó" | §7 | CONFIRMADA |

## Pagos

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-09 | Turno durante el pago | Se bloquea 10 minutos (`PENDING_PAYMENT`) | 15 minutos; sin bloqueo | RN-13, RN-15 | CONFIRMADA |
| D-10 | Reembolso por cancelación del jugador | Automático y total dentro del plazo | Manual; sin reembolso | RN-18 | CONFIRMADA |
| D-11 | Integración | Checkout Pro (redirección), confirmación por webhook | Checkout Bricks | RN-13, RN-14 | CONFIRMADA |
| D-12 | Pago de reservas telefónicas | En el club; la gestión lo marca | Link de pago | RN-17 | CONFIRMADA |
| D-57 | Cancelación por el club | Reembolso total automático siempre, con email y motivo | El admin decide | RN-19 | CONFIRMADA |
| D-72 | Pago aprobado de una reserva cancelada | Reembolso automático y email | Confirmar si sigue libre | RN-34 | CONFIRMADA |
| D-77 | Comisión de Mercado Pago | La absorbe el club; el precio publicado es el final | Recargo por pago online | RN-37 | CONFIRMADA |
| D-78 | Comprobante | Email de confirmación más el de Mercado Pago; sin factura | Factura electrónica (ARCA) | RN-37, §7 | CONFIRMADA |

## Reglas de turnos y reservas

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-13 | Horario | Distinto por día de la semana | Único; por día y cancha | RN-02 | CONFIRMADA |
| D-14 | Bloqueos | Por cancha (o todas) y rango de fecha y hora, con motivo | Solo días completos; sin bloqueos | RN-07 | CONFIRMADA |
| D-15 | Cambio de horario con reservas | Las reservas se mantienen; superposición controlada por rango | Bloquear el cambio; cambio desde una fecha | RN-03, RN-04 | CONFIRMADA |
| D-16 | Valores por defecto | 14 días de anticipación, 3 reservas activas, 24 h para cancelar | 7/2/12; 30/5/48 | RN-06, RN-10, RN-18 | CONFIRMADA |
| D-17 | Precio | Por cancha, diurno y nocturno con hora de corte | Fijo; tabla por día y franja | RN-12 | CONFIRMADA |
| D-18 | Medianoche | El cierre es como máximo a las 24:00 | Hasta las 02:00 | RN-02 | CONFIRMADA |
| D-20 | Superposición por jugador | No permitida | Permitida | RN-11 | CONFIRMADA |
| D-61 | Precisiones | Turno en curso no reservable; anticipación inclusiva; deporte inmutable; cancha con reservas se desactiva; reserva empezada no se cancela; email único sin distinguir mayúsculas | — | RN-05, RN-06, RN-08, RN-21, §5 | CONFIRMADA |
| D-69 | Hora límite para reservar online | Hasta 30 minutos antes del inicio | 1 hora; inicio menos 10 min | RN-05 | CONFIRMADA |
| D-70 | Reserva dentro del plazo de cancelación | Aviso claro antes de pagar | Gracia de 15 min; no permitir | RN-32 | CONFIRMADA |
| D-71 | Cambio del plazo de cancelación | Se aplica el vigente al reservar | El vigente al cancelar | RN-33 | CONFIRMADA |
| D-73 | Bloqueo con reservas existentes | Se bloquea y se cancelan las afectadas en la misma acción, con reembolso y email | Cancelar una por una antes | RN-07 | CONFIRMADA |
| D-74 | Reprogramación | La gestión mueve a otro turno libre del mismo deporte, conservando pago y precio | Cualquier turno ajustando diferencia; no permitir | RN-35 | CONFIRMADA |
| D-62 | Moneda y zona horaria | ARS; zona fija por variable de entorno | Configurables desde la interfaz | RN-31 | CONFIRMADA |

## Cuentas, roles y seguridad

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-19 | Roles de gestión | Administrador y empleado | Varios admins iguales; un solo admin sin empleados | §3 | CONFIRMADA |
| D-80 | Cantidad de administradores | Uno solo, más los empleados | Varios administradores | RN-27 | CONFIRMADA |
| D-21 | Login | Email y contraseña | Sumar Google; solo Google | §7 | CONFIRMADA |
| D-22 | Verificación de email | Obligatoria antes de la primera reserva | No verificar | RN-09, RN-25 | CONFIRMADA |
| D-23 | Sesión | Token de acceso de 15 min + refresh de 7 días en cookie HttpOnly | Token único de 8 h; sesión en servidor | Principio IV | CONFIRMADA |
| D-24 | Perfil | Nombre, email y teléfono; edita nombre, teléfono y contraseña | Sin edición; edición de email | CU-05 | CONFIRMADA |
| D-58 | Protección del login | Contraseña de 8+ caracteres y bloqueo de 15 min tras 5 intentos | Sin límite; chequeo de contraseñas filtradas | RN-23, RN-24 | CONFIRMADA |
| D-59 | Legales | Términos y privacidad con aceptación obligatoria al registrarse | Solo informativos; nada | RN-26 | CONFIRMADA |
| D-76 | Baja de cuenta | El jugador la elimina y sus datos se anonimizan | Por pedido al club; nada | RN-36 | CONFIRMADA |

## Tecnología

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-25 | Backend | Java + Spring Boot | NestJS; FastAPI; Go | §13 | CONFIRMADA |
| D-29 | Versiones del backend | Java 25 (LTS) + Spring Boot 4 | Java 21 + Spring Boot 3.5 | §13 | CONFIRMADA |
| D-30 | Build | Maven con wrapper | Gradle | §13 | CONFIRMADA |
| D-32 | Acceso a datos | Spring Data JPA (Hibernate) | jOOQ; JdbcClient | §13 | CONFIRMADA |
| D-26 | Base de datos | PostgreSQL | MySQL/MariaDB | RN-03, §13 | CONFIRMADA |
| D-31 | Migraciones | Flyway con SQL plano | Liquibase | Principio III | CONFIRMADA |
| D-27 | Tareas en segundo plano | Tareas programadas en el backend + cola de emails en la base | Redis; RabbitMQ | Principio IX | CONFIRMADA |
| D-28 | Idioma del código | Inglés | Español | Principio VIII | CONFIRMADA |
| D-33 | Frontend | React + Vite + TypeScript | Next.js; Angular; Vue | §13 | CONFIRMADA |
| D-34 | UI | Tailwind CSS + shadcn/ui | MUI; CSS Modules | §13 | CONFIRMADA |
| D-35 | Datos y rutas del frontend | TanStack Query + React Router | fetch + Context; Redux Toolkit | §13 | CONFIRMADA |
| D-36 | Dispositivos | Mobile-first para jugadores, escritorio para la gestión | PWA; solo escritorio | Principio X | CONFIRMADA |
| D-68 | Gráficos | Recharts (componentes Chart de shadcn/ui) | Chart.js; solo tablas | §13 | CONFIRMADA |
| D-39 | Contrato de la API | OpenAPI generado por el backend + cliente TypeScript generado | Contract-first; tipos a mano | §12 | CONFIRMADA |
| D-44 | Email en producción | SMTP genérico por variables de entorno; Mailpit en desarrollo | API de Resend o Brevo | §10 | CONFIRMADA |
| D-67 | Versiones exactas | Última estable al hacer cada plan, fijada con versión exacta | Mantener PostgreSQL 17 | PEND-03 | CONFIRMADA |

## Calidad

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-37 | Tests del backend | Unitarios + integración con Testcontainers; cobertura ≥ 80 % en servicios | Sin umbral; solo unitarios | Principio VI | CONFIRMADA |
| D-38 | Tests del frontend | Vitest + Testing Library + E2E con Playwright de flujos clave | Sin E2E; sin tests | Principio VI | CONFIRMADA |
| D-40 | Formato y lint | Spotless + ESLint + Prettier, chequeados en CI | Solo local; nada | Principio VI | CONFIRMADA |

## Contenedores, CI/CD y despliegue

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-41 | Orquestación | Docker Compose | Kubernetes; Swarm | Principio I | CONFIRMADA |
| D-42 | Imagen del backend | Temurin JRE Alpine con capas de Spring Boot | jlink; distroless; GraalVM nativo | Principio II | CONFIRMADA |
| D-51 | Servidor web | nginx-unprivileged (Alpine) | Caddy | Principio II | CONFIRMADA |
| D-43 | Entorno de desarrollo | Base y Mailpit en Docker; backend y frontend locales con recarga | Todo en Docker; solo compose de producción | §9 | CONFIRMADA |
| D-50 | Webhooks en desarrollo | Cloudflare Tunnel (`cloudflared`) | ngrok | §9 | CONFIRMADA |
| D-52 | Observabilidad | Logs JSON + health y métricas de Actuator | Prometheus/Grafana; Sentry | Principio III | CONFIRMADA |
| D-45 | CI/CD | GitHub Actions | GitLab CI | Principio VII | CONFIRMADA |
| D-46 | Registry | GHCR | Docker Hub; ambos | Principio VII | CONFIRMADA |
| D-48 | Seguridad de la cadena de suministro | Ninguna por ahora | Trivy; Dependabot; SBOM y firma | §7 | CONFIRMADA |
| D-47 | Despliegue definitivo | Dokploy en el VPS de la institución, sujeto a permiso | — | PEND-02 | PENDIENTE |
| D-49 | Despliegue provisorio | Docker Compose local + Cloudflare Tunnel, sin Dokploy | Oracle Cloud Free + Dokploy; Dokploy en VM local | §9, §13 | CONFIRMADA |
| D-60 | Datos de demostración | Opcionales con `DEMO_DATA=true` | Sin datos de demo | S-06 | CONFIRMADA |

## Proceso

| ID | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|
| D-53 | División del trabajo | 6 funcionalidades incrementales | 3 grandes; MVP primero | §16.1 | CONFIRMADA |
| D-54 | Repositorio | Público en GitHub | Privado | §13 | CONFIRMADA |
| D-55 | Flujo de Git | GitHub Flow con squash merge | Directo a `main` | §16 | CAMBIADA por D-81 |
| D-56 | Idioma de commits y documentación | Commits y PR en inglés; documentación y specs en español | Todo en inglés; todo en español | Principio VIII | CAMBIADA por D-82 |
| D-64 | Asistente SDD | Claude Code con Spec Kit | Copilot; otros | §13 | CONFIRMADA |

## Decisiones agregadas en checkpoints

Las decisiones nuevas de cada checkpoint (o de cambios de configuración del repositorio) van
acá, desde **D-81**, con la funcionalidad en que surgieron.

| ID | Funcionalidad | Tema | Decisión | Descartado | Impacto | Estado |
|---|---|---|---|---|---|---|
| D-81 | — (repositorio) | Flujo de ramas | `main` estable y `dev` de integración. Las funcionalidades salen de `dev` y vuelven por PR con squash; `dev` pasa a `main` por PR con merge commit | GitHub Flow sobre `main`; squash de `dev` a `main`; rebase | §16.4, principio VII | CONFIRMADA (2026-12-11) |
| D-82 | — (repositorio) | Idioma de commits y PR | Español latinoamericano, con el tipo de Conventional Commits en inglés (`docs: sincroniza…`) | Inglés; todo en español | Principio VIII, §16.4 | CONFIRMADA (2026-12-11) |
| D-83 | — (repositorio) | Protección de `dev` | Se permite push directo; solo se bloquean el force push y el borrado | PR obligatorio con squash | §16.4 | CONFIRMADA (2026-12-11) |
| D-84 | — (repositorio) | Rama por defecto | `main` | `dev` | §16.4 | CONFIRMADA (2026-12-11) |
