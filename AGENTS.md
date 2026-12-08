# Axio Analyst repository instructions

## Commands

- Run tests: `python -m unittest discover -s tests -t .`
- Run one test: `python -m unittest tests.unit.core.test_prompts.TestPromptConstruction.test_prompt_preserves_evidence_addresses`
- Compile Python: `python -m compileall -q __init__.py application core host providers ui tools tests`
- Validate metadata: `python -c "import json,pathlib; json.loads(pathlib.Path('plugin.json').read_text(encoding='utf-8'))"`
- Check a development install: `python tools/plugin_dev.py status --plugins-dir <Binary-Ninja-plugins-dir>`
- Install a development copy: `python tools/plugin_dev.py install --plugins-dir <Binary-Ninja-plugins-dir>`
- Build the Windows demo: `cd samples/demo; ./build.ps1`
- Build the macOS or Linux demo: `cd samples/demo && ./build.sh`

## Architecture

- The root `__init__.py` is the loadable Binary Ninja entry point; runtime implementation lives in first-level packages.
- `core/` and `application/` are stock-Python domain and use-case layers with no Binary Ninja, Qt, process, or network imports.
- `providers/` owns supervised Claude Code, Codex, and Ollama Cloud adapters; prompts go through stdin and credentials stay with each CLI.
- `host/` owns Binary Ninja context packs, storage location, settings, background work, callbacks, and registration.
- `ui/` owns context preview, evidence navigation, the Qt6 sidebar/settings, transcript, progress, and sanitized Markdown.
- `application/conversations.py` owns bounded local transcript storage; `core/evidence.py` owns citation classification.
- Current boundaries are in `docs/architecture.md`; future phases are in `docs/roadmap.md`.

## Gotchas

- Supported Binary Ninja hosts use Qt6. Do not introduce a PySide2-only import path.
- Stock Python tests cannot import `binaryninja`; `__init__.py` must keep pure modules importable without the host.
- The plugin delegates authentication to installed CLIs and must never read or persist their credentials.
- Raw provider Markdown is untrusted. The transcript must keep importing with
  `QTextDocument.MarkdownNoHTML`; do not escape the source string instead,
  because CommonMark leaves entities undecoded inside fenced code.
- Version 0.9 is read-only and must not mutate the BNDB.
- Extra context packs are opt-in; generic provider links stay inert and transcript persistence stays off by default.
- Codex read-only execution is not snapshot-only confidentiality; preserve the open gate in `docs/providers.md`.
- A real Binary Ninja GUI launch is required to prove sidebar registration.

## Definition of done

- Unit tests, compileall, and plugin metadata validation pass.
- A development install reports no drift and Binary Ninja launches with the sidebar registered.
- Provider prompts remain off process command lines; previews match frozen snapshots; no secrets, transcripts, or machine-local settings are tracked.

Current source verification and release gates: [October 9 change set](docs/change-set-2026-10-09.md). Historical live receipts are indexed in `docs/gui-verification.md`; source tests do not refresh them.

## Umbra CLI

Read [DEVELOPMENT.md](DEVELOPMENT.md) for this repository's exact Umbra CLI
source actions and routed-preview availability.
Check and build from this checkout with `umbra products --root . check axio/analyst`
(and `build`). Its stable component ID is `axio/analyst`; installs remain in the owned recipe's install root. Preserve
all existing native, provider, data, publication and production constraints.

## Docs

This repository's notes are in the Umbral vault (`~/umbral/vault`), not in
this repository. Start at its component note, then the brand's home note:

1. `~/umbral/vault/umbra-ninja/components/analyst/Umbra Ninja Analyst.md`: what this
   repository is, where it runs and how it's released.
2. `~/umbral/vault/umbra-ninja/Umbra Ninja.md`: the brand and its other components.

Without the vault on this machine, the same paths are in
[umbra-ninja/docs](https://github.com/umbra-ninja/docs). Find any note with
`python3 ~/umbral/vault/handbook/tools/find-note.py <component-id or name>`.
