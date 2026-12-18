# OpenfrontAI

**Imitation-learning bot experiments for [OpenFront.io](https://openfront.io): CNN click-heatmap policies trained to imitate the winners of scraped public replays, served through ONNX Runtime inside a headless WebSocket game client.**

> **Upstream:** OpenFront.io and its game server are the work of the [OpenFrontIO](https://github.com/openfrontio/OpenFrontIO) project. This repository is **not a fork**. It is an independent client and training pipeline that speaks the OpenFrontIO server protocol. The live bot targets a **locally run OpenFrontIO dev server** (`ws://localhost:9000`).

Status: research prototype (April 2026). The scrapers have collected 457 replays, and the trained models and the offline demo run. The replay extractor still needs work, and the learned policy is not yet good at the game; see [Status and known limitations](#status-and-known-limitations).

<p align="center">
  <img src="assets/spawn-labels.png" width="640" alt="Australia map from a scraped replay with the 11 labelled spawn clicks marked in red">
  <br>
  <sub>Training data, rendered straight from <code>AIdatatraining/output/extracted_game_18gNWiwZ.json</code>: the 1000x750 terrain mask stored for one scraped game, with the 11 labelled spawn clicks (turns 75 to 207) marked in red.</sub>
</p>

---

## What it does

OpenFront is a real-time territory-control game: players pick a spawn tile on a large map, then spend troops to expand into neutral land and attack neighbours. The goal of this project is a bot that learns *where to click* from the players who won real games instead of from hand-written rules.

| Stage | What happens | Code |
|---|---|---|
| 1. Collect | Page through completed public games, download every replay and flag the ones won by a watch-list of strong players | `scraper2.ts` (Playwright), `scraper.ts` / `scraper.py` (REST) |
| 2. Featurise | Turn each of the winner's moves into a 6-channel board tensor plus a label (target tile, troop-ratio bin) | `ReplayExtractor.ts` |
| 3. Train | Fit a fully convolutional network that outputs a per-tile click heatmap (offline, in Colab) | not in repo; weights in `models/`, `openfront_pro_v1.pth` |
| 4. Play | Join a lobby over one WebSocket, decode the map, run the model in Node through ONNX Runtime and send intents | `aibot.ts`, `livebot.ts`, `headless_play.py` |

```mermaid
flowchart LR
    A[Public game list<br/>frontplus.io] -->|Playwright, 20 pages| B[400 replays<br/>pro_replays/]
    P[Player profiles<br/>api.openfront.io] -->|REST, rate-limited| C[57 replays<br/>replays/]
    B --> D[ReplayExtractor.ts<br/>6 x H x W state tensors<br/>+ target tile + troop bin]
    C --> D
    D --> E[CNN training<br/>PyTorch, Colab]
    E --> F[ONNX export<br/>openfront_v1 / v2]
    E --> G[PyTorch checkpoint<br/>openfront_pro_v1.pth]
    F --> H[aibot.ts<br/>Node + onnxruntime-node]
    G --> I[headless_play.py]
    H <-->|join / turn / intent<br/>WebSocket| S[(Local OpenFrontIO<br/>dev server :9000)]
```

## How it works

### State encoding

`ReplayExtractor.ts` replays a game turn by turn and, for every `spawn` or `attack` intent sent by the winning player, writes a 6-channel snapshot of the board:

| Channel | Meaning |
|---|---|
| 0 | terrain (land bit `0x80` of the map byte) |
| 1 | tiles owned by the player being imitated |
| 2 | tiles owned by anyone else |
| 3 | own troops, normalised by the board maximum |
| 4 | enemy troops, normalised by the board maximum |
| 5 | defence multiplier |

The label is the clicked tile plus the attack's troop ratio, bucketed into four bins (`<=0.15`, `<=0.50`, `<=0.85`, above).

The live bots use a lighter single-channel encoding of the same idea. In `aibot.ts`: own territory `1.0`, enemy `-1.0`, neutral land `0.2`, water `0`.

### Models

All three models are fully convolutional, so the output is a heatmap with one score per map tile. The policy is the argmax over legal tiles.

| Model | Architecture | Input | Output | Parameters |
|---|---|---|---|---|
| `models/openfront_v1.onnx` | Conv 1→16→32→64 (3x3, ReLU) + 1x1 head | `map_state` [1, 1, 1500, 2000] | `click_heatmap` [1, 1, 1500, 2000] | 23,361 |
| `models/openfront_v2.onnx` | same layout, retrained | same | same | 23,361 |
| `openfront_pro_v1.pth` | Encoder-decoder: Conv 6→32→64→128 with two MaxPools, two ConvTranspose 4x4/stride-2 back to full resolution, 1x1 heatmap head; plus a second **troop-ratio head** (global avg pool → MLP 128→64→1) | [N, 6, H, W] | heatmap + scalar ratio | 266,402 |

The `pro_v1` model is two-headed: one head picks *where* to act, the other picks *how much* of the army to send.

Measured on an Intel Core Ultra 7 265 (CPU only, single run):

- `openfront_v2.onnx`, one full 1500x2000 forward pass through ONNX Runtime: about 0.35 s.
- `openfront_pro_v1.pth`, PyTorch forward on 1x6x256x512: about 0.44 s.

### Game client (`aibot.ts`)

A headless OpenFront player in about 430 lines of TypeScript. It needs no browser.

- **One socket for the whole lifecycle.** Lobby, prestart, spawn, every game turn and disconnect are all handled by a single WebSocket and one message handler, with a 5 s keep-alive ping.
- **Worker discovery.** OpenFrontIO shards games across workers. The bot guesses the owner from a hash of the game ID (`simpleHash(gameID) % numWorkers`), confirms it by probing `/w{i}/api/game_info/{id}`, and falls back to the other workers in turn. It reads `numWorkers` from `/api/server_config`.
- **Lobby hosting.** With no arguments it creates a lobby, prints the join URL, and starts the game as soon as a second player joins. With a game ID it joins your lobby instead. In hosting mode it loops and opens a new lobby when a game ends.
- **Terrain decoding.** It fetches the map's `manifest.json` and `map.bin`, reads the land bit (`0x80`) per tile, and skips a border margin (5% of the shorter side, at least 10 tiles) so it never spawns on the map edge.
- **Opponent tracking.** It reads every `spawn` intent broadcast in each turn and marks a Manhattan radius-15 region as enemy (or own) territory. While unspawned, it re-runs the model every 30 turns with the updated enemy map, so the spawn choice can react to players who spawned first.
- **Model inference in Node.** The board is resampled to the model grid, run through `onnxruntime-node`, and the best-scoring inland tile that the bot does not already own is chosen.

## Quick start

Requires Node.js (tested with Node 24).

```bash
npm install

# Offline demo: load the v2 model and score a synthetic 2000x1500 board (no server needed)
npx tsx bot.ts
```

Against a local OpenFrontIO dev server (clone and run [OpenFrontIO](https://github.com/openfrontio/OpenFrontIO) first; it listens on port 9000):

```bash
npx tsx aibot.ts                 # create a lobby, print its URL, wait for you to join
npx tsx aibot.ts <gameID>        # join a lobby you created
npx tsx aibot.ts <gameID> <w>    # join with an explicit worker index
```

The offline demo was run for this README. The live-server commands are documented from the code and were not re-run against a server.

## Project structure

```
aibot.ts               Main bot: lobby/worker discovery, terrain decode, ONNX spawn policy, turn loop
livebot.ts             Variant that auto-joins public lobbies on the local server
bot.ts                 Offline inference demo on a synthetic board
headless_play.py       PyTorch client for the two-headed pro_v1 model
ReplayExtractor.ts     Replay -> 6-channel state tensors + labels
scraper2.ts            Playwright scraper for completed public games (flags strong-player wins)
scraper.ts, scraper.py Profile-based replay download over the public REST API
models/                openfront_v1 / v2 ONNX models (+ external weight files)
openfront_pro_v1.pth   Encoder-decoder checkpoint with troop-ratio head
pro_replays/, replays/ Scraped replay JSON (400 + 57 games)
AIdatatraining/        Extracted training samples (JSON and binary tensors)
assets/                README images
```

## Status and known limitations

This is an early prototype. These are the gaps an honest review finds:

- **The learned policy is not yet used for spawning in the live bots.** `aibot.ts` and `livebot.ts` build a [1, 1, 500, 1000] input, but both ONNX models were exported with fixed [1, 1, 1500, 2000] inputs. ONNX Runtime rejects the call, and `aibot.ts` catches the error and spawns on a fallback mid-map land tile.
- **Combat is heuristic.** After spawning, the bot sends an `attack` with 30% of its troops every 3 turns, at a random known enemy or at unclaimed land. The troop-ratio head is not wired into the TypeScript bot.
- **Tiny labelled set.** `AIdatatraining/output_bin` holds 22 sample pairs, which are 11 unique labelled turns, each saved twice. The 457 scraped replays have not been converted into training data yet.
- **The extractor depends on missing engine code.** `ReplayExtractor.ts` imports `./src/core/game/GameMap.ts` from the OpenFrontIO codebase, which is not vendored here. It currently stops right after that import as a debugging stub.
- **The training data needs cleaning.** The `land` mask stored in the extracted JSON (pictured above) also covers the ocean and large inland areas, so it is not a clean land/water mask.
- **The Python client's board is static.** `headless_play.py` never updates its internal board from game messages, so the model sees the same input every turn.
- **The model output is not meaningful yet.** On the synthetic board in `bot.ts`, and on the real Australia terrain above, v2's highest score lands on a map corner. That is an edge artifact, not a learned preference.
- The training notebook is not in the repo, and there are no tests or CI.

## Next steps

1. Export the models with dynamic height and width (or resample to 1500x2000) so the live bots actually use the policy.
2. Vendor or pin the OpenFrontIO engine, then run `ReplayExtractor.ts` over all 457 replays to get far more than 11 labelled moves.
3. Mask water and out-of-bounds tiles in the loss and at inference, so the argmax cannot pick a corner.
4. Wire the troop-ratio head into the TypeScript client and add `attack` targets chosen by the model.
5. Evaluate the bot on a local server: win rate and territory share against OpenFront's built-in bots.
6. Use the behaviour-cloned policy as the starting point for self-play reinforcement learning on the local server.

## Credits

- Game, map format and server: [OpenFrontIO](https://github.com/openfrontio/OpenFrontIO) and its contributors. OpenFront.io is their project. This repository only builds a client and models on top of their public protocol.
- Replays come from public OpenFront games, found through [frontplus.io](https://frontplus.io) and the public OpenFront API.
- Built with [ONNX Runtime](https://onnxruntime.ai), [PyTorch](https://pytorch.org), [ws](https://github.com/websockets/ws), [Playwright](https://playwright.dev) and [tsx](https://github.com/privatenumber/tsx).

## Author

**Samuel Gu** ([@SamHamMan7](https://github.com/SamHamMan7))

No license has been chosen for this repository yet.
