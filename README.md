# OmniCommander Elite Ecosystem

An experimental local-LLM agent orchestration toolkit: Python scripts that coordinate locally hosted models (via Ollama), a small dashboard, a swarm runner, and Android build tooling, with run logs and a model inventory kept in the repo.

## What's inside

- `omni_elite.py`, `omni_final.py`, `omni_dash.py` — the main orchestration and dashboard scripts.
- `omni_elite_swarm.py` — the swarm runner.
- `dashboard.py` — dashboard entry point (logs in `dashboard.log`).
- `omni_test.py` — test/exercise script.
- `model_inventory.md` — the inventory of local GGUF models the setup uses.
- `launch_elite.sh`, `push_notify.sh`, `setup_build_tools.sh` — launcher and utility scripts.
- `deploy/` — deployment and Android build work (Buildozer spec, agent scripts, server, build logs and reports).
- `project_memory.log`, `cron_log.txt` — run history.

## Tech

Python (asyncio, aiohttp), Ollama (local models), Buildozer (Android packaging).

## Status

Personal research/experiment snapshot, preserved with its logs. Paths and model locations in `model_inventory.md` refer to the author's machines.
