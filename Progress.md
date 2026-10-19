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

## 2026-10-19 — Step 1.3: HTTP wrapper (`ecdeb31`)

One shared `request(url, {method, headers, body, timeoutS, expect})` all four
backends will use: hard deadline via AbortController (nothing can hang forever),
failures labeled `timeout` / `http` (with status number) / `network` (a CORS
block looks identical to a dead connection from inside a browser — the README
will cover that case), results as parsed JSON or binary Blob.
**14/14 selftests pass**, verified in a real-time headless browser including a
deliberately slow test server to prove the timeout path.

## 2026-10-19 — Card standard: Character Card V3 (docs commit `05c4032`)

Cards follow the **CCv3 spec** with **CHARX** (zip: `card.json` + `assets/…`)
as the native format; PNG (`ccv3` → `chara` chunks) and plain JSON import too;
export is CHARX-only. Custom asset types `x_voice` / `x_transmission` /
`x_ambient`; all app data in one extension named after the game:
`data.extensions.isekai_space_cowboy`. Unknown fields and assets always survive
a round trip. Lorebooks parse-and-keep. **Naming rule:** everything is named
after *Isekai Space Cowboy* — the ancestor project's name is dead legacy and
appears nowhere. Also recorded: all four backend slots point at the user's
local Unsloth Studio, which only the user's browser ever talks to, with keys
pasted into Settings and stored browser-side only.

## 2026-10-19 — Future-feature guardrails (docs commit `82089d2`)

Design flags for planned Phase 3 features (console-style ship operation by
clicking and typing, not active flying) were checked against the built phases
and locked into the specs, spoiler-free:

- Step 1.5: the delay module stays **reason-agnostic** — it emits states only;
  all flavor text lives in the UI layer.
- Step 1.8: the send-lock is one gate function ("may we send right now?"), not
  a busy-flag, so future locks plug in cleanly.
- Specs §3: presets whose real wait is an event (backend generates content)
  are legal — floors are lower bounds.
- Specs §9: the panel-mode string is open-ended; the 3D scene never validates
  it, so later props can open panels that don't exist yet.
- Specs §10: props are data (click-to-use from Step 2.4) and player input is
  layered sources (keyboard / tap / future click-to-walk) over one movement
  layer.
- New hard rule 12: a git-ignored `local/` folder holds private design
  material; it is never committed, pushed, or quoted in public artifacts.

## What comes next

- **Step 1.4**: text adapter — chat-completions call per spec (vision content
  support, thinking-block stripping) plus a live "text test" button that uses
  the user's own settings.
- Then: the delay clock, CCv3 cards, IndexedDB storage, the chat UI,
  settings UI, images, radio, video call.
