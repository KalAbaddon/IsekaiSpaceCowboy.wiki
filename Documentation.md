# Documentation

**This is a hub shell — pages fill in as the build steps land.** Target audience:
people *using* the app (not building it). The builder-facing blueprint stays in
the repo's `01-OVERVIEW.md` / `02-SPECS.md` / `03-STEPS.md`.

## Planned pages

- **Setup & backends** — pointing the app at your own model servers (Ollama,
  LiteLLM, llama.cpp, Unsloth Studio, cloud APIs); the CORS and mixed-content
  gotchas when a browser talks to a local server. *(Lands with Step 1.13;
  meanwhile the repo `README.md` holds these notes.)*
- **Settings reference** — what every setting does: endpoints & API keys per
  backend, your name, distance presets, timeouts. *(Step 1.9 onward.)*
- **Character cards** — the CCv3 standard: native CHARX files (zip), PNG import
  (SillyTavern `ccv3`/`chara` chunks) and plain JSON; what the app's card
  extension and `x_` media assets add. *(Step 1.6 onward.)*
- **The wait system** — FTL vs. light delay: what the distance presets do to
  reply timing, "signal degraded" flavor vs. real "signal lost" failures.
  *(Step 1.5 onward.)*
- **Radio & video call** — which backends they need (TTS / video jobs API) and
  how to test them. *(Steps 1.11–1.12.)*

## Roadmap at a glance

1. **Phase 1 — Flat chat** *(current)*: a complete, deliberately unglamorous
   chat app with all three modes working end to end.
2. **Phase 2 — Ship walkaround**: a low-poly 3D ship interior; walk to the
   terminal / radio / TV to open the matching chat mode.
3. **Phase 3 — The game**: seeded star systems, hidden maps, the model giving
   you directions instead of answers. Its own spec and handoff.
