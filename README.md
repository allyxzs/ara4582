# Treasure Hunt Chronicler · ARA 4582

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4582/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4582/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Treasure Hunt Chronicler logo">

**treasure hunt chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

treasure hunt chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the story while it is warm: who played, the turning point, and the quote everyone will repeat for years.
- Great hunts alternate hard and easy clues, end somewhere everyone can gather, and the treasure is shared or it is not treasure.
- Progress is information, not pressure: a slower week is data for the plan, and the table is for people first.
- Everything stays on this device: export a local JSON backup you control; nothing about your games or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:45820> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (treasure hunts)** = `36.0`
- **Already recorded** = `9.0`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `7.0`

Outputs:

- **Still to record**: `27.0`
- **Needed per week**: `3.86`
- **Projected recorded**: `30.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4582 demo
Treasure Hunt Chronicler
{"agent": "ara4582", "name": "Treasure Hunt Chronicler", "inputs": [36.0, 9.0, 3.0, 7.0], "result": [27.0, 3.86, 30.0, 25.0]}
$ ./bin/ara4582 calculate 36.0 9.0 3.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4582","port":45820}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your game data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no betting and no real money, no accounts and no tracking. Dice and luck content teaches probability only and never recommends a wager. Great hunts alternate hard and easy clues, end somewhere everyone can gather, and the treasure is shared or it is not treasure.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (45xx · Board Games, RPG & Analog Games).
