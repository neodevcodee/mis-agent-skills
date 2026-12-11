# Mis Agent Skills

Repositorio personal de skills compatibles con el formato Agent Skills.

## Skill propio

### `documentacion-sistema`

Organiza documentación final, arquitectura, módulos, guías, desarrollo, planes y especificaciones. Detecta primero las tecnologías reales del proyecto y no obliga a usar una base de datos, proveedor cloud o framework concreto.

## Instalación local

Después de descargar o clonar este repositorio, abrir una terminal dentro de `mis-agent-skills` y ejecutar:

```bash
npx skills add . --skill documentacion-sistema
```

## Instalación desde GitHub

Cuando el repositorio esté publicado en <https://github.com/neodevcodee/mis-agent-skills>, instalar directamente con:

```bash
npx skills add neodevcodee/mis-agent-skills@documentacion-sistema
```

Instalación global:

```bash
npx skills add neodevcodee/mis-agent-skills@documentacion-sistema -g -y
```

Instalar para todos los proyectos del usuario:

```bash
npx skills add . --skill documentacion-sistema -g -y
```

Instalarlo en todos los agentes compatibles detectados:

```bash
npx skills add . --skill documentacion-sistema --agent '*'
```

Comprobar qué skills contiene la copia local sin instalar:

```bash
npx skills add . --list
```

## Repositorios externos utilizados

Estos skills pertenecen a sus autores originales. No se copian dentro de este repositorio; se instalan directamente desde su fuente.

### Ponytail

- Repositorio: <https://github.com/DietrichGebert/ponytail>
- Uso: soluciones mínimas, revisión de cambios, auditoría, deuda técnica y ayuda de Ponytail.

```bash
npx skills add DietrichGebert/ponytail
```

### Fernando Skills

- Repositorio: <https://github.com/Klerith/fernando-skills>
- Uso: creación guiada de especificaciones e implementación de especificaciones aprobadas.

```bash
npx skills add Klerith/fernando-skills@spec
npx skills add Klerith/fernando-skills@spec-impl
```

### Superpowers

- Repositorio: <https://github.com/obra/superpowers>
- Uso: brainstorming, diseño previo y desarrollo dirigido por pruebas.

```bash
npx skills add obra/superpowers
```

### Vercel Skills

- Repositorio: <https://github.com/vercel-labs/skills>
- Uso: búsqueda, instalación y administración de skills.

```bash
npx skills add vercel-labs/skills
```

### Anthropic Skills

- Repositorio: <https://github.com/anthropics/skills>
- Uso: diseño frontend y otras capacidades oficiales de Anthropic.

```bash
npx skills add anthropics/skills
```

### Impeccable

- Repositorio: <https://github.com/pbakaus/impeccable>
- Uso: revisión y mejora detallada de interfaces, UX, accesibilidad y diseño visual.

```bash
npx skills add pbakaus/impeccable
```

### Modern Web Guidance

- Repositorio: <https://github.com/GoogleChrome/modern-web-guidance-src>
- Uso: prácticas actuales de HTML, CSS, JavaScript, accesibilidad, seguridad y rendimiento web.

```bash
npx skills add GoogleChrome/modern-web-guidance-src
```

### API Design Principles

- Repositorio: <https://github.com/wshobson/agents>
- Uso: diseño de APIs REST y GraphQL, contratos y listas de revisión.

```bash
npx skills add wshobson/agents
```

### Laravel Boost

- Repositorio: <https://github.com/laravel/boost>
- Uso: skills oficiales para Laravel, Fortify, Inertia, testing, Tailwind, Wayfinder y Laravel Cloud.

```bash
npx skills add laravel/boost
```

## Compatibilidad

`npx skills` puede instalar en agentes compatibles como Codex, Claude Code, OpenCode, Junie, Kiro, Qwen, Trae, Devin, Command Code y Code Studio. La compatibilidad exacta depende de la versión del agente y del CLI.

## Estructura

```text
mis-agent-skills/
├── README.md
└── skills/
    └── documentacion-sistema/
        └── SKILL.md
```
