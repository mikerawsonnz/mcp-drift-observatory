# www.aguda.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.aguda.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.aguda.ai/mcp` | 7 | [`dd9039ffc707`](f3cd650930aec949e338.json) | 2027-01-01 |

## Tools at `https://www.aguda.ai/mcp`

- `get_aguda_overview`: `Aguda.ai (Sharpware uzmanlığıyla) üç ana hizmetini (Eğitim Kataloğu; 10–12 Haftalık Yapay Zekâ Elçileri Programı, 4 Aylık Yapay Zekâ Dönüşü…`
- `get_competency_framework`: `Aguda.ai 2027 Kurumsal Yapay Zekâ Yetkinlik Çerçevesindeki dört yetkinlik alanını, dört seviye tanımını (Anlar, Uygular, Güçlendirir, Dönüş…`
- `get_course_details`: `Belirli bir eğitimin tam özetini, Eğitim İçeriği başlıklarını, eğitim kazanımlarını, hedef rollerini, yetkinlik seviyelerini, ön koşul bece…`
- `list_role_programs`: `Beş hazır başlangıç rol programının (Çalışanlar, Yöneticiler ve Liderler, Yazılım Mühendisleri, Product Owner ve İş Analistleri, İş Birimle…`
- `map_external_skill`: `DigComp 3.0 kodu (ör. "1.2", "4.2"), WEF 2025 teması ya da uluslararası piyasa beceri terimini (ör. "Context Engineering", "Responsible AI"…`
- `plan_training_path`: `Bir ekip, departman (İK/HR, proje yönetimi, iş analizi, operasyon/otomasyon, ürün/tasarım, üretim/bakım, yazılım, yöneticiler) ya da belirl…`
- `search_courses`: `Aguda.ai eğitim kataloğunda belirli bir konu, araç (ör. MCP, RAG, TPM, n8n, KVKK), yetkinlik alanı, bölüm, hedef rol ya da tek/çoklu beceri…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.aguda.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
