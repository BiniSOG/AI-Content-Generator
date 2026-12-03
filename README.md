# The Smoke Still Finds Me: an AI short film and the pipeline that makes it

This repo holds a 60–90 second short film and the code that makes it. The film is narrated in Amharic, with English subtitles, an original ducked score and an AI end card, exported in 16:9 and 9:16. **One file, `storyboard.json`, is the contract between every stage.** Each stage reads it, writes its outputs, and caches them by a hash of its inputs. Changing one shot regenerates only that shot.

```
storyboard.json ─► validate ─► script ─► narration ─► keyframes ─► shots ─► music ─► assemble ─► film_16x9.mp4
   (contract)     (schema)   (Gemini)  (Gemini TTS)  (FLUX/CF)  (Wan/FFmpeg) (ACE-Step) (FFmpeg)    film_9x16.mp4
```

## The film

*The Smoke Still Finds Me* is a short, gentle film of about 75 seconds, painted in a warm hand-made gouache style: ochre, terracotta and deep green, soft morning light, visible paper grain. A woman's voice narrates it in Amharic, with English subtitles. Under the voice, a quiet score of plucked strings and soft hand drum drops lower whenever she speaks.

The film opens on an Ethiopian highland village at dawn, with round thatched houses, eucalyptus trees and mist on the hills, and a thin line of smoke rising from one home. Inside, we meet Etenesh, an elderly grandmother in a white netela shawl, roasting green coffee beans over charcoal the way her mother taught her. A close-up shows the beans darkening and crackling, "like they are laughing". She carries the smoking pan to her ten-year-old granddaughter, Liya, who leans in with her eyes closed to greet the smoke.

The middle of the film slows down on details. Old hands grind the beans in a wooden mortar, hands "that had done this ten thousand times". Coffee pours in a high thin stream from a black clay jebena into small cups: the first cup, abol, "strong, like the morning". Then the turning point comes. Etenesh places the jebena in Liya's small hands and guides them, telling her, "Slowly. Coffee is not about the coffee." A wide shot gives the answer: neighbours sitting in a circle with their cups, talking and laughing. "It is about who comes to sit with you."

The last shot moves to the present. In a small kitchen far from home, a pan of coffee smokes on the stove beside an empty wooden stool, with the grandmother's folded shawl resting on it. The narrator, now grown, says the smoke still finds her every morning, "and so does she." The film ends on a card that reads **Made with AI** and names the tools used.

The film is made for young people who live far from their family's home town, to leave them with the urge to reach out to a grandparent. Etenesh and Liya are fictional, and the voice is a stock synthetic voice, not a cloned one. Each shot's purpose is written in `storyboard.json` (`shots[].reason`) and in [DESIGN.md](DESIGN.md).

## Quick start (from a clean clone)

You need **Python 3.10+**, **FFmpeg** on your PATH, and free accounts with Google AI Studio and Cloudflare. Kaggle is optional and only needed for the GPU stages.

```bash
git clone https://github.com/BiniSOG/AI-Content-Generator.git
```
```bash
cd AI-Content-Generator
```
```bash
pip install -r requirements.txt
```
```bash
cp .env.example .env
```
Then put your keys in `.env`.
```bash
python run.py smoke
```
This makes one call per provider and logs each to `runs.jsonl`.
```bash
python run.py film
```
This is the whole pipeline in **one command**. `make film` does the same thing.

The outputs land in `outputs/final/film_16x9.mp4`, `outputs/final/film_9x16.mp4` and `outputs/final/subtitles_en.srt`.

To install FFmpeg on Windows: `winget install Gyan.FFmpeg`. On macOS: `brew install ffmpeg`. On Ubuntu: `sudo apt install ffmpeg`.

## Commands

| Command | What it does |
|---|---|
| `python run.py validate` | Validates `storyboard.json` against `schema/storyboard.schema.json` plus the cross-field rules. This also runs automatically before every stage. |
| `python run.py smoke` | Makes one tiny call to each provider and checks that the model IDs exist for your key. |
| `python run.py radio-cut` | Narration over placeholder or chosen music on black, with subtitles. This is the first prototype. |
| `python run.py keyframes --ref-only` | Generates the character reference sheets only, so you can approve them before any keyframes. |
| `python run.py <stage> [--only s03,s04]` | Runs one stage: `script`, `narration`, `keyframes`, `shots`, `music` or `assemble`. |
| `python run.py status` | Shows per shot whether the narration is cached, whether the keyframe and Wan clip exist, and the reason for the shot. |
| `python run.py kaggle-pack` | Zips the inputs for the Kaggle GPU notebook. See [kaggle/README.md](kaggle/README.md). |
| `python run.py experiments [--only e07]` | Runs the controlled experiments recorded in EXPERIMENTS.md. |
| `python run.py costs` | Rebuilds the measured table in COSTS.md from `runs.jsonl`. |
| `python tests/test_offline.py` | An offline end-to-end test with faked model calls that also checks caching. |

## Changing one shot

Edit one `narration.en` line or one `image_prompt` in `storyboard.json`, then run:

```bash
python run.py film
```

The run summary lists what was regenerated, for example `narration s04`. `runs.jsonl` gains exactly one new model-call line per regenerated item. Everything else is a cache hit.

## What it costs

The film costs **$0** on free tiers: the Gemini API free tier, Cloudflare Workers AI's daily allowance and Kaggle's weekly GPU quota. Measured latency, GPU minutes and the list-price equivalent are in [COSTS.md](COSTS.md). A typical full run is about 40 API calls plus about 20–60 Kaggle GPU minutes.

## Repository map

| Path | Contents |
|---|---|
| `storyboard.json` | Shots, durations, prompts, seeds, the reason for each shot, narration, music cues, model IDs |
| `schema/` | JSON Schema for the storyboard |
| `pipeline/` | One module per stage, plus `common.py` (caching, retries, logging) and `providers.py` (API clients) |
| `kaggle/` | GPU stages for ACE-Step 1.5 and Wan 2.2, which use the same storyboard and log format |
| `runs.jsonl` | One line per model call: model, params, seed, latency, status, attempts, cost |
| `outputs/` | Generated references, keyframes, narration, shots, music, experiments and final films |
| [DESIGN.md](DESIGN.md) | Audience, intent, both user tests and what changed |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Stages, contracts, caching, failure handling |
| [EXPERIMENTS.md](EXPERIMENTS.md) | Entries in the form hypothesis → change → result |
| [FAILURES.md](FAILURES.md) | What broke, what was tried, what fixed it |
| [COSTS.md](COSTS.md) | Measured latency and GPU minutes per stage, plus the list-price equivalent |
| [ETHICS.md](ETHICS.md) | Consent, licences, labelling plan |

## Secrets

Keys live only in `.env`, which is gitignored. `.env.example` lists the names. Nothing in `runs.jsonl` contains a key.
