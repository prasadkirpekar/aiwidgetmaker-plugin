# AI Widget Maker — ChatGPT Plugin, Claude Connector & Gemini Custom MCP

Build native iPhone & iPad Home Screen widgets (`Small`, `Medium`, `Large`, and `Extra Large`) directly inside **ChatGPT** (Plugin), **Claude** (Connector with inline interactive MCP Apps preview), or **Google Gemini** (Custom MCP / CLI) using your existing subscription — zero API keys and zero logins required. Interact with live sliders, checklists, surface modes (`Default` / `Dark` / `Tinted`), and size tabs right in the preview card, then tap the one-tap Universal Link to save the widget permanently into the [AI Widget Maker](https://apps.apple.com/us/app/ai-widget-maker/id6847517404) iOS app.

## Remote MCP Endpoint

```text
https://aiwidgetmaker.app/mcp
```

- **Protocol:** Stateless Streamable HTTP MCP + Interactive MCP Apps (`io.modelcontextprotocol/ui` / `SEP-1865`)
- **Engine & Server Version:** Widget Engine v2 (`format: 2`, MCP `v1.8.2`)
- **Auth:** None (anonymous short-lived imports, **7-day expiry**)
- **JSON Schema (v2):** `https://api.aiwidgetmaker.app/v2/schema` (Draft 2020-12; legacy v1 at `/v1/schema`)
- **Tools:**
  - `get_widget_schema` — returns the Widget Engine v2 (`format: 2`) node/action catalog, 5 responsive shells (`heroMetric`, `splitRing`, `chartCard`, `checklistCard`, `countdownHero`) + custom `stack`, 25 `derived` expression operators, curated themes & `#RRGGBB` color rules, 11 fonts, 276 semantic icons (+ `sf:*` SF Symbols), 5 live iOS source manifests (`weather`, `calendar`, `reminders`, `rss`, `json`), and golden examples
  - `get_widget` — loads an existing widget spec and persisted interactive `state` by temporary import ID so you can refine it cleanly
  - `create_widget` — compiles and validates a `format: 2` `WidgetSpec` (font-measured 2D width/height budgets, WCAG contrast, SSRF & capability checks), stores it temporarily for 7 days, renders the interactive preview card, and returns a one-tap Universal Link (`https://aiwidgetmaker.app/open/<id>`) plus `edit_token`
  - `update_widget` — updates an existing widget in place using its `id` and `edit_token`, keeping the same Universal Link URL and extending expiration by 7 days

## Setup

### ChatGPT (Plugin)
1. Open **Settings → Apps & Connectors** (or Developer Mode MCP settings).
2. Add the remote MCP server URL: `https://aiwidgetmaker.app/mcp` (`Authentication: None`).
3. Ask: *"Build me a sleek emerald daily hydration widget with a progress ring, remaining ml left, and +250 ml / +500 ml buttons."*

### Claude (Connector — Web & Desktop)
1. Open [https://aiwidgetmaker.app/claude](https://aiwidgetmaker.app/claude) or go to **Settings → Connectors → Add custom connector** in Claude.
2. Enter **Name:** `AI Widget Maker` and **URL:** `https://aiwidgetmaker.app/mcp` (`Authentication: None`).
3. Ask Claude for any widget — test sizes (`S` / `M` / `L` / `XL`), `Default` / `Dark` / `Tinted` iOS 18 surfaces, and `Customize` sliders inline in chat, then tap **Open in AI Widget Maker** on iPhone.

### Claude Code (CLI)
```bash
claude mcp add --transport http ai-widget-maker https://aiwidgetmaker.app/mcp
```

### Google Gemini (Custom MCP & Gemini CLI)
1. **Gemini CLI (one-line install):**
   ```bash
   gemini extensions install https://github.com/prasadkirpekar/aiwidgetmaker-plugin
   ```
   Or add to `~/.gemini/settings.json`:
   ```json
   {
     "mcpServers": {
       "ai-widget-maker": {
         "httpUrl": "https://aiwidgetmaker.app/mcp"
       }
     }
   }
   ```
2. **Gemini Enterprise:** add `https://aiwidgetmaker.app/mcp` (Streamable HTTP, `Auth: None`) under custom MCP connections.

## How Interactive Preview, Importing & Editing Work

- Every created or updated widget renders an interactive WidgetKit preview card supporting all 4 sizes (`Small`, `Medium`, `Large`, `Extra Large`), iOS 18 `Default` / `Dark` / `Tinted` appearances, live `Customize` parameter sliders/pills, and inline checklist/list item addition. Live tweaks automatically sync back to the temporary import so opening the link on iPhone preserves your dialed-in values.
- Tapping `https://aiwidgetmaker.app/open/<id>` opens straight into AI Widget Maker via iOS Universal Links.
- Follow-up edits in the same chat call `update_widget` and reuse the **exact same** link — tapping it again updates your widget in place without creating duplicates.
- After importing, your widget runs natively on iPhone & iPad via SwiftUI and WidgetKit with zero WebViews, zero background token drain, and permanent on-device storage. Temporary share links expire automatically after 7 days.

## Privacy & Security

- Declarative JSON only — never executes downloaded scripts, WebViews, or arbitrary code on your device.
- Strict SSRF-hardened `https://` validation for `rss`, `json`, `image`, and `openURL` endpoints; personal Calendar and Reminders stay on-device.
- Privacy Policy: [https://aiwidgetmaker.app/privacy/](https://aiwidgetmaker.app/privacy/)
- Terms of Service: [https://aiwidgetmaker.app/terms/](https://aiwidgetmaker.app/terms/)

## License

MIT — see [LICENSE](LICENSE).
