# Wind-Up Derby

A 1950s clockwork tin-toy racing game on an oversized wooden tabletop. The whole game is one file, `index.html`: Three.js from a CDN plus the Web Audio API. Every mesh, texture, sound effect and the ragtime music is generated in code at runtime. There are no asset files.

## Play

- Open `index.html` in a browser (it needs internet once to fetch Three.js), or
- serve the folder: `python3 -m http.server 8000`, then open <http://localhost:8000>.

| | Desktop | Touch |
|---|---|---|
| Gas | W / ↑ | GAS |
| Brake / reverse | S / ↓ | BRAKE |
| Steer | A D / ← → | ◀ ▶ |
| Wind spring | Space (tap rapidly) | WIND (big brass button) |
| Pause | P / Esc | II (top right) |

Menu options (remembered in `localStorage`): Music, Sound FX, **Casual: no wind-up**, and **Scenery**: Playroom, Space, Garden, Winter Night or Random (a different one each race). Scenery only changes the look; the race plays the same.

## Rules in short

- 3 laps against 4 AI rivals with different personalities.
- **Spring tension** drains with speed and crashes. Tap WIND at any time, even while driving and turning. The glowing pit tiles wind 2× faster.
- Stop tapping in the **85–95%** band for a boost. Going over **100%** snaps the spring and stalls you for 3 seconds.
- **Tin Integrity** (HP) drops on impacts. At 0 the gears blow out and the car auto-winds and respawns after 1.5 seconds.
- Hazards: a swinging pendulum clock, rolling marbles, sippy cups, stray pencils, pushable coins and cardboard ramps.
- Orange chevron **boost pads** (half the road wide) give a short burst of speed.
- **Casual mode**: springs stay full. There's no winding, no snapping and no wind boost, and the spring gauge and WIND button are hidden.

## Mobile / app packaging

The game is already mobile-ready: safe-area insets, multi-touch buttons, no zoom or long-press, a screen wake lock, a generated PWA manifest and icon, and it pauses and goes quiet when sent to the background.

To build it as an app with Capacitor:

```sh
mkdir -p www/lib && cp index.html www/
curl -L -o www/lib/three.module.min.js https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.min.js
npx cap init "Wind-Up Derby" com.example.windupderby --web-dir=www
npx cap add android && npx cap add ios && npx cap sync
```

With `lib/three.module.min.js` next to the HTML the game runs fully offline. The loader tries `./lib` first when served over http(s) or inside an app web view. It skips `./lib` on `file://`, where browsers block module imports.

## Debugging

`window.__game` exposes the running `Game` instance in the browser console, for example `__game.player.tension = 100` or `__game.state`.

## Project docs

Architecture, conventions and workflow notes for contributors and AI sessions live in `.kiro/steering/`.
