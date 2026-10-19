# Isekai Space Cowboy

A browser-only chat front end for **your own** AI backends (any OpenAI-compatible
server: Ollama, LiteLLM, llama.cpp, Unsloth Studio, cloud APIs…), themed as a
lonely ship far from Earth. Character replies can arrive after a configurable
delay — by default *FTL* (instant), with the light-delay knob ready to become a
game mechanic later. Nothing is hosted: no account, no cloud, your endpoints and
API keys stay in your browser only.

Three ways to talk to a character:

| Mode | What happens |
|---|---|
| **Terminal** | Text chat, optionally with pictures both ways |
| **Radio** | Your text in, the character's reply *spoken aloud* (TTS) |
| **Video call** | The character replies with a short generated video clip |

## Where the project stands

**Phase 1 of 3 — "Flat chat" — Step 1.3 of 13 complete** (see
[Progress](Progress) for the running log, and [Documentation](Documentation) for
user docs.)

- Phase 1 — flat chat app (in progress)
- Phase 2 — 3D ship walkaround in Three.js; the chat UI opens when you walk up
  to a prop (planned)
- Phase 3 — the actual game around it (planned, separate spec)

## Run it right now (developer/preview build)

Nothing is wired up to chat yet — the app is being built bottom-up, so today you
run it to watch its test suites go green:

```
cd isekai-space-cowboy/
python3 -m http.server 8123
```

- App page: `http://localhost:8123/` — currently a plain boot page.
- Self-tests: `http://localhost:8123/tests/selftest.html` — should show
  **14 passed, 0 failed** (takes a second: a couple of tests deliberately wait
  on network timeouts; "tests still running…" during that pause is normal).

From another device on your network, use this machine's LAN IP instead of
`localhost`. A browser "favicon" 404 in the console is normal; we have none yet.

## Where things live

- Working branch: **`phase1`** (the app lives in `isekai-space-cowboy/`)
- `README.md` — setup guide once there is something to set up
- `01-OVERVIEW.md` / `02-SPECS.md` / `03-STEPS.md` — the blueprint: overview,
  specs, and the numbered build steps
- `00-OLD-COWBOY-CONCEPT.md` — historical concept, future Phase 3 lineage only
- How we work: exactly one spec step at a time; every step gets automated
  self-tests and a browser check by the human before the next one starts.
