# bixia.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/bixia.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://bixia.ai/wp-json/bixia-mcp/v1/mcp` | 11 | [`eb92996182ab`](3e7fb5a6834848dce58c.json) | 2026-12-11 |

## Tools at `https://bixia.ai/wp-json/bixia-mcp/v1/mcp`

- `analyze_business`: `Establece una línea base de carga y madurez para un proceso con volumen mensual y minutos por caso declarados. Devuelve horas actuales al m…`
- `estimate_roi`: `Calcula rentabilidad de un escenario con inversión inicial positiva, gastos y beneficios mensuales y horizonte en meses. Devuelve net_month…`
- `evaluate_website`: `Evalúa métricas y observaciones aportadas (LCP, INP, CLS, HTTPS, móvil y CTA). Devuelve checks con umbral y resultado, actions para hallazg…`
- `generate_ai_roadmap`: `Devuelve un plan orientativo de implementación de 90 días para el proceso y madurez elegidos: piloto, KPI, control humano y tres fases con…`
- `get_company_info`: `Consulta quién es BixIA, su cobertura, misión, metodología e identidad corporativa; devuelve estos datos y la situación de sus domicilios f…`
- `get_contact_options`: `Devuelve el sitio oficial y orientación para contactar al Equipo BixIA. Úsala para consultas generales de contacto; usa prepare_lead_contac…`
- `get_pricing_info`: `Devuelve mínimos orientativos en USD para web profesional y software a medida, junto con sus identificadores y límites comerciales. Úsala p…`
- `get_service_details`: `Devuelve nombre, descripción y nota de alcance de un servicio identificado por service_id. Úsala cuando el usuario ya eligió una solución;…`
- `get_services`: `Enumera las soluciones disponibles de BixIA con identificador, nombre y descripción. Úsala para explorar el catálogo antes de get_service_d…`
- `identify_automations`: `Propone una secuencia de automatización para un proceso y su madurez usando volumen y minutos por caso declarados. Devuelve piloto, KPI, co…`
- `prepare_lead_contact`: `Si el visitante pide contacto, prepara un enlace temporal para revisar su diagnóstico y autorizar el registro en BixIA Leads. Devuelve stat…`

## Changes

- 2026-12-11: [annotation changed, description changed, field changed, schema changed](../../deltas/2026-12-11/3e7fb5a6834848dce58c.json): `400 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://bixia.ai/wp-json/bixia-mcp/v1/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
