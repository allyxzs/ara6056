# Urban Trees & Green Planner · ARA 6056

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6056/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6056/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban Trees & Green Planner logo">

**Map of street and square trees.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Map of street and square trees. The demo is offline and deterministic: same input, same output, every time.

- Walk one block at a time and note species, shade and sidewalk state: the map grows street by street, not all at once.
- A tree you mapped is a tree the neighborhood defends: mark the empty pits too, they are tomorrow planting spots.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline. For health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60560> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Trees to map** = `120.0`
- **Already mapped** = `30.0`
- **Mapped per week** = `6.0`
- **Weeks of mapping** = `10.0`

Outputs:

- **Trees still to map**: `90.0`
- **Needed per week**: `9.0`
- **Projected mapped**: `90.0`
- **Mapping progress (%)**: `25.0`

```console
$ ./bin/ara6056 demo
Urban Trees & Green Planner
{"agent": "ara6056", "name": "Urban Trees & Green Planner", "inputs": [120.0, 30.0, 6.0, 10.0], "result": [90.0, 9.0, 90.0, 25.0]}
$ ./bin/ara6056 calculate 120.0 30.0 6.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6056","port":60560}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. Collection days, eco-points and tree work follow your city services: check official schedules before acting. Walk one block at a time and note species, shade and sidewalk state: the map grows street by street, not all at once.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
