# THE INFECTED

A browser-based isometric wave-survival horror game. Survive endless waves of infected across five themed worlds, earn gold, buy upgrades, and rack up kills.

**100% static HTML/CSS/JS.** No build step, no backend, no dependencies. Just open `index.html` or host the folder on any static server (GitHub Pages, Netlify, S3, etc.).

## Play locally

```bash
cd the-infected
python3 -m http.server 8000
# then visit http://localhost:8000
```

…or just open `index.html` directly in a browser.

## Controls

**Desktop**
- `WASD` / arrow keys — move
- Mouse — aim
- Left mouse — shoot (hold for auto fire with the AR)
- `1` / `2` — switch weapon
- `T` — toggle trap placement
- `E` — open/close shop
- `ESC` / `P` — pause / resume

**Mobile**
- Left thumb stick — move
- Right thumb stick — aim and shoot (drag-and-release for the bolt-action rifle, hold for the AR)
- 🛒 / 🪤 buttons — open shop / select trap

## Game loop

1. Pick a world (City, Forest, Desert, Arctic, or Cave).
2. Pick a weapon (Rifle = hard-hitting semi-auto, AR = automatic).
3. Each wave spawns more and faster infected.
4. Killing infected drops gold and score.
5. Between waves, the shop opens — upgrade HP / damage / speed / fire rate / regen / unlock the bomb trap.
6. If you stop moving the dashers come hunting.
7. Die → Game Over screen with stats → back to menu.

## Enemy types

| Type     | Behavior                                                  |
|----------|-----------------------------------------------------------|
| Walker   | Slow shambler, balanced HP/damage                         |
| Sprinter | Low HP, very fast melee rusher                            |
| Tank     | High HP, slow, heavy contact damage                       |
| Dasher   | Charges in short bursts; also appears as “idle surge”     |
| Spitter  | Stays at range and fires toxic projectiles                |

## Test / debug hooks

The page exposes two helpers for automated QA:

- `window.advanceTime(ms)` — advance the game simulation by `ms` milliseconds in fixed 16ms steps. Returns `true` if it ran (game must be running and not paused).
- `window.render_game_to_text()` — returns a multi-line ASCII snapshot of the current world (HUD stats + a small map centered on the player).
- `window.__testStart(world, gun, wave)` — convenience hook used by Playwright tests to skip the menus, e.g. `window.__testStart('city','ar',1)`.

## Notes

- **No localStorage / sessionStorage.** Save/continue is kept in memory only — refreshing the page resets the run. This keeps the game sandbox-safe.
- **No pointer lock or fullscreen.** Works inside iframes.
- Procedural audio uses the WebAudio API and only initializes after the first user gesture. Toggle the 🔊/🔇 button in the top-right to mute.
