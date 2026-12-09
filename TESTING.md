# Testing report

**Environment:** headless Chromium (Playwright) with software WebGL (SwiftShader), TypeScript strict type-check (`tsc --noEmit`, 0 errors),
`vite build` (succeeds). Software rendering is far slower than a GPU, so gameplay logic was tested by stepping the simulation
directly (`game.step(dt)`) with rendering stubbed, plus real-render screenshots at low settings.
**Not tested:** physical Android devices, real GPUs/frame rates, audio output (WebAudio runs but cannot be heard in headless), long play sessions.

## Verified working
| Area | Result |
|---|---|
| Loading screen → main menu with live 3D city flyover | PASS (screenshot) |
| New game + character customization → gameplay | PASS |
| Walking, sprint/stamina drain, jump, shooting consumes ammo | PASS |
| Hit detection: aimed pistol kills an enemy (head/body spheres, cover rays) | PASS (36 shots) |
| Enter / exit vehicle (and carjack AI driver) | PASS (a re-enter bug on exit was found and fixed) |
| Driving: acceleration, steering, handbrake slide, collision damage | PASS |
| Traffic + pedestrian spawning/despawn; ~150k tris / ~200 draw calls at High | PASS |
| Wanted level: police chasers spawn and attack; wanted decays/clears | PASS (car-hit damage spam bug found and fixed) |
| Combat AI: enemies detect, shoot, use cover; player death → respawn at hospital | PASS |
| Cover system (snap to crate, crouch) | PASS |
| Missions: auto-start at marker, dialogue, vehicle step, goto step, kill step with enemy spawn, completion + reward, checkpoint/fail flag, abandon | PASS (m1, m3 exercised end-to-end) |
| Save → Load round trip (cash, completed missions) | PASS |
| Metro underground teleport + movement | PASS |
| Night + storm weather update | PASS |
| Garage: upgrade, respray, store, retrieve; gun-shop option list | PASS |
| Minimap + full map rendering, GPS route, blips | PASS (screenshot + canvas draw without errors) |
| Menus: Settings, Controls guide, Load, Pause, Missions, Save slots, M key map toggle | PASS (no console errors) |
| Touch layout (mobile emulation): joystick, buttons positioned, vehicle HUD | PASS after fixing a positioning bug (screenshot) |

## Not exercised automatically
Missions m2, m4–m14 and s1–s8 use the same step engine as the tested ones but were not each played through; the
race/checkpoint, follow, chase, survive and underground steps are implemented but only code-reviewed, not run to completion.
