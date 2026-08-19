# Astro Strike 🚀

A 2D space shooter: you are an astronaut fighting alien spaceships. Survive all 6 waves
(including the Mother Ship boss), then spend your credits on permanent character upgrades.

## Run it

```bash
cd "C:\Users\Student\Documents\GitHub\a"
python -m http.server 8765
```

Then open http://127.0.0.1:8765/index.html

> The HTTP server is required — the background music (`audio/orbit-glass.mp3`) is loaded
> with `fetch()`, which fails on `file://`.

## Controls

| Key | Action |
|---|---|
| WASD / Arrows | Move |
| Mouse | Aim |
| Hold click / Space | Shoot |
| 1 / 2 / 3 | Pick character (on select screen) |
| Enter | Launch (after picking) |
| P / Esc | Pause |
| M | Mute (music + SFX) |

## Gameplay

- Pick 1 of 3 characters — you can't launch without picking:
  - **Cosmo** — balanced explorer (uses the character sprite image)
  - **Bront** — heavy assault: high HP, big damage, slower fire
  - **Zippy** — speedy striker: rapid fire, thin armor
- 6 waves: drones, fighters, UFOs, and the Mother Ship boss.
- Power-ups: +HP, shield, rapid fire, screen bomb, credits.
- Credits bank on every kill/wave — spend them in the UPGRADES shop (permanent):
  Hull Plating, Plasma Rounds, Gyro Stabilizer, Jetpack Thrusters, Energy Shield,
  Multi-Barrel, Credit Scanner, Nano Repair.

## Files

- `index.html` — the whole game (single file, canvas 2D, Web Audio synth SFX)
- `audio/orbit-glass.mp3` — background music (loops, starts on first input)
