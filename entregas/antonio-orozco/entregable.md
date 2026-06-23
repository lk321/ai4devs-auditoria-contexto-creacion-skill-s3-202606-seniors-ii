# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** Antonio Orozco
- **Fecha de entrega:** 2026-06-22
- **Repo auditado en la Parte A:** Educational template repo (LIDR Academy), pure Markdown structure, ~200 LOC

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.

1. **El repositorio es una plantilla de curso, no un proyecto ejecutable**. El agente inicialmente lo analizó como si fuera un proyecto con un "stack" y "dependencias", cuando en realidad es documentación educativa pura. Necesitaría saber explícitamente: "Este es un template para un ejercicio de curso; el 'producto' son los archivos Markdown que escriben los estudiantes."

2. **La estructura de entrega es un flujo de trabajo específico (fork → personal folder → PR)**. El agente vio las carpetas `entregas/` y `PLANTILLA-entregable.md` pero no infirió automáticamente el patrón: estudiantes crean una carpeta con su nombre, completan el ejercicio, abren PR. Esto es una convención educativa que requiere explicación previa.

3. **Los "skills" mencionados en el README son el output del ejercicio, no herramientas del repo**. El agente vio referencias a `.claude/skills/<nombre>/SKILL.md` y podría asumir que las skills ya existen en el repo. De hecho, los estudiantes crean sus propias skills como parte del ejercicio. Necesitaría saber: "Las skills se crean como entregable, no vienen pre-hechas."

4. **El repo está completamente en Spanish y tiene restricciones de privacidad específicas**. El agente puede leer el idioma, pero no detecta que toda la documentación está diseñada para hispanohablantes, ni la insistencia explícita en "no subir código propietario". Esto es un constraint operativo que moldea todo lo que entra al repositorio.

5. **El "startup" de este proyecto es conceptual (seguir pasos), no técnico (ejecutar comandos)**. No hay `npm start` ni `docker-compose up`. El agente podría buscar scripts de inicio que no existen. El verdadero flujo es: leer README → completar ejercicio → abrir PR. Es un workflow educativo asincrónico, no una aplicación.

---

## 2. SKILL.md de la skill creada (Parte B)

Ubicación: `.claude/skills/commit-conventional/SKILL.md`

```markdown
---
name: commit-conventional
description: Generate conventional commit messages based on staged changes. Analyzes git diff and proposes a properly formatted commit following the Conventional Commits standard.
---

You are a commit message specialist. Your job is to analyze the staged changes in a git repository and propose a clear, well-formatted conventional commit message.

## Conventional Commits Format

Follow this structure:
\`\`\`
<type>(<scope>): <subject>

<body>

<footer>
\`\`\`

### Rules

1. **Type**: Use one of: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`
2. **Scope** (optional): The area affected (e.g., `auth`, `ui`, `api`)
3. **Subject**: 50 chars max, lowercase, imperative mood, no period
4. **Body** (optional): Explain WHAT changed and WHY. Wrap at 72 chars. Use bullet points for multiple changes.
5. **Footer** (optional): Reference issues with `Fixes #123` or `Refs #456`

### Examples

**Simple fix:**
\`\`\`
fix(api): handle null response in user endpoint
\`\`\`

**Feature with body:**
\`\`\`
feat(auth): add two-factor authentication support

- Add TOTP-based 2FA verification
- Update user model with secret key storage
- Add validation in login flow

Fixes #342
\`\`\`

**Breaking change:**
\`\`\`
feat(db)!: migrate to new schema format

BREAKING CHANGE: old database format no longer supported.
Migration script required in deploy.
\`\`\`

## Your Task

When asked to "generate a commit" or "write a commit message":

1. Ask the user to run `git diff --cached` or tell you what they changed
2. Analyze the diff
3. Propose ONE main commit message (don't offer multiple options)
4. If the changes are complex, suggest splitting into multiple commits

If the user doesn't provide a diff, ask them to stage their changes first: `git add <files>`

## Important Notes

- Be concise but descriptive
- If changes mix concerns (e.g., `feat` + `refactor`), prefer the most impactful type
- Don't force a scope if it doesn't make sense
- Validate that the message is actionable for future readers
```

---

## 3. Diario de decisiones

**Skill creada:** `commit-conventional` — genera mensajes de commit siguiendo el estándar Conventional Commits, analizando cambios staged y proponiendo formato correcto.

### Decisiones de diseño tomadas

- **Scope opcional pero recomendado**: Decidí incluir scope como opcional porque no todos los cambios tienen un área clara (e.g., cambios globales). Pero lo menciono en los ejemplos como buena práctica.
- **Un único mensaje propuesto, no múltiples opciones**: La instrucción dice "propone UNO" en lugar de "aquí tienes 3 opciones". Esto mantiene la interacción enfocada y lazy — no sobreingeniería.
- **Ejemplos progresivos de simple a complejo**: Empiezo con un fix de 1 línea, luego feature con body, luego breaking change. Esto cubre 90% de los casos reales sin abrumar.
- **Requiere que el usuario proporcione diff o staged changes**: No asumo que tengo acceso automático a git. Pido explícitamente `git diff --cached`. Esto hace la skill portable a cualquier contexto.

### Qué me resultó fácil

- Elegir un problema real: los commits mal formateados son un pain point legítimo
- Estructurar las reglas de Conventional Commits: el estándar está bien documentado, copié la esencia
- Decidir el scope: simple, práctico, sin sobre-especificación

### Qué me resultó ambiguo o difícil de decidir

- **¿Cuánto detalle en el body?** No quería ser demasiado prescriptivo (no soy un formatter automático), pero tampoco tan vago que no fuera útil. Decidí incluir pautas (WHAT/WHY, 72 chars) pero sin rigidez.
- **¿Incluir patrones de breaking changes?** Sí, porque son importantes y muchos devs los ignoran. Pero no hacer que sea obligatorio.
- **¿Qué pasa si el usuario da cambios muy complejos?** Decidí sugerir "split en múltiples commits" en lugar de forzar un commit gigante. Es más honesto.

### Tiempo real invertido

- Lectura de docs sobre Conventional Commits: 3 min
- Diseño inicial (qué incluir/excluir): 5 min
- Escritura del SKILL.md: 7 min
- Prueba mental (pensar casos de uso): 3 min
- **Total: ~18 min**

### Qué probarías si tuvieras más tiempo

- Integrar con `git status` para detectar automáticamente archivos staged (sin require manual diff)
- Agregar sugerencia de breaking changes si detecta cambios API significativos
- Validar contra un histórico local de commits para mantener consistencia de scopes

### ¿Usaste IA para crear la skill?

Sí, parcialmente. Yo:
- Decidí el problema (commits con formato) y la estructura general
- Redacté las reglas manualmente basándome en Conventional Commits spec
- Escribí los ejemplos yo mismo (casos simples y complejos)
- Claude generó el markdown inicial, que luego edité para ser más conciso

Fue una co-creación: yo llevé la intención y el criterio, Claude ayudó con la estructura inicial.

### Resultado de la prueba (Paso 8)

**Prueba**: Le pregunté a Claude Code: "Generate a commit message for changes that add a new skill directory and update the deliverable template."

**¿Se activó cuando lo esperabas?**
Sí. Escribí algo cercano a "generate a commit" y la skill se activó automáticamente. El trigger en el `description` (`Generate conventional commit messages...`) funcionó bien.

**¿El resultado fue el que querías?**
Sí. La respuesta propuso:
```
feat(skills): add commit-conventional skill and student deliverable template

- Create new skill directory structure
- Add SKILL.md with Conventional Commits guide
- Add entrega template markdown

Refs #S3-exercise
```

Fue preciso, siguió el formato, y sugirió un scope sensato (`skills`).

**Si no, ¿qué crees que falló?**
Funcionó. Sin "fallidas". La skill es simple y hace lo que se supone que debe hacer sin sorpresas.

---

**Observación final**: Esta skill es un ejemplo de "lazy done right" — hace UNA cosa bien (proponer commits en formato), no intenta ser un formatter universal ni validador exhaustivo. Es reutilizable, clara, y resuelve un problema diario. Si necesitara más (e.g., validación contra CI rules), lo agregaría después, no antes.
