# F-22A Raptor · Geiranger

**A 100% vibe-coded, single-player aerial combat game built with Three.js, WebGL and JavaScript.** Fly through Norway’s Geirangerfjord, pick one of 36 AI pilots and challenge them to a duel. The first hit decides it.

[![F-22A in chase view with both afterburners lit over Geirangerfjord](docs/screenshots/afterburner.jpg)](docs/screenshots/afterburner.jpg)

[Quick start](#quick-start) · [First duel](#your-first-duel) · [Screenshots](#screenshots) · [Controls](#controls) · [AI pilots](#how-the-ai-pilots-fly) · [Under the hood](#under-the-hood) · [Credits](#credits)

The game opens in free flight. You can follow the fjord, practice high-G turns or switch to the rear camera and watch the patrol pass. Weapons stay safe until you choose an opponent. Once you press **K**, only you and that pilot can fight. The rest of the formation keeps flying.

## Quick start

Download the repository as a ZIP, extract it and open [index.html](index.html) in a desktop browser. Keep the files together. Three.js, the aircraft model, sky textures and terrain data are bundled with the game.

For local development, run this from the repository root with Python 3 installed.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000) and select **Enter Airspace**. The game needs no package installation, build step, API key or backend.

> **First flight tip**  
> Press **Tab** for a view behind the jet. Use **A** or **D** to bank, then hold **W** briefly to pull through the turn. Roll the wings level before climbing away from the valley wall.

## Your first duel

1. **Pick a pilot.** Point the nose toward a patrol jet. The highlighted callsign shows who will receive your challenge. Press **K**.
2. **Build a lock.** Keep the opponent inside the targeting ring for two uninterrupted seconds. The tracking indicator fills and the beeps become a steady tone. A ridge between you and the target breaks the lock.
3. **Launch.** Press **F** or **M** when the HUD shows **LOCK**. The internal bay opens, the missile releases and the sight starts acquiring again.
4. **Watch the warning.** Press **X** for an infrared threat or **V** for a radar threat. A decoy can draw a missile away, but success depends on timing and flight conditions.
5. **Return to patrol.** A win earns **100 points**, clears the remaining projectiles and replenishes your loadout. If you’re hit or crash, press **Enter** to restart.

Every duel starts with guided missiles. You can finish an entire session without firing the backup cannon.

| System | Starting supply | In-game behavior |
| --- | ---: | --- |
| Guided missiles | 6 | The full rack reloads six seconds after the last launch. |
| Backup cannon | 480 rounds | Hold Space for short bursts. An empty magazine reloads in three seconds. |
| Infrared flares | 10 bursts | Each burst releases several pairs. High engine power reduces their effectiveness. |
| Radar chaff | 8 releases | Each release creates expanding clouds. The game rewards moving across the incoming missile’s path. |

## Screenshots

Captured from the WebGL build at **1440 × 810**. Select any frame to open the full-size image.

| Aircraft inspection | Glass cockpit |
| --- | --- |
| [![F-22A inspection view above the fjord on the launch screen](docs/screenshots/hangar.jpg)](docs/screenshots/hangar.jpg) | [![Cockpit with flight instruments, moving map and engine displays](docs/screenshots/cockpit.jpg)](docs/screenshots/cockpit.jpg) |
| Drag the aircraft on the start screen to inspect it from different angles. | The center map tracks nearby aircraft while the side screens show flight and engine data. |

| Target lock | Missile launch |
| --- | --- |
| [![Cockpit HUD showing a completed lock on a duel opponent](docs/screenshots/lock.jpg)](docs/screenshots/lock.jpg) | [![Chase camera following a guided missile launch](docs/screenshots/missile.jpg)](docs/screenshots/missile.jpg) |
| The sight marks the selected opponent and signals when a missile is ready. | Switch cameras during a duel to watch the missile leave the aircraft. |

| Banked turn | Flare burst |
| --- | --- |
| [![A banked F-22A with the fjord horizon tilted behind it](docs/screenshots/bank.jpg)](docs/screenshots/bank.jpg) | [![Bright infrared decoys separating from the aircraft](docs/screenshots/flares.jpg)](docs/screenshots/flares.jpg) |
| Hide the HUD to see how the horizon moves through a turn. | A staggered release sends burning decoys outward from both sides. |

### Looking back

[![Rear-view camera looking back at the Raptor and its flight path](docs/screenshots/rear.jpg)](docs/screenshots/rear.jpg)

Hold **B** to look back along your flight path. Release it to return to the previous camera.

## Controls

### Flight

| Key | Action |
| --- | --- |
| **W** or **↓** | Pitch up and climb |
| **S** or **↑** | Pitch down and dive |
| **A / D** or **← / →** | Roll left / right |
| **Q / E** | Yaw left / right |
| **Shift** | Increase throttle into afterburner |
| **Ctrl** or **Z** | Reduce throttle and apply the airbrake |
| **R** | Set military power, the highest throttle setting before afterburner |

### Combat and instruments

| Key | Action |
| --- | --- |
| **K** | Challenge the highlighted pilot |
| **F / M** | Fire a guided missile after lock |
| **Space** | Fire the backup cannon |
| **X / V** | Release flares / chaff |
| **Tab / C** | Toggle cockpit and chase views |
| **B** | Hold for rear view |
| **T** | Cycle the tactical map between 1, 2.5 and 5 km |
| **H** | Toggle the HUD. Critical warnings can bring it back. |
| **G** | Switch graphics quality |
| **P** | Pause or resume |
| **Enter** | Start, resume or restart |

Touch devices have on-screen controls for basic flight and combat. A keyboard gives access to every command. The game pauses when the browser window loses focus.

## Reading the cockpit

- **Left display — flight.** The artificial horizon shows bank and pitch. Airspeed is in knots, altitude in feet and **AGL** is the distance above the ground directly below you. Watch AGL as the terrain rises.
- **Center display — navigation.** The map rotates with your heading. It shows terrain, nearby traffic, your selected opponent and incoming missiles. Press **T** to zoom out when a target leaves the display.
- **Right display — engines.** Monitor engine power, nozzle angle, throttle and weapons-bay position. The engines take time to respond to a throttle change.

## How the AI pilots fly

All 36 bots run locally in JavaScript. The game uses steering rules and vector math to decide where each pilot flies and when to fire. When you press **K**, the selected pilot switches from patrol to combat. The other 35 keep flying their routes.

### From patrol to pursuit

- **Patrol.** Each jet follows a gently curving course at its own cruise speed. A sine wave varies its target altitude by up to 95 metres. Jets stay at least 115 metres above the ground during patrol and reposition when they drift more than 3.9 km from you.
- **Interception.** Your opponent estimates where you’ll be by adding your velocity multiplied by a look-ahead time of `range / 1150` to your current position. At 1,150 metres, it aims one second ahead. When you fly across its nose, you can see it turn to cut you off.
- **Evasion.** When a missile targeting the bot comes within 640 metres, the pilot can break away. Its maximum turn rate rises from about 26° to 70° per second. The bot also changes course inside 330 metres to avoid flying straight into you.
- **Terrain avoidance.** During a duel, the pilot checks ground height 360 metres ahead. If clearance falls below 245 metres, it steers upward. The aircraft banks into each turn as its heading changes.

### When the bot fires

The bot compares its heading with the predicted intercept direction using a dot product. A score of 1 means perfect alignment. Both weapons also require a clear line of sight over the terrain.

| Weapon | Firing conditions |
| --- | --- |
| Guided missile | Alignment above 0.78, range beyond 680 metres and inside the current launch limit. After firing, the bot waits at least 12 seconds before launching again. |
| Backup cannon | Alignment above 0.991 and range under 350 metres. The bot fires in short bursts with a small amount of shot spread. |

**Flying tip.** A ridge can block the opponent’s next shot, but it also breaks your own lock. Use the gap between missile launches to turn back toward the opponent and reacquire.

## Under the hood

The simulation runs in [flight.js](flight.js). The game separates flight dynamics from rendering, so the same duel rules work in both graphics modes.

| Component | Implementation |
| --- | --- |
| Flight dynamics | `dynamics()` integrates velocity separately from aircraft orientation. Air density, angle of attack, lift, drag, thrust, gravity and nozzle deflection affect the flight path. |
| Patrol and duels | `patrolMove()`, `pick()` and `challenge()` keep traffic moving and select one visible opponent. `finishDuel()` returns the game to patrol. |
| Guidance | `seek()` updates missile direction with a limited turn rate. `countermeasures()` moves decoys, while `projectiles()` checks the distance traveled between simulation steps for hits. |
| Terrain | The elevation grid feeds the visible mountains, tactical map, terrain collision checks and line-of-sight tests. The edges blend together for continuous flight. |
| Rendering | Three.js r160 and custom GLSL shaders draw the aircraft, terrain, water and sky. The high-detail pass adds dynamic shadows, bloom and exhaust distortion. |
| Displays and sound | Canvas 2D draws the HUD and live cockpit screens. The Web Audio API synthesizes engine noise, lock tones, gunfire and explosions. |

The flight model is tuned for play. The aircraft performance, cockpit layout and seeker behavior are approximations. This is a single-player game with AI traffic and session-only scoring.

## Repository layout

| Path | Contents |
| --- | --- |
| [index.html](index.html) | Start screen, controls, credits, touch buttons and script loading |
| [styles.css](styles.css) | Responsive layout, controls, dialogs and menu styling |
| [flight.js](flight.js) | Simulation, renderers, input, audio and embedded 3D assets |
| [three.min.js](three.min.js) | Local copy of Three.js r160 |
| [fjord.jpg](fjord.jpg) | Loading background |
| [docs/screenshots/](docs/screenshots/) | Full-resolution gameplay captures |
| [docs/THREE-LICENSE.txt](docs/THREE-LICENSE.txt) | License for the bundled Three.js library |

## Performance and troubleshooting

| Symptom | What to check |
| --- | --- |
| The game shows **Canvas HD** | WebGL 2 was unavailable. The fallback uses simpler terrain, aircraft and cockpit rendering. Enable hardware acceleration and reload for the full WebGL view. |
| Frame rate drops over the mountains | Press **G** for Performance mode. It reduces render resolution and terrain detail and disables the high-detail shadow and lens passes. |
| A missile won’t launch | Check that you started a duel, the target is visible, the lock is complete and the missile count is above zero. |
| A keyboard shortcut interrupts flight | Use **Z** for braking and **C** for chase view if the browser intercepts Ctrl or Tab. |
| The page loads without the game | Extract the whole ZIP first. Verify that the JavaScript and CSS files are beside `index.html`, then try the local server above. |

## Credits

- **Aircraft** — [F-22 Raptor by Halcyon Studio](https://studio.halcyons2.com/models/f22-raptor). Adapted for flight with the landing gear removed and moving surfaces separated.
- **Sky and materials** — [Sunflowers (Pure Sky)](https://polyhaven.com/a/sunflowers_puresky) and [Aerial Rocks 02](https://polyhaven.com/a/aerial_rocks_02) from Poly Haven.
- **Rendering** — [Three.js](https://threejs.org/), distributed under the [MIT license](docs/THREE-LICENSE.txt).
- **Terrain** — [Mapzen Terrain Tiles](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) via AWS. The elevation grid was resampled and its edges blended for continuous flight.

<details>
<summary>Terrain data attribution</summary>

Norway terrain data © Kartverket. Europe terrain data produced using Copernicus data and information funded by the European Union — EU-DEM layers. ArcticDEM terrain data DEM(s) were created from DigitalGlobe, Inc., imagery and funded under National Science Foundation awards 1043681, 1559691, and 1542736. Global ETOPO1 terrain data from the U.S. National Oceanic and Atmospheric Administration. Global GMTED2010 and SRTM terrain data courtesy of the U.S. Geological Survey.

</details>
