# ai-context

Base de conocimiento personal para trabajar con agentes de IA (Claude Code, Cursor)
en todos mis proyectos. Reglas globales, skills propias y skills externas, todo
versionado en un sitio y enlazado a cada repo por symlink.

## Estructura

```
ai-context/
  CLAUDE.md                 reglas globales, se cargan siempre
  .agents/skills/            fuente real de todas las skills
    hexagonal-architecture/  propia
    new-feature/              propia
    caveman/                  externa
    find-skills/               externa
    ponytail/                  externa
    skill-creator/              externa
    verification-before-completion/  externa
  .claude/skills/             symlinks hacia .agents/skills/, para que Cursor las vea
  skills-lock.json            lock de versiones de las skills externas
```

## Cómo se conecta a un proyecto

`CLAUDE.md` y las skills no se activan solos en otro repo — hay que enlazarlos.
Desde la raíz del proyecto:

```bash
ln -s ~/development/ai-context/CLAUDE.md CLAUDE-global.md
ln -s ~/development/ai-context/.claude/skills .claude/skills-shared
```

Y en el `CLAUDE.md` propio del proyecto, referenciar:
```markdown
Ver también reglas globales en `CLAUDE-global.md`.
```

## Skills propias

| Skill | Qué hace |
|---|---|
| `hexagonal-architecture` | Aplica domain/application/infrastructure/ui al crear o revisar features en React/Next.js/React Native |
| `new-feature` | Scaffolding completo de una feature siguiendo el orden de capas. `model: claude-haiku-4-5` en frontmatter (tarea mecánica, más barata) |

Se editan directamente en `.agents/skills/<nombre>/SKILL.md`. Cualquier cambio se
refleja al instante en todos los proyectos enlazados, sin tocar nada más.

## Skills externas (instaladas vía `npx skills`)

| Skill | Autor | Para qué |
|---|---|---|
| `find-skills` | vercel-labs | Descubre e instala skills nuevas cuando hacen falta |
| `skill-creator` | anthropics | Guía oficial para crear skills bien formadas |
| `verification-before-completion` | obra (Superpowers) | Exige evidencia real antes de decir "hecho" o "tests pasan" |
| `ponytail` | dietrichgebert | Aplica YAGNI: evita clases, wrappers y dependencias de más |
| `caveman` | juliusbrussee | Comunicación comprimida, menos tokens de salida |

### Reinstalar en una máquina nueva

```bash
npx skills add https://github.com/vercel-labs/skills --skill find-skills
npx skills add https://github.com/anthropics/skills --skill skill-creator
npx skills add https://github.com/obra/superpowers --skill verification-before-completion
npx skills add https://github.com/dietrichgebert/ponytail --skill ponytail
npx skills add https://github.com/juliusbrussee/caveman --skill caveman
```

En cada instalación: agente **Cursor**, scope **Project** (nunca Global — si no,
se instala fuera de este repo y se pierde el versionado).

Tras instalar, sincronizar el symlink correspondiente en `.claude/skills/` si el
instalador no lo crea automáticamente:

```bash
ln -s ~/development/ai-context/.agents/skills/<skill> .claude/skills/<skill>
```

## Marketplace oficial (vía `/plugin`, no vive en este repo)

Instalado globalmente en Claude Code, no versionado aquí:

```
/plugin marketplace add anthropics/skills
/plugin install frontend-design@anthropic-agent-skills
/plugin install webapp-testing@anthropic-agent-skills
```

## Principios de este repo

- No se instala una skill "por si acaso". Cada una resuelve una necesidad
  probada, ver `CLAUDE.md` global.
- Skills propias > skills externas cuando el conocimiento es específico de mi
  stack (arquitectura hexagonal, convenciones propias). Externas solo para lo
  genérico ya resuelto por la comunidad.
- Antes de instalar una skill nueva de un autor desconocido: revisar el
  `SKILL.md`, no asumir. Las skills corren con permisos completos del agente.
- Máximo una skill por necesidad real, no coleccionar.

## Proyectos enlazados

- `template-web`
- (añadir aquí cada proyecto nuevo que se enlace)