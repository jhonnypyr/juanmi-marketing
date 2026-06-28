# Marketing Agents — equipo de marketing digital reutilizable

Repositorio con un equipo de **8 agentes de marketing digital** para Claude Code, diseñados para reutilizarse en cualquier proyecto.

## Qué es esto

Un conjunto de agentes especializados (definidos en `.claude/agents/`) que cubren las disciplinas habituales de marketing digital:

- **cmo** — orquestador. Coordina al resto vía Task; no produce, integra.
- **seo-analyst** — keyword research, gaps, intención de búsqueda, briefs de contenido, on-page.
- **content-writer** — redacta artículos a partir de un brief de contenido.
- **content-reviewer** — control de calidad: rigor factual, E-E-A-T, coherencia con el brief.
- **email-strategist** — secuencias y correos de venta.
- **cro-analyst** — auditoría de landings y datos de conversión, hipótesis de mejora.
- **data-analyst** — análisis de exports de GSC/GA4 en `marketing/data/`.
- **linkedin-writer** — convierte artículos del blog en posts de LinkedIn.

## Principio de diseño: agentes genéricos, contexto por proyecto

Los agentes **no están atados a ningún producto**. Todo el contexto concreto —producto, precio, audiencia, objetivo de negocio, voz, restricciones— vive en un archivo **`marketing/brief.md` dentro de cada proyecto** donde se use el equipo, **no** en este repo.

Aquí solo se incluye la **plantilla** del brief: [`marketing/brief.template.md`](marketing/brief.template.md).

**Cada agente lee `./marketing/brief.md` como primer paso** y adapta su trabajo a lo que ahí se define. Si no hay brief, lo pide antes de actuar.

## Cómo usar el equipo en un proyecto

1. Copia la plantilla al proyecto donde quieras usar el equipo:

   ```
   cp marketing/brief.template.md /ruta/al/proyecto/marketing/brief.md
   ```

2. **Rellena** `marketing/brief.md` con el contexto real de ese proyecto (producto, audiencia, objetivo, canal, voz, stack, restricciones).

3. Abre **Claude Code en ese proyecto** con esta carpeta de agentes añadida al workspace (para que `.claude/agents/` esté disponible).

4. (Opcional) Coloca los exports de GSC/GA4 en `marketing/data/` del proyecto para que `data-analyst` pueda analizarlos.

5. Invoca al agente que necesites, o deja que **cmo** coordine cuando el trabajo cruce varias especialidades.

## Nota

Ningún agente envía emails ni publica en producción: todos **redactan y proponen**. La acción final (publicar, enviar, editar la web) la decides tú.
