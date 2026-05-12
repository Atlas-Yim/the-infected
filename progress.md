# THE INFECTED — Build Progress

## Original prompt (from the user)

> Name: Build The Infected
>
> The user uploaded a file at `paste.txt` containing code so far from Claude for a browser game called "The Infected".
> Task: review the uploaded code, reconstruct it into a clean runnable browser game project, continue building it
> into a shareable playable version, and prepare it for deployment and GitHub publishing. Preserve the user's game
> concept/name. Build as a browser-playable game hosted from GitHub Pages or any static host. Avoid sandbox-hostile
> APIs (no localStorage, no alert/confirm/prompt, no pointer lock/fullscreen). Include `window.render_game_to_text()`
> and `window.advanceTime(ms)` hooks for testing. Run locally, do QA with Playwright, fix issues, init git.

## What was on disk

A single 1,124-line `paste.txt` containing an in-progress one-file HTML/CSS/JS game. The code already implemented:

- Isometric tile renderer with five themed worlds (City, Forest, Desert, Arctic, Cave) each with bespoke decor and floor details.
- Pixel-art character renderer for the player + five enemy archetypes (walker, sprinter, tank, dasher, spitter).
- Wave-based survival loop with auto-aim, manual aim, bullets, particles, floating damage numbers, enemy AI,
  collision against decoration objects, and an enemy "leash" that teleports stragglers near the player.
- A multi-tier upgrade shop gated by total kills.
- Mobile dual-joystick controls.
- A `localStorage` save/continue feature.

The code was broken in two ways:

1. **Smart-quote corruption.** The entire `<script>` block had been re-flowed through a system that converted
   ASCII `"`, `'`, `--` into Unicode `\u201c\u201d`, `\u2018\u2019`, `\u2013`. JS would not parse at all.
2. **`localStorage` use** — disallowed in this sandbox.

## Changes made

| Area | Change |
| --- | --- |
| Encoding | Replaced all curly quotes (`"`, `'`), en/em dashes, the Unicode minus, and non-breaking spaces with ASCII equivalents. Fixed two spots where the en-dash-to-hyphen conversion left a single `-` where a `--` post-decrement was intended (`G.upgrades[id]--`). Fixed two single-tilde `~` bit-flips that should have been double-`~~` floor operations in the enemy HP-bar draw. |
| Persistence | Removed `localStorage`. Replaced with an in-memory `__SAVE_MEM` object so save/continue works within a session but does not violate sandbox rules. |
| Pause | Added a full-screen `PAUSED` overlay (`#pauseOverlay`). `Esc` or `P` toggles pause; pressing `Esc` while the shop is open closes it. The main loop now runs but skips simulation while paused (canvas still re-renders so the overlay feels live). |
| HUD | Added `updateHUD()` calls in `_init` and after each enemy spawn — the HUD used to display stale numbers from the previous game-over after restarting. |
| Audio | Added lazy `WebAudio` procedural SFX (`shoot`, `hit`, `hurt`, `wave`, `death`, `buy`). Initializes only after a user gesture (mouse click / key press). Top-right `🔊 SOUND` button toggles mute (`window.__muted`). |
| Test hooks | Added `window.render_game_to_text()` returning a multi-line text snapshot including HUD stats, enemy-type histogram, and a small ASCII minimap centered on the player. Added `window.advanceTime(ms)` which steps the simulation in 16ms increments without animation frames. Added `window.__testStart(world, gun, wave)` to skip the menus for QA. |
| Misc | Exposed `G` via `Object.defineProperty(window,'G',...)` for in-page inspection. Fixed `toMenu()` to also hide the pause overlay. Added a UI mute toggle. Added `README.md` and this `progress.md`. |

The original concept, name (`THE INFECTED`), gameplay, art, enemy roster, shop tiers, and worlds are all preserved.

## How to run locally

```bash
cd the-infected
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` directly in any modern browser. There is no build step.

## QA performed (Playwright on Chromium)

| Test | Result |
| --- | --- |
| Page loads at `http://localhost:8765/index.html` with no `pageerror` or `console.error`. | ✅ |
| Title screen renders ("THE INFECTED", "WAVE SURVIVAL", five world buttons, NEW GAME). | ✅ (`qa_01_menu.png`) |
| World selection visibly highlights the chosen world. | ✅ (`qa_15_menu_cave_selected.png`) |
| `window.__testStart('city','ar',1)` skips menus and the game runs. | ✅ |
| `window.render_game_to_text()` returns HP, wave, kills, enemy histogram, and ASCII map. | ✅ |
| `window.advanceTime(2000)` advances the simulation; enemies move; bullets persist; returns `true` while running. | ✅ |
| Player movement via `WASD` changes `G.p.wx/wy`. | ✅ (verified `pos(0,0) → pos(0.9,0)` after holding `D`). |
| Clicking the canvas at an enemy's screen position kills an enemy: `kills 0 → 1`, gold and score increment. | ✅ |
| `Esc` shows the pause overlay; second `Esc` resumes; `P` works as a synonym. | ✅ (`qa_06_paused.png`) |
| `E` opens the shop, second `E` closes it. Shop displays tiered upgrades with kill gates. | ✅ (`qa_07_shop.png`) |
| Game-over screen appears when HP reaches 0 and shows wave/kills/score. | ✅ (`qa_04_gameover.png`) |
| All five worlds render with distinct palettes: City, Forest, Desert, Arctic, Cave. | ✅ (`qa_02_ingame.png`, `qa_10_forest.png`, `qa_16_desert.png`, `qa_19_arctic.png`) |
| Idle detection triggers the "THEY FOUND YOU!" dasher surge after ~3s of player inactivity. | ✅ (`qa_19_arctic.png`) |
| Layout responds to a 414×896 mobile viewport without overflow or broken UI. | ✅ (`qa_17_mobile_menu.png`, `qa_18_mobile_game.png`) |
| End-to-end run: title → world → weapon → "READY?" → wave 1 → game over → main menu. | ✅ |
| Page over a 10+ second simulated session: `0` page errors, `0` console errors. | ✅ |

Screenshots are saved alongside the project (`qa_01_menu.png` … `qa_19_arctic.png`).

## Known limitations / next steps

- **No persistence across reloads.** The save/continue flow is in-memory only by design (sandbox restriction). A future
  hosted build could re-enable `localStorage` with a feature flag.
- **Continue button on the title screen is currently never shown** (it only appears if `__SAVE_MEM` is populated, which
  requires playing at least one between-wave shop visit and then re-opening the page in the same JS context).
  If desired, the menu could be reshaped to remove the dormant `#continuebtn`.
- **Only two weapons** (Rifle, AR) are wired up despite the slot system supporting more. Adding shotgun / pistol /
  grenade-launcher entries to `WDEFS` and the gun-picker would slot in naturally.
- **Bomb-trap unlock costs 300 gold** and the only other trap is the spike — adding a sentry / wall / freeze trap
  would deepen mid-game decisions.
- **Procedural audio is functional but minimal.** Adding ambient drones per world and a low-pass-filtered "danger" layer
  when HP < 30% would dramatically improve atmosphere.
- **No accessibility pass.** Color-blind palette swaps and remappable keys would be a worthwhile next step.
- **`E` keyboard handler still fires while the menu is up** (no-op because there is no `G`, but the conditional could
  be tightened).
