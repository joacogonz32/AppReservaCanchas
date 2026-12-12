# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

<!--
  PROJECT RULES (AppReservaCanchas constitution):
  - Write all plan content in Spanish (Principle VIII). Keep the section headings of this
    template unchanged, because the Spec Kit commands rely on them. Code identifiers, file
    paths and technology names stay in English.
  - Use the confirmed stack of constitution §13 and the decisions in docs/decisiones.md.
    Do not introduce other technologies without justifying them in Complexity Tracking.
  - Pin exact versions after checking the latest stable release of each image and
    dependency (PEND-03). Never use `latest`.
-->

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Confirm or refine these values for this feature. They come from
  constitution §13; replace "[versión exacta]" with the pinned version found in research.
-->

**Language/Version**: Java 25 (LTS) [versión exacta]; TypeScript [versión exacta] sobre Node.js LTS [versión exacta]

**Primary Dependencies**: Spring Boot 4 [versión exacta] (Web, Security, Data JPA, Validation, Actuator, Mail), Flyway, springdoc-openapi; React + Vite, Tailwind CSS, shadcn/ui, TanStack Query, React Router [solo lo que use esta funcionalidad]

**Storage**: PostgreSQL [versión exacta] (imagen oficial), migraciones Flyway con SQL plano

**Testing**: JUnit 5 + Testcontainers (PostgreSQL) + JaCoCo (≥ 80 % en servicios); Vitest + Testing Library; Playwright (E2E)

**Target Platform**: Contenedores Docker (Temurin JRE Alpine, nginx-unprivileged Alpine) orquestados con Docker Compose

**Project Type**: Aplicación web (monorepo `backend/` + `frontend/` + `e2e/`), una instancia por club

**Performance Goals**: [específicos de la funcionalidad, o "sin requisitos especiales"]

**Constraints**: Imagen frontend < 50 MB y backend < 250 MB; un solo puerto publicado; configuración solo por variables de entorno; zona horaria del club (RN-31) [agregar los de la funcionalidad]

**Scale/Scope**: Un club por instancia; [canchas, usuarios o volumen esperado para esta funcionalidad]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

<!--
  Mark each gate as ✅ (cumple), N/A (no aplica a esta funcionalidad, con motivo) or ❌
  (incumple: justificar en Complexity Tracking). Use the "Verificación" text of each
  principle in constitution §8.
-->

### Proceso y alcance

| Gate | Estado | Evidencia |
|---|---|---|
| Checkpoint de decisiones hecho antes de especificar (§16.3) y registrado en `docs/decisiones.md` | | |
| La funcionalidad no sale del alcance (§7); no agrega pantallas, servicios ni librerías que no sirvan a un CU de §4 | | |
| No queda ninguna decisión, supuesto o `NEEDS CLARIFICATION` que bloquee esta funcionalidad | | |
| Versiones exactas fijadas (PEND-03) | | |

### Principios

| Principio | Estado | Evidencia |
|---|---|---|
| I. Contenerización primero: `docker compose up` desde un clon limpio deja los servicios *healthy* | | |
| II. Imágenes livianas, reproducibles y seguras: multi-stage, versión exacta, no root, `.dockerignore`, `HEALTHCHECK`, etiquetas OCI, tamaños | | |
| III. Configuración por entorno y portabilidad: variables en `.env.example`, `/api` relativo, un puerto, volumen nombrado, Flyway, logs JSON | | |
| IV. Seguridad: autorización por rol en el backend, validación de entrada, secretos fuera del código, webhooks verificados | | |
| V. Integridad de reservas y pagos: transacciones, bloqueos, restricciones en la base, `NUMERIC`/`BigDecimal`, historial | | |
| VI. Calidad y testing: test por cada RN tocada, Testcontainers, `Clock` inyectable, cobertura ≥ 80 %, lint en CI | | |
| VII. Integración y entrega continua: el CI valida o publica según corresponda | | |
| VIII. Idioma: código en inglés; commits, PR, interfaz, docs y specs en español | | |
| IX. Simplicidad: monolito en capas, interfaces para integraciones externas, sin servicios extra | | |
| X. Producto usable: mobile-first para jugadores, accesibilidad básica, mensajes en español | | |

### Tabla RN → test

<!--
  One row per business rule (RN-xx) touched by this feature. Every rule needs at least one
  automated test, including its edge cases (Principle VI).
-->

| Regla | Test(s) previsto(s) | Tipo (unitario / integración / E2E) |
|---|---|---|
| RN-xx | [clase o escenario de test] | |

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

<!--
  ACTION REQUIRED: This is the project layout from constitution §11. Keep only the parts
  this feature creates or modifies, and expand them with real paths (packages, components,
  migrations).
-->

```text
backend/
├── src/main/java/[base-package]/
│   ├── config/
│   ├── [module]/            # controller / service / repository por módulo de dominio
│   └── shared/
├── src/main/resources/
│   ├── application.yml
│   └── db/migration/        # Flyway: V<n>__<descripcion>.sql
├── src/test/java/[base-package]/
├── pom.xml
├── Dockerfile
└── .dockerignore

frontend/
├── src/
│   ├── api/                 # cliente generado desde el OpenAPI
│   ├── components/
│   ├── features/
│   ├── pages/
│   └── lib/
├── nginx.conf
├── Dockerfile
└── .dockerignore

e2e/                         # Playwright

compose.yaml
compose.dev.yaml
.env.example
.github/workflows/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., servicio adicional en Compose] | [current need] | [why the existing services are insufficient] |
| [e.g., librería fuera de §13] | [specific problem] | [why the standard stack is insufficient] |
