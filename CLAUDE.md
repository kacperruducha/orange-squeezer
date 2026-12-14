# Orange Squeezer (formerly Mini Synth)

A family of three web synthesizers (mini / medium / large) on one engine, with accounts and presets in Supabase. Live: https://orange-squeezer.vercel.app. Details and history: `docs/NOTES.md` (read the section you need). General conventions: `../CLAUDE.md`.

## Structure
- `index.html` only opens a model; `mini/`, `medium/`, `large/` each hold one `index.html` (page + interface). Everything shared is in `shared/` (`engine.js`, `params.js`, `presets/`, `cloud.js`, `models.js`, `vendor/`, `assets/`).
- `v0/`, `v1/`, `v2/` are frozen live copies of old versions for the course. Don't develop them.
- Versions are git tags (`v1`, `v2`…); the next version is new commits and a new tag, never a folder copy.

## Rules
- One line of instruments: a smaller model is a subset of a bigger one. Same engine and controls; a parameter without a control keeps its neutral value from `shared/params.js`. A preset uses only its tier's controls, so it sounds the same on every bigger model.
- The engine never touches the DOM (`window.Engine`: `set`, `noteOn`, `noteOff`…), so it can be swapped later (e.g. a VST/AU plugin).
- Plain HTML + JS, no build step; the page must also work from file:// (no CSS masks with files, recolourable icons as inline SVG with `currentColor`).
- When `shared/cloud.js` changes, bump `?v=N` where the pages load it.
- Interface changes: keep the family look (orange body, black-framed sections, green LEDs, Inter), and save a screenshot of each iteration in `screenshots/v3/` (`iN-description.png`; how: `docs/NOTES.md`).
- Choosing or reviewing controls: use the `instrument-ui-controls` skill.

## Database (Supabase)
- Every preset row has `synth` (`mini` / `medium` / `large`); settings live in `user_settings.settings[<model>]`, saved with read-merge-write. Accounts are shared by all models.
- Changes to the real database only after the user's OK: `supabase db query --remote=kqcgrllsgtinkhshizbn --yes -f …` (read-only checks: `--read-only "…"`; the CLI isn't linked).

## Git and publishing
- Everything in the repo is in English (code, comments, docs, commits, interface texts). Conversation with the user in Polish; they are learning git, so explain simply.
- Commit and push only when the user asks. `main` = `orange-squeezer`: push both, Vercel publishes `main` at once.
- Before every push: no `secret` / `service_role` keys in the repo (the publishable key in `config.js` is public by design). Commits use the GitHub noreply address.
- `references/` (outside git) is the user's material: don't change or delete it.

## Running
`cd instrumenty && python3 -m http.server 8002` (8001 can't serve Desktop files for headless Chrome; 8000 is Mantra Box, not the user's project), then http://localhost:8002/mini-synth/mini/ (`/medium/`, `/large/`).
