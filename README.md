# usabilidad-practica

[![skills.sh](https://skills.sh/b/oddradiocircle/usabilidad-practica)](https://www.skills.sh/oddradiocircle/usabilidad-practica) [![Release](https://img.shields.io/github/v/release/oddradiocircle/usabilidad-practica?label=release)](https://github.com/oddradiocircle/usabilidad-practica/releases) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Cuatro skills independientes para que un agente de IA ayude a hacer productos que la gente entiende y usa.** Cada uno responde una pregunta distinta, en un momento distinto del producto.

| Momento | Pregunta | Skill |
| :--- | :--- | :--- |
| Antes de diseñar | ¿Qué espera encontrar la gente? | [`convenciones-ux`](skills/convenciones-ux/SKILL.md) |
| Ya hay un borrador | ¿Qué falla a simple vista? | [`revision-heuristica`](skills/revision-heuristica/SKILL.md) |
| Alguien ya puede usarlo | ¿Lo logra sin ayuda? | [`pruebas-con-usuarios`](skills/pruebas-con-usuarios/SKILL.md) |
| Hay que esperar una respuesta | ¿La espera estorba? | [`tiempos-de-respuesta`](skills/tiempos-de-respuesta/SKILL.md) |

## Instalación

Necesitas [Node.js](https://nodejs.org). En la carpeta de tu proyecto, corre:

```bash
npx skills add oddradiocircle/usabilidad-practica
```

El instalador te pregunta cuáles quieres y para qué agente. Cada skill trae sus propias referencias: puedes instalar uno solo.

| Quiero... | Comando |
| :--- | :--- |
| Instalar uno solo | `npx skills add oddradiocircle/usabilidad-practica --skill revision-heuristica` |
| Instalar los cuatro | `npx skills add oddradiocircle/usabilidad-practica --skill '*'` |
| Tenerlos en todos mis proyectos | Agrega `-g` a cualquiera de los anteriores |
| Ver la lista sin instalar | `npx skills add oddradiocircle/usabilidad-practica --list` |
| Actualizarlos | `npx skills update` |
| Quitar uno | `npx skills remove revision-heuristica` |

El instalador admite Claude Code, Cursor, Codex, Gemini CLI y otros agentes. Estos skills solo se han probado en Claude Code.

### Con un prompt

Copia y pega esto en tu agente:

```text
Ejecuta `npx skills add oddradiocircle/usabilidad-practica --list`, dime cuál de los cuatro skills sirve para lo que estamos haciendo y, si estoy de acuerdo, instálalo y sigue sus instrucciones.
```

<details>
<summary>Sin terminal: copia manual</summary>

Cada skill es una carpeta. Descarga el repositorio y copia la que necesites, por ejemplo `skills/revision-heuristica`, a la carpeta de skills de tu agente. En Claude Code:

| Sistema | Para todos tus proyectos | Para un proyecto |
| :--- | :--- | :--- |
| macOS / Linux | `~/.claude/skills/` | `<proyecto>/.claude/skills/` |
| Windows | `%USERPROFILE%\.claude\skills\` | `<proyecto>\.claude\skills\` |

Si la carpeta no existía al abrir el agente, reinícialo.

</details>

## Cómo se usan

Di qué necesitas, con tus palabras. El agente escoge el skill:

- «Vamos a diseñar el registro de una app de domicilios. ¿Qué espera la gente?» → `convenciones-ux`
- «La gente se pierde en este flujo de pago. ¿Qué está fallando?» → `revision-heuristica`
- «Prepárame una prueba con cinco dueños de tienda.» → `pruebas-con-usuarios`
- «La IA tarda 40 segundos. ¿Qué le muestro a la persona?» → `tiempos-de-respuesta`

En Claude Code también puedes llamarlo por su nombre: `/revision-heuristica`.

## Si tienes un síntoma

| Lo que pasa | Empieza por |
| :--- | :--- |
| No sé cómo debería funcionar esto | `convenciones-ux` |
| Algo está mal, pero no sé qué | `revision-heuristica` |
| La gente no lo usa o pregunta mucho | `pruebas-con-usuarios` |
| Se quejan de que es lento o tocan dos veces | `tiempos-de-respuesta` |

Los cuatro suponen que el problema vale la pena. Si la duda es si alguien necesita el producto, primero van las entrevistas y la venta.

## Qué hay dentro

```text
usabilidad-practica/
├── plugin.json
├── .claude-plugin/marketplace.json      # cada skill es un plugin aparte
├── skills/
│   ├── convenciones-ux/
│   ├── revision-heuristica/
│   ├── pruebas-con-usuarios/
│   └── tiempos-de-respuesta/
│       ├── SKILL.md                     # el proceso y lo que entrega
│       └── references/fuentes.md        # de dónde sale cada idea y qué tan firme es
└── evals/                               # casos de prueba (no se instalan)
```

## Qué tan probados están

**Son un borrador, versión 0.1.0.** Entre el 2026-12-30 y el 2026-12-31 se compararon respuestas con el skill y sin él:

- `convenciones-ux`: tres rondas con casos en texto.
- `revision-heuristica`: tres casos en texto y una app real, recorrida en una copia local.
- `pruebas-con-usuarios`: tres casos en texto. No se ha usado con sesiones reales.
- `tiempos-de-respuesta`: tres casos en texto y una app real en una copia local, con demoras inventadas.

**Qué se vio:** con el skill, las entregas salen más completas y ordenadas, y a menudo más largas. En lo que encuentran, el resultado con skill y sin él es parecido.

**Límites:** son pocas pruebas, calificadas por el mismo agente de IA que ayudó a escribir los skills. Las reglas agregadas después de la última ronda no se han probado; están en el [registro de cambios](CHANGELOG.md).

Los casos de `evals/` siguen el método del [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) de Anthropic:

- `evals.json`: tres pedidos completos por skill, con criterios verificables.
- `trigger-evals.json`: frases que deben activar el skill y frases parecidas que no.

¿Uno no se activó, estorbó o entregó de más? [Cuéntalo en un issue](https://github.com/oddradiocircle/usabilidad-practica/issues), sin datos privados.

## Créditos

Creados por **Daniel Gómez** ([@oddradiocircle](https://github.com/oddradiocircle)).

Parten de ideas publicadas por **Jakob Nielsen** y otras personas citadas en cada `fuentes.md`. Los textos son paráfrasis y adaptaciones. El proyecto no está avalado por Nielsen ni por Nielsen Norman Group.

## Licencia

[MIT](LICENSE)
