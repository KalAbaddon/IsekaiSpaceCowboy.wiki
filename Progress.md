# Progress

Dated log of what each build step delivered. Each step = one commit on the
`phase1` branch whose message starts with the step number, plus passing
in-browser self-tests (`tests/selftest.html`).

## 2026-10-19 — Step 0: spec decisions baked in (`d4ae381`)

Renamed the project **Isekai Space Cowboy** (identifiers `isekai-space-cowboy` /
`isekai_space_cowboy`). Recorded the core decisions:

- **FTL link is the default** — replies arrive as soon as the backend finishes;
  the distance/"light delay" knob stays in the code as a dormant game lever.
- **Radio is press-to-receive** — when a spoken reply is ready you press to
  start playback (browsers block autoplay anyway).
- **Plain text only** — no model or card output is ever rendered as HTML/markup.
- **Orphan rule** — a reply pending when the page reloads is marked lost,
  never left hanging.
- `userName` setting (characters call you "Captain" unless set otherwise).
- Reference text backend: Unsloth Studio (OpenAI-compatible API).
- 2026-10-19 amendment: GitHub remote allowed; pushes only with the user's
  explicit approval.

## 2026-10-19 — Step 1.1: skeleton (`dba95f2`)

Full file tree per spec, boot page (`Isekai Space Cowboy booting` in the
console), and the selftest runner. Verified by eye over the LAN.

## 2026-10-19 — Step 1.2: event bus + settings (`ffb270d`)

- Pub/sub event bus (`on` / `off` / `emit`) — the app's internal message system.
- Settings defaults, load/save in browser storage (key `isekai-space-cowboy.settings`):
  broken or partial data falls back to spec defaults; unknown keys survive.
- Distance presets table: `ftl` 0 s (default), lunar 3 s, Mars 20 s,
  belt 60 s, outer system 180 s.
- **9/9 selftests pass**, verified in a real browser.

## What comes next

- **Step 1.3** (explained, awaiting go): one shared HTTP request wrapper for all
  backends — timeouts so nothing hangs forever, and failures sorted into
  `timeout` / `http` / `network` kinds.
- Then: text adapter, the delay clock, character cards, storage, the chat UI,
  settings UI, images, radio, video call.
