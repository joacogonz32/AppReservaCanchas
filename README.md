# AppReservaCanchas

Aplicación web para reservar canchas de **fútbol 5** y **pádel**, con **pago online por Mercado
Pago**. Cada club despliega su propia instancia y la configura con sus canchas, horarios y
precios.

> **Estado:** en diseño. La especificación está completa y el desarrollo empieza por la
> funcionalidad `001-fundaciones`. "AppReservaCanchas" es un nombre provisorio.

## Qué hace

**Jugadores**
- Ven la disponibilidad de las canchas sin necesidad de registrarse.
- Se registran, verifican su email y reservan desde el celular.
- Pagan el turno con Mercado Pago (Checkout Pro); el turno queda retenido 10 minutos mientras
  pagan.
- Cancelan con reembolso automático dentro del plazo del club.

**Recepción del club (empleados)**
- Grilla del día de todas las canchas.
- Reservas telefónicas, registro de pagos en el club, cancelaciones y reprogramaciones.

**Administrador**
- Canchas con precio diurno y nocturno, horario por día de la semana y bloqueos por
  mantenimiento o torneos.
- Configuración del club, textos legales y gestión de empleados.
- Estadísticas de ocupación e ingresos.

## Stack

| Capa | Tecnología |
|---|---|
| Backend | Java 25, Spring Boot 4 (Web, Security, Data JPA, Validation, Actuator, Mail), Maven |
| Base de datos | PostgreSQL con migraciones Flyway |
| Frontend | React, Vite, TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, React Router, Recharts |
| Pagos | Mercado Pago Checkout Pro con webhooks verificados |
| Tests | JUnit 5, Testcontainers, Vitest, Testing Library, Playwright |
| Contenedores | Docker multi-stage (Temurin JRE Alpine, nginx-unprivileged), Docker Compose |
| CI/CD | GitHub Actions y GitHub Container Registry |
| Despliegue | Cloudflare Tunnel (provisorio) y Dokploy (definitivo) |

## Arquitectura

```
Navegador ──HTTPS──► frontend (Nginx: SPA + proxy /api) ──► backend (Spring Boot) ──► PostgreSQL
                                                              │
                                                              ├──► Mercado Pago (pagos y reembolsos)
                                                              └──► SMTP (emails)
```

- Una instancia por club (*single-tenant*), tres contenedores y un único puerto publicado.
- Toda la configuración por variables de entorno; las mismas imágenes sirven para cualquier
  entorno.
- La no superposición de reservas se garantiza en la base de datos con una restricción de
  exclusión por rango.

## Cómo se desarrolla

El proyecto sigue **Spec-Driven Development** con [GitHub Spec Kit](https://github.com/github/spec-kit)
y Claude Code. Cada funcionalidad pasa por un checkpoint de decisiones, especificación, plan,
tareas e implementación; se integra en `dev` por pull request y pasa a `main` en cada versión
estable.

| # | Funcionalidad | Estado |
|---|---|---|
| 001 | Fundaciones: contenedores, entornos, CI y configuración inicial | Pendiente |
| 002 | Cuentas y roles | Pendiente |
| 003 | Canchas, horarios y bloqueos | Pendiente |
| 004 | Reservas | Pendiente |
| 005 | Pagos y estadísticas | Pendiente |
| 006 | Publicación y despliegue | Pendiente |

## Documentación

| Documento | Contenido |
|---|---|
| [Constitución](.specify/memory/constitution.md) | Producto, reglas de negocio, principios, arquitectura y stack |
| [Registro de decisiones](docs/decisiones.md) | Las decisiones de diseño, con las alternativas descartadas |
| [Guía paso a paso](docs/guia-paso-a-paso.md) | Cómo desarrollar el proyecto con Spec Kit |
| [Prompts de Spec Kit](docs/prompts-spec-kit.md) | Prompts base para cada funcionalidad |

## Cómo ejecutarlo

Todavía no hay código para ejecutar. Cuando esté lista la funcionalidad `001-fundaciones`, va
a alcanzar con Docker:

```bash
git clone https://github.com/joacogonz32/AppReservaCanchas.git
cd AppReservaCanchas
cp .env.example .env
docker compose up
```
