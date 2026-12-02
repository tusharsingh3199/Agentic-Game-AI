# Agentic-GameAI-i9

An experimental Python project that tests how language models perform across increasingly difficult game environments. Each tier converts live game state into a prompt, sends it to an OpenAI-compatible LLM, validates the response, and executes the resulting action or plan.

The Pygame interface shows the board and the latest model response, while JSONL logs record prompts, decisions, outcomes, and latency for later analysis.

## Features

- Text-based state serialization for grid and arcade environments
- OpenAI-compatible model configuration
- Strict action and plan parsing with fallback behavior
- Pygame visualization for every tier
- JSONL experiment logging
- Shared environment, LLM, logging, and rendering modules
- Progressive experiments: state perception, spatial reasoning, planning, real-time control, and competition

## Implemented tiers

| Tier | Game | Agent capability tested | Script |
|---|---|---|---|
| 0 | FrozenLake | Basic state perception and single-step action selection | `tiers/Frozenlake.py` |
| 1 | Snake | Spatial reasoning, food seeking, and collision avoidance | `tiers/Snake.py` |
| 2 | Sokoban | Multi-step planning and recovery from blocked or stuck positions | `tiers/Sokoban.py` |
| 3 | Breakout | Real-time hybrid control with LLM strategy and fast reflex logic | `tiers/Breakout.py` |
| 5 | Four-snake arena | Concurrent planning, opponent awareness, and multi-agent decision-making | `tiers/SnakeIO.py` |

There is no separate Tier 4 implementation in the current repository.

## Project structure

```text
Agentic-GameAI-i9/
├── core/
│   ├── llm.py          # OpenAI-compatible client and retry logic
│   ├── logger.py       # JSONL run logger
│   └── viewer.py       # Shared Pygame rendering helpers
├── envs/
│   ├── arena.py        # Four-snake competitive arena
│   ├── breakout.py     # Atari Breakout state and perception wrapper
│   ├── frozenlake.py   # FrozenLake wrapper
│   ├── snake.py        # Single-snake environment
│   └── sokoban.py      # Sokoban wrapper and solver
├── tiers/
│   ├── Frozenlake.py
│   ├── Snake.py
│   ├── Sokoban.py
│   ├── Breakout.py
│   └── SnakeIO.py
├── logs/               # Generated JSONL logs
├── requirements.txt
└── README.md
```

## Requirements

- Python 3
- Gymnasium
- OpenAI Python SDK
- python-dotenv
- Pygame
- NumPy
- gym-sokoban
- Atari support through `gymnasium[atari]`

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/tusharsingh3199/Agentic-GameAI-i9.git
cd Agentic-GameAI-i9
```

Create and activate a virtual environment on Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks virtual-environment activation, allow local scripts for the current process:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## LLM configuration

Create a `.env` file in the repository root:

```env
LLM_API_KEY=your_api_key
LLM_BASE_URL=https://api.example.com/v1
LLM_MODEL=your_model_name
```

The variables are read by `core/llm.py`:

- `LLM_API_KEY`: API authentication key
- `LLM_BASE_URL`: OpenAI-compatible API base URL
- `LLM_MODEL`: model identifier

`.env` is ignored by Git. Do not commit API keys or credentials.

The client uses a short temperature setting and retries failed requests three times with increasing delays.

## Running an experiment

Run scripts from the repository root so their relative imports and `logs/` output work correctly.

### FrozenLake

```bash
python tiers/Frozenlake.py
```

The model returns `ACTION: LEFT`, `RIGHT`, `UP`, or `DOWN`. Invalid replies are replaced with a random valid action.

### Snake

```bash
python tiers/Snake.py
```

The model receives the board, score, nearby tile information, and recent moves. It returns `ACTION: UP`, `DOWN`, `LEFT`, or `RIGHT`.

### Sokoban

```bash
python tiers/Sokoban.py
```

The model proposes short plans using `PLAN: UP, LEFT, DOWN`. The environment executes one move at a time and reports blocked moves or corner deadlocks for replanning.

### Breakout

```bash
python tiers/Breakout.py
```

Breakout separates high-frequency reflex control from slower LLM strategy:

- the reflex layer moves the paddle toward the predicted ball position
- the LLM chooses `AIM: LEFT`, `CENTER`, or `RIGHT`
- model requests run in a background thread so the game can continue

### Snake arena

```bash
python tiers/SnakeIO.py
```

Two snakes use LLM planning, while the other two use rule-based food seeking or hunting. The agents share a 20x20 board and compete for length and survival.

The LLM can return a compressed plan such as:

```text
PLAN: UP 4, LEFT 3, DOWN 2
```

Plans are cut short when a crash or nearby rival requires replanning.

## How the agent loop works

1. Convert the environment state into text or structured observations.
2. Build a prompt containing rules, state, history, and an exact response format.
3. Send the prompt to the configured LLM.
4. Parse and validate the response.
5. Apply a fallback or replanning policy when needed.
6. Execute the action in Pygame and the environment.
7. Log the prompt, reply, parsed command, outcome, and latency.

## Logging

Each run creates a timestamped JSONL file in `logs/`, for example:

```text
logs/tier5_arena_<timestamp>.jsonl
```

Logs contain tier-specific fields such as:

- game or episode number
- step count
- prompt and raw model reply
- parsed action or plan
- validity of the reply
- reward or environment status
- model latency

The `logs/` directory is ignored by Git.

## Environment controls

Most scripts use Pygame and automatically open a window. Close the window at any time to exit. Timing, episode limits, drawing, model calls, and fallback behavior are controlled by constants near the top of each tier script.

## Troubleshooting

### `LLM_API_KEY` or model errors

Check `.env`, confirm that `LLM_BASE_URL` is an OpenAI-compatible endpoint, and verify that `LLM_MODEL` is valid for that provider.

### Gymnasium Atari errors

Reinstall dependencies and make sure your Python environment supports `gymnasium[atari]`:

```bash
python -m pip install --upgrade gymnasium ale-py
python -m pip install "gymnasium[atari]"
```

### gym-sokoban import errors

Install the Sokoban dependency explicitly if it was not installed from `requirements.txt`:

```bash
python -m pip install gym-sokoban
```

### Pygame does not open

Verify Pygame installation and ensure the script is running in a graphical desktop session rather than a headless terminal.

## Configuration ideas

- Add a command-line interface for tier and environment selection
- Add repeatable benchmark settings to all tiers
- Export win rate, average score, invalid reply rate, and latency metrics
- Replace random fallbacks with deterministic safety policies
- Add persistent memory for long-horizon games
- Add result comparison between multiple models

## License

No license has been specified for this repository. Add a license file before distributing or publishing derivative work.
