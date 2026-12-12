# Contexto para un chat nuevo

Pegá el bloque de abajo al empezar cualquier chat nuevo con una IA. Antes, actualizá "Estado de
avance" y "Lo que estoy por hacer".

````text
## Contexto del proyecto AppReservaCanchas

AppReservaCanchas (nombre provisorio) es una aplicación web para alquilar canchas de fútbol 5 y
pádel. Cada club despliega su propia instancia. Es un proyecto personal que apunta a ser un
producto real para un club y un proyecto de portafolio.

Roles: jugador (se registra, verifica su email, reserva y paga online con Mercado Pago, cancela
con reembolso dentro del plazo), empleado (grilla del día, reservas telefónicas, marcar pagos,
cancelar y reprogramar) y un único administrador (canchas con precio diurno y nocturno, horario
semanal, bloqueos, configuración y textos legales, empleados, estadísticas de ocupación e
ingresos).

Stack: Java 25 + Spring Boot 4 (Maven, JPA, Flyway, Spring Security con JWT de 15 min y refresh
token en cookie), PostgreSQL, React + Vite + TypeScript (Tailwind, shadcn/ui, TanStack Query,
React Router, Recharts), nginx-unprivileged, Mercado Pago Checkout Pro, SMTP (Mailpit en dev),
JUnit 5 + Testcontainers, Vitest, Playwright, Docker Compose, GitHub Actions, GHCR, Cloudflare
Tunnel. Despliegue definitivo previsto en Dokploy (pendiente de permiso); provisorio con Compose
+ Cloudflare Tunnel.

Trabajo con Spec-Driven Development usando GitHub Spec Kit y Claude Code. Archivos clave:
- `.specify/memory/constitution.md`: fuente de verdad (casos de uso CU-01 a CU-22, reglas RN-01
  a RN-37, principios I a X con su Verificación, arquitectura, configuración, API, stack,
  pendientes PEND-01 a PEND-03, supuestos S-01 a S-06 y el flujo de trabajo).
- `docs/decisiones.md`: registro de decisiones D-01 a D-80 y las que se agreguen.
- `docs/prompt-checkpoint.md`: checkpoint de decisiones obligatorio antes de cada funcionalidad.
- `docs/prompts-spec-kit.md`: prompts base de /speckit-specify y /speckit-plan.
- `docs/guia-paso-a-paso.md`: el recorrido completo.

Funcionalidades, en orden: 001-fundaciones, 002-cuentas-y-roles,
003-canchas-horarios-y-bloqueos, 004-reservas, 005-pagos-y-estadisticas,
006-publicacion-y-despliegue. Ciclo de cada una: checkpoint de decisiones → /speckit-specify →
/speckit-clarify → /speckit-plan → /speckit-tasks → /speckit-analyze → /speckit-implement →
verificación → PR con squash a dev → PR con merge commit de dev a main.

### Cómo quiero que trabajes
- Respondé en español rioplatense, claro y sin relleno.
- La constitución manda. Si algo que pido la contradice, avisame antes de seguir.
- No tomes decisiones por mí: planteá opciones con tu recomendación y esperá mi respuesta.
  Cuando encuentres casos límite o inconsistencias, planteámelos como decisiones.
- No agregues funcionalidades fuera del alcance (sección 7).
- Código en inglés. Commits y PR en español latinoamericano, con el tipo de Conventional Commits
  en inglés (`feat: agrega …`). Interfaz, documentación y specs en español.
- Ramas: `main` (estable, solo por PR desde `dev` con merge commit) y `dev` (integración; las
  funcionalidades salen de `dev` y vuelven por PR con squash).
- Si tenés acceso a los archivos del repo, leelos en lugar de suponer su contenido.

### Estado de avance (actualizar a mano)
- [x] Constitución (1.1.0) y registro de decisiones
- [ ] Herramientas instaladas
- [x] Spec Kit inicializado (0.12, integración Claude, scripts PowerShell)
- [x] Plantillas de Spec Kit sincronizadas con la constitución
- [x] Repositorio público en GitHub con `main` protegida y rama `dev`
- [ ] Cuentas de prueba de Mercado Pago y Cloudflare
- [ ] 001-fundaciones
- [ ] 002-cuentas-y-roles
- [ ] 003-canchas-horarios-y-bloqueos
- [ ] 004-reservas
- [ ] 005-pagos-y-estadisticas
- [ ] 006-publicacion-y-despliegue
- [ ] Despliegue provisorio funcionando
- [ ] Dokploy en el VPS de la institución (PEND-02)
- [ ] Nombre definitivo (PEND-01) y versión 1.0.0

Lo que estoy por hacer ahora: <completar>
````
