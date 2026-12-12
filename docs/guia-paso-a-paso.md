# Guía paso a paso: AppReservaCanchas con Spec Kit

Recorrido completo para desarrollar AppReservaCanchas con Spec-Driven Development, desde
cualquier computadora y sin depender de un chat anterior.

| Archivo | Para qué sirve |
|---|---|
| `.specify/memory/constitution.md` | La constitución: producto, reglas, principios, stack y proceso. Es la fuente de verdad. |
| `docs/decisiones.md` | Registro de las 80 decisiones de diseño (qué se eligió y qué se descartó). |
| `docs/prompt-checkpoint.md` | Prompt del checkpoint de decisiones que se hace antes de cada funcionalidad. |
| `docs/prompts-spec-kit.md` | Prompts base de `/speckit-specify` y `/speckit-plan` para cada funcionalidad. |
| `docs/contexto-chat.md` | Texto para pegar al empezar cualquier chat nuevo con una IA. |
| `docs/guia-paso-a-paso.md` | Esta guía. |

## Resumen

| Paso | Qué hacés | Resultado |
|---|---|---|
| 1 | Instalás las herramientas | Git, Docker, JDK, Node, uv, Spec Kit y Claude Code |
| 2 | Sincronizás las plantillas de Spec Kit con la constitución | Spec Kit listo (ya está inicializado en el repo) |
| 3 | Clonás el repositorio (ya está creado y configurado en GitHub) | Proyecto en tu máquina |
| 4 | Preparás las cuentas externas | Mercado Pago (pruebas) y Cloudflare |
| 5 | Desarrollás las 6 funcionalidades | Cada una con checkpoint, spec, plan, tareas e implementación |
| 6 | Desplegás en el entorno provisorio | App pública por HTTPS con Cloudflare Tunnel |
| 7 | Migrás a Dokploy cuando tengas el VPS | Despliegue definitivo |
| 8 | Publicás la versión 1.0.0 | Imágenes en GHCR y lista final revisada |

Marcá el avance en "Estado de avance" de `docs/contexto-chat.md`.

---

## Paso 1: herramientas

| Herramienta | Para qué | Verificación |
|---|---|---|
| Git | Control de versiones | `git --version` |
| Docker Desktop (WSL 2 en Windows) | Contenedores | `docker compose version` |
| JDK 25 (Temurin) | Correr el backend localmente en desarrollo | `java -version` |
| Node.js LTS | Correr el frontend localmente en desarrollo | `node -v` |
| uv | Instalar la CLI de Spec Kit | `uv --version` |
| Spec Kit (`specify`) | Flujo SDD | `specify check` |
| Claude Code | Ejecutar los comandos `/speckit-*` | `claude --version` |
| GitHub CLI | Crear el repo y los PR | `gh --version` |

> Para **ejecutar** el sistema completo alcanza con Docker (principio I). JDK y Node hacen falta
> solo para **desarrollar** con recarga en caliente (decisión D-43).

En Windows (PowerShell):

```powershell
winget install --id Git.Git -e
winget install --id Docker.DockerDesktop -e
winget install --id EclipseAdoptium.Temurin.25.JDK -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id astral-sh.uv -e
winget install --id GitHub.cli -e
```

Si algún identificador de `winget` no existe, buscalo con `winget search <nombre>`. Para Claude
Code seguí la instalación oficial: https://docs.claude.com/en/docs/claude-code

Después, en una terminal nueva:

```powershell
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
specify check
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email"
git config --global core.autocrlf input
```

## Paso 2: Spec Kit

Spec Kit **ya está inicializado y versionado en el repo** (Spec Kit 0.12, integración Claude
Code con scripts de PowerShell). Lo generó este comando, que no hace falta repetir:

```powershell
specify init --here --integration claude --script ps --force
```

- Los comandos se instalaron como *skills* en `.claude/skills/` y se invocan con guion:
  `/speckit-constitution`, `/speckit-specify`, `/speckit-clarify`, `/speckit-plan`,
  `/speckit-tasks`, `/speckit-analyze`, `/speckit-checklist`, `/speckit-implement`.
- Si algún día lo reinstalás, hacé antes una copia de `.specify/memory/constitution.md`:
  `specify init` puede reemplazarla por su plantilla vacía.

**Plantillas sincronizadas (hecho el 2026-12-11).** Las plantillas de `.specify/templates/` ya
están alineadas con la constitución. Si alguna vez reinstalás Spec Kit o cambia la constitución
de forma importante, se vuelven a sincronizar con este prompt:

````text
/speckit-constitution La constitución en .specify/memory/constitution.md ya está completa. No cambies su contenido ni su versión. Solo alineá las plantillas de .specify/templates/ (plan, spec y tasks) con ella: el Constitution Check del plan tiene que verificar la "Verificación" de cada principio I a X, el alcance de la sección 7, la tabla "RN → test" y que el checkpoint de decisiones (sección 16.3) se haya hecho. Informá qué plantillas cambiaste.
````

Revisá el diff con `git diff`: si tocó la constitución, descartá ese cambio
(`git restore .specify/memory/constitution.md`). Hacé ese cambio en una rama que salga de
`dev`, como todo lo demás.

## Paso 3: repositorio y ramas

El repositorio público es https://github.com/joacogonz32/AppReservaCanchas y ya tiene la
descripción, los topics y el borrado automático de ramas mergeadas. Trabaja con dos ramas
(constitución §16.4, decisiones D-81 a D-84):

| Rama | Para qué | Cómo entra el código |
|---|---|---|
| `main` | Versión estable, rama por defecto, publica imágenes y tags | Solo por PR desde `dev` con **merge commit**; no admite push directo |
| `dev` | Integración del desarrollo | PR con **squash** desde una rama de funcionalidad, o push directo para cambios chicos |

```
NNN-funcionalidad ──PR squash──► dev ──PR merge commit──► main ──tag vX.Y.Z
```

En otra computadora:

```powershell
gh auth login
gh repo clone joacogonz32/AppReservaCanchas
cd AppReservaCanchas
git checkout dev
```

Los commits y los PR van en **español latinoamericano**, con el tipo de Conventional Commits en
inglés: `feat: agrega la grilla del día`, `fix: corrige el cálculo del último turno`,
`docs: actualiza la guía`, `chore: …`, `test: …`, `ci: …`.

Para que tu email personal no aparezca en los commits públicos, configurá en el repo el email
*noreply* de GitHub (lo ves en GitHub → Settings → Emails):

```powershell
git config user.name "Joaquin"
git config user.email "<id>+joacogonz32@users.noreply.github.com"
```

Cuando exista el CI (funcionalidad 001), sumá al ruleset `protect-main` la regla "Require
status checks to pass" con el workflow de CI.

## Paso 4: cuentas externas

1. **Mercado Pago Developers** (https://www.mercadopago.com.ar/developers): creá una aplicación
   de Checkout Pro, obtené las **credenciales de prueba** y creá **usuarios de prueba** (vendedor
   y comprador). Configurá la clave secreta de webhooks. Estos valores van en tu `.env`
   (`MP_ACCESS_TOKEN`, `MP_WEBHOOK_SECRET`), nunca en el repo.
2. **Cloudflare**: para desarrollo alcanza un túnel rápido de `cloudflared`, sin cuenta (la URL
   cambia en cada arranque). Para el despliegue provisorio conviene una cuenta gratuita con un
   túnel con nombre y URL estable (`TUNNEL_TOKEN`).
3. **SMTP**: en desarrollo usás Mailpit (incluido en `compose.dev.yaml`). Para el despliegue,
   cualquier proveedor SMTP (por ejemplo, el plan gratuito de Brevo).

Lo vas a necesitar recién en la funcionalidad 005; podés hacerlo antes para adelantar.

## Paso 5: desarrollar cada funcionalidad

Orden (constitución §16.1): `001-fundaciones` → `002-cuentas-y-roles` →
`003-canchas-horarios-y-bloqueos` → `004-reservas` → `005-pagos-y-estadisticas` →
`006-publicacion-y-despliegue`.

Usá **una sesión nueva de Claude Code por funcionalidad**.

### 5.1 Ciclo

1. **Checkpoint de decisiones.** Pegá el prompt de `docs/prompt-checkpoint.md` con el nombre de
   la funcionalidad. El asistente:
   - te muestra las decisiones que afectan a esa funcionalidad para que las confirmes o cambies;
   - te pregunta por casos límite e inconsistencias nuevas, con opciones y recomendación;
   - actualiza `docs/decisiones.md`;
   - si algo cambia la constitución, te da el prompt de `/speckit-constitution` (ejecutalo antes
     de seguir);
   - te da el prompt de `/speckit-specify` ajustado.

2. **Especificar:** primero poné `dev` al día (`git checkout dev; git pull`), porque Spec Kit
   crea la rama de la funcionalidad desde la rama actual. Después `/speckit-specify <prompt>`
   (crea la rama `NNN-nombre` y `spec.md`). Revisá que no nombre tecnologías.

3. **Aclarar:** `/speckit-clarify`. Respondé lo que pregunte; acá también se confirman los
   supuestos S-xx de la constitución que toquen esta funcionalidad. Si surge algo que cambia una
   decisión, registralo en `docs/decisiones.md`.

4. **Planificar:** `/speckit-plan <agregado común + agregado específico>` (los dos están en
   `docs/prompts-spec-kit.md`). Revisá:
   - que el Constitution Check pase;
   - que no quede ningún `NEEDS CLARIFICATION`;
   - que las versiones estén fijadas con número exacto;
   - que esté la tabla "RN → test".

5. **Checklist** (opcional): `/speckit-checklist`.

6. **Tareas:** `/speckit-tasks`. Revisá que haya tests para cada RN de la funcionalidad.

7. **Analizar:** `/speckit-analyze`. Corregí las inconsistencias antes de implementar.

8. **Implementar:** `/speckit-implement`. Pedile que avance por fases y revisá entre fases.

9. **Verificar a mano:**
   ```powershell
   docker compose down -v
   docker compose up --build -d
   docker compose ps
   ```
   Los servicios tienen que llegar a *healthy*. Seguí el `quickstart.md` de la funcionalidad. En
   desarrollo: `docker compose -f compose.dev.yaml up -d` y backend y frontend desde el IDE.

10. **Integrar en `dev`:**
    ```powershell
    git add .
    git commit -m "feat: <resumen en español>"
    git push -u origin <rama>
    gh pr create --base dev --fill
    ```
    Esperá el CI en verde, hacé *squash merge* y volvé a `dev` (`git checkout dev; git pull`).

11. **Pasar a `main`** cuando la funcionalidad esté cerrada y estable:
    ```powershell
    gh pr create --base main --head dev --title "release: <resumen en español>" --body "<qué incluye>"
    ```
    Mergealo con **merge commit** (es el único método permitido en `main`).

12. Actualizá "Estado de avance" en `docs/contexto-chat.md`.

## Paso 6: despliegue provisorio (Compose + Cloudflare Tunnel)

Lo define en detalle la funcionalidad 006. En resumen:

1. En la máquina donde va a correr (puede ser tu PC), cloná el repo y creá el `.env` con
   valores reales (`PUBLIC_BASE_URL` = la URL del túnel, credenciales de Mercado Pago, SMTP).
2. `docker compose --profile tunnel up -d` usando las imágenes publicadas en GHCR.
3. Configurá en Mercado Pago la URL de notificaciones `https://<tu-url>/api/payments/webhook`.
4. Probá el flujo completo con un usuario comprador de prueba.

> Mientras la PC esté apagada, la app no está disponible: es solo provisorio.

## Paso 7: Dokploy en el VPS de la institución (cuando haya permiso)

1. Confirmá el acceso y anotá la decisión en `docs/decisiones.md` (D-47 pasa a `CONFIRMADA`).
2. Enmendá la constitución (`/speckit-constitution`: PEND-02 resuelto, MINOR).
3. En Dokploy: creá un proyecto de tipo Compose apuntando al repo (o a `compose.yaml`), cargá las
   variables de entorno, configurá el dominio con HTTPS y el redespliegue cuando haya imágenes
   nuevas.
4. Actualizá `PUBLIC_BASE_URL` y la URL de webhooks en Mercado Pago.

## Paso 8: versión 1.0.0

1. Elegí el nombre definitivo (PEND-01), registralo y enmendá la constitución.
2. Pasá `dev` a `main` por PR con merge commit y, con todo en `main`:
   ```powershell
   git checkout main; git pull
   git tag v1.0.0
   git push origin v1.0.0
   ```
3. Verificá en GHCR las etiquetas `1.0.0`, `1.0` y `sha-<commit>`.
4. Lista final:
   - [ ] `docker compose up` funciona desde un clon limpio con solo Docker.
   - [ ] Imágenes multi-stage, no root, versiones exactas, healthchecks, etiquetas OCI, tamaños
         dentro del objetivo y documentados.
   - [ ] Un solo puerto publicado; datos en volumen nombrado; sin secretos en el repo.
   - [ ] CI en verde: lint, tests, cobertura ≥ 80 % y E2E.
   - [ ] Flujo real de pago probado en sandbox: pagar, cancelar con reembolso, pago tardío.
   - [ ] Despliegue accesible por HTTPS.
   - [ ] README completo; `docs/decisiones.md` y `specs/` al día.

## Problemas frecuentes

| Problema | Solución |
|---|---|
| `specify` no se reconoce | Abrí una terminal nueva; si sigue, `uv tool update-shell` |
| No aparecen los comandos `/speckit-*` | Abrí Claude Code desde la carpeta del proyecto y revisá que exista `.claude/skills/` |
| `specify init` pisó la constitución | Restaurala desde la copia del paso 2 |
| Error `\r` o "not found" en scripts del contenedor | Finales de línea CRLF: revisá `.gitattributes` y `core.autocrlf input` |
| Mercado Pago no notifica en desarrollo | El túnel de `cloudflared` cambió de URL: actualizá `PUBLIC_BASE_URL` y reiniciá el backend |
| Los emails no llegan en desarrollo | Abrí la interfaz de Mailpit (puerto del `compose.dev.yaml`) |
| El asistente propone algo fuera de alcance | Recordale la sección 7; si lo querés, primero enmendá la constitución |
| Perdiste el hilo | Sesión nueva y pegá `docs/contexto-chat.md` |
