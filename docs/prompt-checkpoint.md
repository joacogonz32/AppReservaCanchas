# Prompt: checkpoint de decisiones

Se usa **antes de especificar cada funcionalidad** (constitución §16.3). Sirve para confirmar
las decisiones que la afectan y resolver las nuevas que aparezcan.

**Cómo usarlo:** abrí una sesión nueva de Claude Code en la carpeta del proyecto y pegá el bloque
de abajo, reemplazando `<NNN-nombre>` por la funcionalidad (por ejemplo `001-fundaciones`).

**Durante el checkpoint** podés responder con la letra de la opción, con "dale" (acepto tu
recomendación), "explicame más" o "dejalo para el clarify".

````text
## Checkpoint de decisiones: <NNN-nombre>

Vamos a empezar la funcionalidad <NNN-nombre> de AppReservaCanchas. Antes de /speckit-specify
quiero un checkpoint de decisiones.

1. Leé `.specify/memory/constitution.md` (en especial §4, §6, §7, §13, §14, §15 y §16) y
   `docs/decisiones.md`. Si ya hay funcionalidades terminadas, mirá también sus specs y planes
   en `specs/`.

2. **Decisiones a confirmar.** Listá, en una tabla, las decisiones (D-xx), reglas (RN-xx),
   supuestos (S-xx) y pendientes (PEND-xx) que afectan a esta funcionalidad, cada una en una
   línea. Preguntame si las confirmo todas o cuáles quiero cambiar.

3. **Decisiones nuevas.** Analizá los casos de uso de esta funcionalidad y buscá:
   - casos límite que la constitución no resuelve;
   - inconsistencias entre reglas, decisiones o funcionalidades anteriores;
   - detalles de comportamiento o de interfaz que la spec va a necesitar y nadie decidió;
   - decisiones técnicas propias de esta funcionalidad (estructura, librerías puntuales,
     convenciones) que convenga fijar antes del plan.
   Planteá cada una como pregunta, de a 4 por mensaje como máximo, con:
   - contexto en 1 o 2 líneas, con un ejemplo concreto;
   - de 2 a 4 opciones con letra, cada una con ventaja y desventaja;
   - tu recomendación y por qué (pensando en producto real, portafolio, la constitución y la
     simplicidad).
   Si no encontrás decisiones nuevas, decilo.

4. **Reglas:**
   - No decidas por mí; lo que no conteste queda pendiente para `/speckit-clarify`.
   - Si propongo algo fuera del alcance (§7), avisame que requiere enmienda.
   - No escribas código.

5. **Cierre.** Cuando terminemos:
   - Actualizá `docs/decisiones.md`: marcá como `CAMBIADA` lo que cambió (indicando por qué
     decisión se reemplaza) y agregá las nuevas en "Decisiones agregadas en checkpoints" con el
     siguiente número libre, la funcionalidad, la fecha y el estado.
   - Si algo cambia la constitución, dame el prompt exacto para `/speckit-constitution` (enmienda
     MINOR, actualizando el Sync Impact Report) y no sigas hasta que lo ejecute.
   - Dame el prompt de `/speckit-specify` para esta funcionalidad, ajustado a lo decidido (sin
     tecnologías), tomando como base el de `docs/prompts-spec-kit.md`.
````
