# 🎅 Run Santa Run — Escape from Krampus!

## ▶️ [Play it live!](https://ludecan.github.io/run_santa_run/)

**https://ludecan.github.io/run_santa_run/**

A festive endless runner (Subway Surfers style) where Santa flees on his sleigh through a snowy Christmas village while **Krampus** chases him from behind. Dodge obstacles, collect gifts, grab power-ups, and don't let the beast catch you — or you'll get carried off in a capture cutscene.

Everything is drawn and synthesized in code: no assets, no libraries, no network needed after load. Works on desktop and mobile, even offline.

## 🕹️ Controls

| Action | Keyboard | Touch |
|---|---|---|
| Change lane | ← → / A D | swipe left/right |
| Jump | ↑ / W / Space | swipe up |
| Duck (hold) | ↓ / S | swipe down (auto 1 s) |
| Pause | P / Esc | — |
| Mute | M | 🔊 icon (click) |
| Start / retry | Space / Enter / R | tap or click |

## 🎁 What you'll find

- **Krampus as your health bar**: crashes let him close in; the candy cane pushes him back. At 100% he grabs you.
- **Obstacles**: jump low ones (snow fences, coal sacks, log piles), duck under high ones (pine arches, lantern garlands), change lane around blockers (ice walls).
- **Power-ups**: super sleigh (flight + magnet), Rudolf (the reindeer flies out to fetch gifts), candy cane (scares Krampus), rocket (turbo + smashes obstacles).
- **4 themed zones** that loop as you run: Village Outskirts, Pine Forest (aurora boreal), Frozen River (icy roads), Mountain Town (snowy peaks). Each has its own chiptune track.
- **Give gifts to sad neighbors** as you pass by for bonus points.
- **Combos & high score** saved locally.

## 🚀 Run it locally

Just open `index.html` in any modern browser — that's it. It's a single self-contained file.

```bash
# optional, but handy for local dev:
python -m http.server 8000
# then visit http://localhost:8000
```

## 🛠️ Tech

- Single-file HTML5 Canvas 2D game (~73 KB), pseudo-3D projection, painter's algorithm.
- 100% procedural audio (Web Audio API): music and SFX generated at runtime.
- `localStorage` for high score and mute preference.
- Console debug hooks: `__santaDebug.krampus(v)`, `__santaDebug.power('sleigh'|'rudolf'|'rocket')`, `__santaDebug.state()`.

See [GDD.md](GDD.md) for the full (Spanish) game design document.
