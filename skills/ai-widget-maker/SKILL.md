---
name: ai-widget-maker
description: Build and refine native iPhone & iPad Home Screen widgets (Small, Medium, Large, Extra Large) for the AI Widget Maker iOS app using its remote Widget Engine v2 MCP server. Renders an interactive live preview card in chat and returns a one-tap Universal Link that opens directly inside the app.
---

# AI Widget Maker (Widget Engine v2 · `format: 2`)

Use the `ai-widget-maker` MCP server (`https://aiwidgetmaker.app/mcp`) whenever the user wants to design, generate, customize, or iterate on an iPhone or iPad Home Screen widget.

## Workflow

1. **Always call `get_widget_schema` first** before generating a widget spec.
   - Tip: pass `{"include_json_schema": false}` for a fast, compact ~35 KB response containing the full `format: 2` node/action catalog, themes, 11 fonts, 276 semantic icons, live iOS source manifests, rules, and golden examples (fetch `include_json_schema: true` only when you need raw JSON Schema details).
2. **Design a high-craft Widget Engine v2 spec (`format: 2`):**
   - Top-level fields: `format: 2`, `title` (<= 32 chars), `family` (`"small"` | `"medium"` | `"large"` | `"extraLarge"`), `style`, `state[]`, optional `derived[]`, optional `sources[]`, `layout`, and optional Lock Screen `accessory`.
   - **Choose the right layout shell (`layout.shell` + `layout.slots`):**
     - Prefer the 5 responsive designer shells so widgets reflow cleanly across `S` / `M` / `L` / `XL`: `heroMetric`, `splitRing`, `chartCard`, `checklistCard`, `countdownHero` (`slots: { header?, primary, secondary?, actions?, footer? }`).
     - Use `shell: "stack"` (**only** `slots.primary` allowed) for custom multi-column `hStack` + `grid` dashboards (especially on `large` and `extraLarge`).
   - **Match widget family to spatial budget:**
     - `small` (`158×158pt`, <= 9 non-spacer/divider nodes, <= 3 compact rows): concise single metric, countdown, or ring; never place `checklist`, `quickAddRow`, or dense multi-control rows in `small`.
     - `medium` (`338×158pt` — wide & short): horizontal hero (`splitRing` or 2-3 compact bands).
     - `large` (`338×345pt`): rich 2-band tracker combining hero metrics/controls with `barChart`, `sparkline`, `heatmap`, `checklist`, `weekStrip`, or `miniCalendar`.
     - `extraLarge` (`715×345pt` iPad landscape board): multi-column `stack` dashboard (`hStack` of stretched `vStack` columns + `grid` tiles, charts, and controls).
   - **Typed state & live derived math:**
     - All widget data lives in `state[]` (`number`, `text`, `flag`, `choice`, `date`, `list`, `series`, `checklist`) and is interpolated in strings via `{key}` placeholders.
     - Use `derived[]` (`add`, `sub`, `mul`, `div`, `min`, `max`, `round`, `abs`, `plural`, `coalesce`, `concat`, `if`, `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `and`, `or`, `not`, `exists`, `length`, `countDone`, `daysUntil`) so every interactive tap updates percentages, pluralized labels, and conditional `when` branches live.
     - `daysUntil(date)` computes signed local calendar days (`> 0` future, `0` today, `< 0` past) and refreshes automatically at local midnight.
   - **Visual craft, scenery & contrast:**
     - Colors accept semantic tokens (`accent`, `muted`, `green`, `cyan`, `amber`, `coral`, etc.) or `#RRGGBB` hex codes; icons accept any of the 276 semantic icon names or any Apple SF Symbol prefixed with `sf:` (e.g. `sf:figure.run`).
     - For edge-to-edge vector scenery (alpine ridges, waves, vinyl grooves, horizons), use `style.backdrop` (1..4 full-bleed `shape` / `path` / `image` layers anchored to `bottom`/`bottomLeading`/`bottomTrailing` or low opacity `<= 0.18` behind text).
   - **Live iOS data sources & honest boundaries:**
     - 5 live iOS sources in `sources[]`: `weather` (optional `place` param), `rss` (public `https://` `url`), `json` (public `https://` `url` + JSONPath `from.field` like `$.current.humidity`), `calendar`, and `reminders` (supports `confirmWrite` `"complete"`).
     - Only bind `calendar` or `reminders` when the user explicitly asks about their calendar, meetings, schedule, or reminders. HealthKit (`health`) is disabled in v2.0 — build an honest manual tracker instead.
     - Never attach mutating local controls (`stepper`, `increment`, `set`, `reset`, etc.) to a live `from`-bound scalar/list/series key; only include `refresh` when `sources[]` is non-empty.
     - Because Apple WidgetKit forbids keyboard typing directly on the Home Screen, use `openApp: { target: "addItem", key: "<checklistOrListKey>" }` for adding items and `removeItem` (`mode: "completed" | "atIndex" | "last"`) for clearing items.
3. **Call `create_widget`** with `spec_json` (and optional `state_json` with strict shape `{"values": {...}}`).
   - If `isError: true` is returned, read every structured `[code] path: message (Hint: ...)` entry, fix the root cause, and retry `create_widget`.
   - If `warnings` is non-empty (`low_contrast`, `backdrop_busy`, `large_sparse`, `extraLarge_sparse`, `layout_density`, `redundant_progress`, `unknown_prop`), call `update_widget` once with the returned `id` and `edit_token` to polish them before sharing the final link.
4. **Present the result clearly:**
   - Share the returned `import_url` (`https://aiwidgetmaker.app/open/<id>`) as a prominent clickable link so the user can tap it on iPhone or iPad to import into AI Widget Maker (and preview/customize it live across `S` / `M` / `L` / `XL` and `Default` / `Dark` / `Tinted` surfaces right inside chat or the browser).
   - Note that temporary share links stay active for **7 days**, and once imported into AI Widget Maker, the widget lives permanently on their device.
   - Retain `id` and `edit_token` in conversation context (never expose `edit_token` to the user) so follow-up tweaks call `update_widget` on the **same** link.
5. **For follow-up edits or editing an existing widget ID:**
   - Call `get_widget` if you need to load an existing widget's `spec` and current `state` (including any interactive slider/checklist adjustments the user saved in the preview card), then call `update_widget` with `id` + `edit_token`.

## Guidelines

- Zero login and zero API keys required — never ask users for credentials.
- Never include executable code, scripts, or HTML inside widget specs.
- Keep user-facing replies friendly and concise without dumping raw schema jargon unless asked.
