# mcp.agent44.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.agent44.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.agent44.ai/mcp` | 26 | [`198938e8e2bc`](84dfe51bdfad72c51795.json) | 2026-12-26 |

## Tools at `https://mcp.agent44.ai/mcp`

- `add_internal_note`: `Adds an internal note to an inbox conversation, as you. Only teammates see notes; the customer never does. Write @Name to mention a teammat…`
- `add_saved_reply`: `Adds a saved reply (canned response) to the inbox, for the whole team or only you. Text can use {{first_name}}, {{name}} and {{workspace}},…`
- `create_campaign_draft`: `Creates a new Engagement campaign as a draft: a changelog update or post (Markdown), an in-app message, a banner, a push notification campa…`
- `create_help_article_draft`: `Creates a new, unpublished help center article from a title and Markdown text (headings, lists, links, code, tables; images are left out).…`
- `draft_review_reply`: `Asks Ana, the workspace's AI agent, to draft a reply to a store review from the help center and what she's been taught. The draft is kept o…`
- `get_contact`: `One customer (a user of the workspace's app or a person who emailed): name, email, user ID, whether their identity is verified, app attribu…`
- `get_conversation`: `Read one inbox conversation: the customer, its state, tags and the messages in order (customer, teammates, Ana the AI agent, bots), with te…`
- `get_developer_doc`: `Read one of agent44's public developer docs in full, by the slug search_developer_docs returned (e.g. "mobile-apps", "web-messenger").`
- `get_help_article`: `Read one of the workspace's help center articles: its published text, or for a draft only its title and status.`
- `get_review`: `One App Store or Google Play review in full, with the app, device and version where the store gives them, and its replies and their state.`
- `get_sdk_install`: `How to add agent44 to an app: the package and install line for iOS, Android, Flutter or React Native, or the web messenger's script tag, pl…`
- `get_workspace_summary`: `What's waiting in one workspace right now: open and unassigned conversations, conversations waiting on the team, store reviews that need a…`
- `list_ana_knowledge`: `The notes the workspace wrote for Ana, its AI agent, beyond the help center: lessons taught from the inbox and notes written by hand, wheth…`
- `list_campaigns`: `What the workspace sends its users from Engagement: changelog updates, posts, What's New, force and recommended updates, in-app messages, b…`
- `list_feature_requests`: `Feature requests customers posted on the workspace's Feedback board or teammates added: title, details, status, category, votes and comment…`
- `list_workspaces`: `The agent44 workspaces this connection can read: each one's name, subdomain (pass it as "workspace" to the other tools), organization and y…`
- `reply_to_conversation`: `Sends a reply to the customer in one inbox conversation, as you. It reaches them at once (by email for email conversations, else in the app…`
- `reply_to_review`: `Posts a public reply to an App Store or Google Play review, as your app's developer response. It replaces the review's earlier reply, if an…`
- `search_conversations`: `Find conversations in a workspace's inbox, newest activity first. Filter by words in the subject or last message, or by the customer's name…`
- `search_developer_docs`: `Search agent44's public developer documentation: installing the iOS, Android, Flutter and React Native SDKs and the web messenger, identity…`
- `search_help_articles`: `Search the workspace's own help center articles (what its customers read and what Ana answers from), published ones by their text and draft…`
- `search_reviews`: `App Store and Google Play reviews of the workspace's apps, newest first. Filter by whether they need a reply, by star rating, by store and…`
- `search_users`: `Find customers (people who use the workspace's app or wrote in) by name, email or user ID. Returns ids for get_contact.`
- `teach_ana`: `Saves a knowledge note for Ana, the workspace's AI agent: a fact, policy or fix she should know. Public notes can shape her answers to user…`
- `update_conversation`: `Changes one thing about an inbox conversation: assign it (value: "me", or a teammate's name or email), unassign it, add or remove a tag (va…`
- `update_feature_request`: `Changes a Feedback request's status or category, or adds or removes one of its internal tags, by name. A new status can email the people wh…`

## Changes

- 2026-12-26: [description changed, schema changed](../../deltas/2026-12-26/84dfe51bdfad72c51795.json): `27 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.agent44.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
