# CRIMSON CITY — Open-World 3D Action Game

A playable open-world action game built with **three.js + React + TypeScript** (Vite). It runs in any modern
desktop or Android browser, and can be packaged as an Android app (Capacitor project included).

## Engine choice
Unreal Engine 5 cannot run in (or be built from) this web-based environment, and UE5 mobile builds need a
multi-GB toolchain. I chose **three.js (WebGL)** because it delivers real 3D gameplay on both PC and Android
from one codebase, needs no install, supports scalable graphics, and every asset in this project is generated
procedurally (no copyrighted material, tiny download: the whole game is one ~1 MB HTML file).

## Run
```bash
npm install
npm run dev        # development server
npm run build      # outputs dist/index.html (single self-contained file, playable offline)
npm run preview
```
Open `dist/index.html` directly in Chrome/Firefox/Safari, or host it anywhere.

### Android
A Capacitor project is in `android/` (landscape, fullscreen WebView). On a machine with Android Studio / SDK + JDK 17:
```bash
npm run build
npx cap sync android
npx cap open android     # then Build > Build APK, or:  cd android && ./gradlew assembleDebug
```
**No APK is included**: the Android SDK / JDK are not available in the environment where this project was built.
Alternatively just open the hosted `dist/index.html` in Chrome for Android and "Add to Home screen".

### PC
Play in the browser (keyboard + mouse, pointer-lock). No separate native PC build is provided; any static host or
a wrapper such as Electron/Tauri can package `dist/`.

## Controls
| Action | Keyboard / mouse | Touch |
|---|---|---|
| Move / steer & throttle | WASD | Left virtual joystick |
| Look | Mouse | Drag right side of screen |
| Sprint | Shift | RUN (hold) |
| Jump / climb low walls / handbrake | Space | JUMP / HAND-BRAKE |
| Crouch, Cover | C, X | CROUCH, COVER |
| Fire / Aim | LMB / RMB | FIRE / AIM (toggle) |
| Reload | R | RELOAD |
| Weapons | 1-4, Q/Tab, wheel | 1-4 buttons, NEXT |
| Enter / exit vehicle | F | ENTER / EXIT |
| Interact (shops, garages, metro, talk) | E | ACT |
| Camera view in vehicle, horn | V, H | CAM, HORN |
| Map / minimap zoom | M, Z | MAP button, tap minimap, Z button |
| Pause | Esc / P | II button |

## What is implemented (all verified working in headless testing — see TESTING.md)
* **World**: ~4.7 × 3.6 km streamed, chunked procedural world (200 m chunks, merged geometry, per-chunk colliders):
  downtown skyscrapers, residential / rich (villas + pools) / poor / industrial districts, village with church & store,
  airport (terminal, tower, hangars, runway, parked planes), mountains + forests, river with 3 bridges (one arched),
  beach with pier / lighthouse / huts, highways, hospitals, police stations, mall, restaurants, garages, gas stations,
  gun shops, and an **underground metro** (hall + tunnels, entered via kiosks).
* **Player**: walk / run / sprint (stamina) / jump / crouch / swim / climb-vault low obstacles / cover system,
  health + armor, procedural pose animation (walk, aim, reload, swim, climb, death), player customization (new game + mall wardrobe).
* **Combat**: pistol, rifle, shotgun, sniper (scope), ammo/reload, recoil + bloom, hitscan with headshots, hit markers,
  enemy AI (detect, advance, strafe, take cover behind crates/walls, burst fire), touch aim-assist.
* **Vehicles**: sedan, sports, super, SUV, motorcycle, truck, bus, off-road, police, van, SWAT. Arcade-sim physics
  (per-vehicle acceleration/top speed/grip/steering), handbrake drifting with tyre smoke, wet-road grip loss, damage
  (smoke → fire → explosion), vehicle-vehicle and vehicle-pedestrian collisions, 3 camera modes, engine audio.
  Garage: respray, 3 upgrade types × 3 levels, store/retrieve, dealership, Pay-n-Spray.
* **Traffic & pedestrians**: lane-following traffic on the road graph with obstacle braking, parked/owned cars, pedestrians
  that walk sidewalks, flee gunfire/cars, and hold conversations (speech bubbles).
* **Police**: 5-star wanted system, crime witnesses, patrol cars, pursuit using A* road routing + direct pursuit,
  ramming at ≥3 stars, SWAT units, officers exiting cars, search/evade timer with flashing stars, busted/wasted flow.
* **Minimap / GPS**: rotating vector minimap (3 zoom levels), full-screen pan/zoom world map, click-to-set waypoint,
  A* GPS route drawn on both maps, POI icons, landmarks, mission blips, police blips, enemy blips.
* **Missions**: 22 missions (14 connected main-story, 8 side/driving/exploration), 6 characters, dialogue + cinematic
  camera, objective types (go to, vehicle, kill, escape, follow, chase, survive waves, timed checkpoint races, collect),
  checkpoints with retry, rewards, mission select (start/replay/GPS/abandon), ending screen.
* **Living city**: 24-minute day/night cycle, dynamic weather (clear / cloudy / rain / storm with lightning / fog),
  lit windows & street lamps at night, sun/moon/stars/clouds, ambient audio, random pickups, interactive buildings
  (hospital, restaurant, gas, gun shop, mall, police, garage, metro, airport fast-travel).
* **Menus**: loading screen, main menu, new game, continue, 3 save slots + autosave (localStorage), settings (graphics presets,
  render scale, draw distance, shadows, reflections, traffic/pedestrian density, FOV, audio ×4, controls/touch options), pause menu.
* **Audio**: fully procedural WebAudio (engines, guns, explosions, sirens, rain, ambient, adaptive music).
* **Mobile**: virtual joystick, camera drag, all action buttons, weapon select, minimap tap, pause — plus Low/Medium/High presets,
  adaptive resolution scaling when FPS drops.

## Known limitations (not implemented — stated honestly)
* No building interiors (shops are menu-based "interactive buildings"); the only underground area is the metro.
* No traffic lights, helicopters or roadblocks for police; SWAT and ramming provide the high-star escalation.
* Characters use procedural box-model rigs with pose animation, not skinned/mocap animation. Graphics are stylised low-poly with PBR-ish
  lighting, not photoreal. Reflections are an environment map (High preset), not screen-space.
* No native PC executable and no APK are shipped (see above). Not yet tested on physical Android hardware.

## Project layout
```
src/game/   terrain.ts (zones, roads, A*)  world.ts (streaming chunks, colliders)  builder.ts (geometry)
            vehicles.ts  characters.ts  weapons.ts  ai.ts (peds, enemies, traffic, police)
            game.ts (player, camera, combat, interaction, save)  missions.ts + missionrunner.ts
            atmosphere.ts (time/weather)  particles.ts  audio.ts  minimap.ts  input.ts  save.ts  settings.ts
src/ui/     React HUD, touch controls, menus, map, garage, dialogue
android/    Capacitor Android project        capacitor.config.json
```
Weapons, characters, brands and missions are original / fictional.
