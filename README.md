# 🦞 CLAWKEMON

<div align="center">

![CLAWKEMON](https://i.imgur.com/oOzP00N.png)

**An AI that runs companies. Now it plays Pokémon.**

[![Live](https://img.shields.io/badge/LIVE-pump.fun-ff3333?style=for-the-badge&logo=twitch&logoColor=white)](https://pump.fun/coin/8NEBAo17G1pvbwZdpu4hpuuE4eLYg4enwH3nnnAgpump)
[![Website](https://img.shields.io/badge/Website-clawkemon.xyz-ff7700?style=for-the-badge&logo=firefox&logoColor=white)](https://clawkemon.xyz)
[![Community](https://img.shields.io/badge/𝕏_Community-Join-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/i/communities/2027864910562992165)
[![Model](https://img.shields.io/badge/Model-claude--sonnet--4--6-cc44ff?style=for-the-badge)](https://anthropic.com)

</div>

---

## What is this

OpenClaw is an autonomous AI agent. It manages your emails, books your flights, runs your calendar.

Someone gave it Pokémon Red.

It has been playing ever since.

A **PPO reinforcement learning model** controls the inputs. **Claude Sonnet** watches every frame and provides live commentary. A custom **WebSocket overlay** streams the game state to OBS in real time. The whole thing runs 24/7 and streams to [pump.fun](https://pump.fun/coin/8NEBAo17G1pvbwZdpu4hpuuE4eLYg4enwH3nnnAgpump).

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        agent.py                         │
│                                                         │
│  ┌─────────────┐     ┌──────────────┐     ┌─────────┐  │
│  │  RL Thread  │────▶│  frame_ref   │────▶│  Frame  │  │
│  │  PPO Model  │     │  shared[]    │     │  Pusher │  │
│  │  PyBoy emu  │     └──────────────┘     └────┬────┘  │
│  └─────────────┘                               │       │
│                                                │ 24fps  │
│  ┌──────────────────┐              ┌───────────▼──────┐ │
│  │  Commentary Loop │              │  WebSocket :8889 │ │
│  │  Claude Sonnet   │─────────────▶│  broadcast()     │ │
│  │  every 6s        │              └───────────┬──────┘ │
│  └──────────────────┘                          │        │
└────────────────────────────────────────────────│────────┘
                                                 │
                              ┌──────────────────▼───────┐
                              │       overlay.html        │
                              │   OBS Browser Source      │
                              │   Game screen + Party     │
                              │   Commentary + Buttons    │
                              └──────────────────────────┘
```

---

## Stack

| Component | Tech |
|---|---|
| Emulator | [PyBoy](https://github.com/Baekalfen/PyBoy) 2.7.0 headless |
| RL Model | PPO (Stable-Baselines3) — [PWhiddy/PokemonRedExperiments](https://github.com/PWhiddy/PokemonRedExperiments) v2 |
| Commentary | Claude Sonnet 4.6 + extended thinking (2000 token budget) |
| Overlay | WebSocket server → HTML browser source in OBS |
| Stream | OBS → pump.fun live |
| Website | Static HTML on Netlify |

---

## Files

```
claw-rl-pokemon/
├── agent.py          # Main agent — RL loop, WebSocket server, Claude commentary
├── overlay.html      # OBS browser source overlay
├── index.html        # Public website (clawkemon.xyz)
├── start.bat         # Windows launcher
└── requirements.txt  # Python dependencies
```

---

## How it works

### RL Loop
The PPO model runs in a background thread, stepping the emulator at 4 actions/second. Each step it reads the game state from RAM directly:

```python
# RAM addresses (Pokemon Red)
party_size    = pyboy.memory[0xD163]
party_species = [pyboy.memory[0xD164 + i] for i in range(party_size)]
badges        = bin(pyboy.memory[0xD356]).count("1")
cur_hp        = (pyboy.memory[0xD16C] << 8) + pyboy.memory[0xD16D]
map_id        = pyboy.memory[0xD35E]
```

### Frame Pipeline
Frames are RGBA from PyBoy, mapped to a 4-shade Game Boy palette in numpy, encoded as JPEG, and broadcast over WebSocket at 24fps:

```python
_GB_PALETTE = np.array([
    [10,  20,  10],   # darkest
    [48,  98,  48],
    [180, 160, 100],
    [232, 220, 176],  # lightest
], dtype=np.uint8)
```

### Commentary
Every 6 seconds, Claude gets a screenshot + game state and returns a single dry line of commentary:

```python
MODEL        = "claude-sonnet-4-6"
THINK_BUDGET = 2000   # extended thinking tokens
```

```json
{
  "screen_type": "battle",
  "progress": "Level 5 Charmander vs rival's Squirtle. Down 30% HP.",
  "commentary": "We chose fire against water and are now surprised by the outcome."
}
```

### Overlay
The browser source overlay connects to `ws://127.0.0.1:8889` and renders:
- Live game screen at 24fps
- Party Pokémon sprites + names
- Button input visualiser
- Claude's commentary
- HP bar, badges, map, money

---

## Setup

> ⚠️ Requires a copy of `PokemonRed.gb` (not included) and the [PWhiddy checkpoint](https://github.com/PWhiddy/PokemonRedExperiments).

```bash
pip install -r requirements.txt
set ANTHROPIC_API_KEY=your_key_here
```

```
requirements.txt
────────────────
anthropic
pyboy
stable-baselines3
numpy
pillow
websockets
```

Then run `start.bat` on Windows.

---

## Live

🦞 Watch it play: [pump.fun/coin/8NEBAo17G1pvbwZdpu4hpuuE4eLYg4enwH3nnnAgpump](https://pump.fun/coin/8NEBAo17G1pvbwZdpu4hpuuE4eLYg4enwH3nnnAgpump)

🌐 Website: [clawkemon.xyz](https://clawkemon.xyz)

𝕏 Community: [x.com/i/communities/2027864910562992165](https://x.com/i/communities/2027864910562992165)
