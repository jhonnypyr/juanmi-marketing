# juanmi-marketing — marketplace de agentes de marketing para Claude Code

Repositorio que distribuye un **equipo de 8 agentes de marketing digital** como **plugin instalable** de Claude Code, a través de un **marketplace** propio. Instálalo una vez y úsalo en cualquier proyecto.

## Qué contiene

Un marketplace (`juanmi-marketing`) con un plugin:

- **marketing-team** — equipo de agentes especializados que cubren las disciplinas habituales de marketing digital:
  - **cmo** — orquestador. Coordina al resto vía Task; no produce, integra.
  - **seo-analyst** — keyword research, gaps, intención de búsqueda, briefs de contenido, on-page.
  - **content-writer** — redacta artículos a partir de un brief de contenido.
  - **content-reviewer** — control de calidad: rigor factual, E-E-A-T, coherencia con el brief.
  - **email-strategist** — secuencias y correos de venta.
  - **cro-analyst** — auditoría de landings y datos de conversión, hipótesis de mejora.
  - **data-analyst** — análisis de exports de GSC/GA4 en `marketing/data/`.
  - **linkedin-writer** — convierte artículos del blog en posts de LinkedIn.

## Estructura del repo

```
.claude-plugin/
  marketplace.json            # registro del marketplace "juanmi-marketing"
plugins/
  marketing-team/
    .claude-plugin/
      plugin.json             # manifiesto del plugin
    agents/                   # los 8 agentes
    marketing/
      brief.template.md       # plantilla del brief
```

## Instalación

En Claude Code, añade el marketplace desde GitHub y luego instala el plugin
(sustituye `TU_USUARIO_GITHUB` por tu usuario real de GitHub):

```
/plugin marketplace add TU_USUARIO_GITHUB/juanmi-marketing
/plugin install marketing-team@juanmi-marketing
```

Una vez instalado, los 8 agentes quedan disponibles en cualquier proyecto donde abras Claude Code.

## Principio de diseño: agentes genéricos, contexto por proyecto

Los agentes **no están atados a ningún producto**. Todo el contexto concreto —producto, precio, audiencia, objetivo de negocio, voz, restricciones— vive en un archivo **`marketing/brief.md` dentro de cada proyecto** donde se use el equipo, **no** en este repo.

El plugin solo incluye la **plantilla** del brief: [`plugins/marketing-team/marketing/brief.template.md`](plugins/marketing-team/marketing/brief.template.md).

**Cada agente lee `./marketing/brief.md` como primer paso** y adapta su trabajo a lo que ahí se define. Si no hay brief, lo pide antes de actuar.

## Cómo usar el equipo en un proyecto

1. En tu proyecto, crea la carpeta `marketing/` y copia ahí la plantilla del brief, renombrándola a `brief.md`. La plantilla está en este repo (`plugins/marketing-team/marketing/brief.template.md`).

2. **Rellena** `marketing/brief.md` con el contexto real de ese proyecto (producto, audiencia, objetivo, canal, voz, stack, restricciones).

3. (Opcional) Coloca los exports de GSC/GA4 en `marketing/data/` del proyecto para que `data-analyst` pueda analizarlos.

4. Invoca al agente que necesites, o deja que **cmo** coordine cuando el trabajo cruce varias especialidades.

## Nota

Ningún agente envía emails ni publica en producción: todos **redactan y proponen**. La acción final (publicar, enviar, editar la web) la decides tú.
