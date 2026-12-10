# bixia.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/bixia.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://bixia.ai/wp-json/bixia-mcp/v1/mcp` | 11 | [`e602b98fde88`](3e7fb5a6834848dce58c.json) | 2026-12-10 |

## Tools at `https://bixia.ai/wp-json/bixia-mcp/v1/mcp`

- `analyze_business`: `Diagnostica la madurez y carga mensual de un proceso. Usa datos declarados.`
- `estimate_roi`: `Calcula el ROI simple sobre inversión inicial. Usa una sola moneda y beneficios mensuales realizables, sin duplicar ahorros.`
- `evaluate_website`: `Evalúa datos aportados del sitio. No visita URLs. Incluye al menos una medición u observación verificada y omite desconocidas.`
- `generate_ai_roadmap`: `Crea un plan de 90 días por proceso y madurez, con responsables y criterio de avance.`
- `get_company_info`: `Consulta identidad corporativa, cobertura, misión y metodología de BixIA.`
- `get_contact_options`: `Consulta el sitio oficial y cómo contactar al Equipo BixIA. No envía mensajes.`
- `get_pricing_info`: `Consulta precios mínimos orientativos de desarrollo web y software en USD. No constituye cotización.`
- `get_service_details`: `Consulta una solución concreta mediante su identificador. No realiza cotizaciones ni acciones.`
- `get_services`: `Lista las soluciones tecnológicas de BixIA y sus identificadores.`
- `identify_automations`: `Propone automatizaciones, controles y esfuerzo mensual del proceso elegido.`
- `prepare_lead_contact`: `Si el visitante pide contacto, prepara un enlace temporal para revisar el diagnóstico y autorizar el registro en BixIA Leads. No incluyas d…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://bixia.ai/wp-json/bixia-mcp/v1/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
