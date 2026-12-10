# Hit & Run in the browser

## What We Cannot Say

- `certifies_zero_unknowns: false`
- **Fork provenance and non-originality:** `Atlas3DSS/hit-and-run-web` is a fork of [`Vheissu/hit-and-run-web`](https://github.com/Vheissu/hit-and-run-web) by Dwayne Charrington. None of the browser engine, conversion tools, Blender remaster scripts, converted assets, or documentation below is original Atlas3DSS work. All non-README code/assets match upstream commit `094f10e1c9827b7f14659bd58656d15adf7984ea` (`0` non-README code commits ahead of `094f10e1c9827b7f14659bd58656d15adf7984ea`); the sole Atlas3DSS addition is this README-only epistemic header.
- **No independent Atlas3DSS audit or reproduction:** Atlas3DSS has not built, tested, audited, or reproduced upstream's TypeScript runtime, Python format checks, browser playtests, PAL PS2 disc extraction and Blender 5.1+ asset pipeline, or Ghidra native executable analysis (upstream's local PAL ISO, `artifacts/native/` dumps, and `.blend` project files are not committed to git). At audit time (upstream snapshot `094f10e1c9827b7f14659bd58656d15adf7984ea`), `Atlas3DSS/hit-and-run-web` had no recorded GitHub Actions workflow runs and no configured GitHub Pages site; the `Play in your browser` link below points to upstream's Pages deployment (`https://vheissu.github.io/hit-and-run-web/`), not a build of this fork.
- **Stale upstream snapshot:** This fork captures upstream commit `094f10e1c9827b7f14659bd58656d15adf7984ea` (2026-09-08). Upstream `Vheissu/hit-and-run-web` continued advancing on `main` after that commit (at least through `94800b3436df05dee92e52e70c2bdaa8d9ee8420` on 2026-09-10), so this fork omits subsequent upstream fixes and features.
- **Reconstruction parity, hardware, and disc-version limits:** This repository does not establish 1:1 parity with *The Simpsons: Hit & Run*. As documented upstream, the PS2 executable is not emulated or recompiled; the vehicle physics solver, collision response, driver/mission AI, traffic junction logic, and UFO sequence are reconstructed systems; traffic lights, parked traffic, boarding ordinary traffic, gags, collectible-card gameplay, full gamepad menu navigation, and unassisted full-campaign playthroughs remain incomplete or unvalidated. Browser FPS and frame-time figures in `VALIDATION.md` are local single-machine samples rather than cross-device or cross-browser guarantees, and the Vite production build carries a bundle-size warning. Disc conversion and native addresses in `docs/NATIVE_ANALYSIS.md` and `docs/MOVEMENT_PHYSICS.md` apply only to PAL `SLES_518.97` (`SHA-256: e936793df537c2764fae6908d52bbbcbc41606080855f1a26751ffb28bfbfa47`), not NTSC or other releases.
- **Third-party asset copyright boundary:** `public/assets/` ships 12,431 converted asset files (~1.12 GB) derived from *The Simpsons: Hit & Run*. As `LICENSE` states, the MIT license covers only original repository code and does not grant or certify legal redistribution rights for original game artwork, characters, audio, scripts, or data.

## What We Can Falsify

| Statement | Binary kill condition | Status |
| --- | --- | --- |
| All non-README code and assets in `Atlas3DSS/hit-and-run-web` match upstream `Vheissu/hit-and-run-web` commit `094f10e1c9827b7f14659bd58656d15adf7984ea` (`0` non-README code commits ahead of `094f10e1c9827b7f14659bd58656d15adf7984ea`). | `git diff 094f10e1c9827b7f14659bd58656d15adf7984ea..HEAD -- ':!README.md'` outputs any path. | **not yet falsified** (verified pre-push against `094f10e1c9827b7f14659bd58656d15adf7984ea`; this commit edits `README.md` only) |
| This fork's non-README tree is pinned to `094f10e1c9827b7f14659bd58656d15adf7984ea` (2026-09-08) and omits subsequent commits on upstream `Vheissu/hit-and-run-web` `main` (at least through `94800b3436df05dee92e52e70c2bdaa8d9ee8420` on 2026-09-10). | Upstream `Vheissu/hit-and-run-web` `main` equals `094f10e1c9827b7f14659bd58656d15adf7984ea`, or this fork merges later upstream commits. | **not yet falsified** (checked via GitHub compare API against `Vheissu/hit-and-run-web` `main`) |
| Checked-in manifests and git blobs at `094f10e1c9827b7f14659bd58656d15adf7984ea` record 7 levels, 89 missions, 610 stages, and 0 missing locators (`public/assets/campaign/catalog.json`); 67 characters, 71 vehicles, and 55 briefing presentations (`public/assets/campaign/assets.json`, plus 71 `public/assets/remaster/car-*.glb` files); 549 dialogue clips (`public/assets/campaign/dialogue/*.m4a`); 5,486 prop placements (`public/assets/world/manifest.json`); 9,549 exterior collision shapes (`public/assets/collision/world.json`); 487 interior collision shapes across 19 scenes (`public/assets/collision/interiors.json`); and 100 remastered scenes across 11 material classes and 1,672 texture entries (`public/assets/remaster/scenery.json`, `public/assets/remaster/scenery-materials.json`). | Any listed manifest sum or git-tree blob count at `094f10e1c9827b7f14659bd58656d15adf7984ea` differs from these integers. | **not yet falsified** (inspected directly from the GitHub tree and JSON manifests; counts do not verify runtime gameplay) |
| Running `npm ci`, `npm run test:unit`, `npm test`, and `npm run build` in a clean Node.js 24 / Python 3.12 environment (matching `.github/workflows/checks.yml`) exits `0` on this fork's code and assets. | Any of those commands exits non-zero on this fork in a clean Node.js 24 / Python 3.12 environment. | **untested** (not executed by Atlas3DSS; upstream `Vheissu/hit-and-run-web` recorded passing `Checks` and `Deploy game` runs on `094f10e1c9827b7f14659bd58656d15adf7984ea`) |
| Running the `tools/` disc extraction, Pure3D conversion, and Blender 5.1+ remaster pipeline against a PAL `SLES_518.97` disc image regenerates the browser assets and passes the local extraction-manifest check in `npm test`. | Any extraction, conversion, or remaster step fails or causes `npm test` to fail on a PAL `SLES_518.97` ISO. | **untested** (Atlas3DSS has neither the PAL PS2 ISO nor upstream's uncommitted `artifacts/native/` and `.blend` files) |
| All 89 missions (610 stages), interiors, physics recovery paths, and pursuit rules complete end-to-end in current desktop and mobile browsers without crashes or soft-locks. | Any mission stage crashes, soft-locks, or fails unassisted completion in a real browser. | **untested** (no browser playtests run by Atlas3DSS; upstream `README.md` and `VALIDATION.md` note full playthrough testing is ongoing) |

## What We Cannot Falsify

The following are chosen human commitments and carry zero weight inside empirical or formal verdicts:

- **Fork preservation and attribution policy:** Retaining `Atlas3DSS/hit-and-run-web` as a fork pinned to `Vheissu/hit-and-run-web` commit `094f10e1c9827b7f14659bd58656d15adf7984ea` with upstream attribution, `LICENSE`, and upstream README preserved verbatim below rather than rewriting or claiming upstream work.
- **Epistemic header placement:** Leading this fork's README with explicit unknowns, falsifiable claims, and non-falsifiable commitments is an Atlas3DSS disclosure policy, not an empirical claim about the underlying repository.
- **Upstream architectural, remastering, bundling, and licensing choices:** Upstream's decisions to reconstruct the game in Three.js/TypeScript instead of emulating or recompiling the PS2 binary, apply a Blender remaster pass over original geometry and textures, include pre-converted browser assets under `public/assets/`, and license original code under the MIT License (`Copyright (c) 2026 Dwayne Charrington`) while excluding third-party game copyrights.

---

*Upstream README from [`Vheissu/hit-and-run-web`](https://github.com/Vheissu/hit-and-run-web) (commit `094f10e1c9827b7f14659bd58656d15adf7984ea`) preserved verbatim below.*

A Three.js reconstruction of The Simpsons: Hit & Run using assets converted from a local PS2 disc image. It runs without PS2 emulation. New Game starts the original campaign. Story progression, bonus missions and races run from the converted mission scripts. The engine is still a reconstruction, and full playthrough testing is ongoing.

[Play in your browser](https://vheissu.github.io/hit-and-run-web/) · [How the port was built](docs/PORTING.md) · [Native executable findings](docs/NATIVE_ANALYSIS.md)

[![Watch the action trailer](docs/media/trailer-poster.jpg)](https://raw.githubusercontent.com/Vheissu/hit-and-run-web/main/docs/media/trailer.mp4)

**Watch the trailer:** mission action, police pursuits, crate smashes and ramp jumps, with original cutscenes and game audio.

The repository includes the converted browser assets, so you can clone it and play without running the extraction tools. The ISO, raw archives and extracted source files are excluded. This is an unofficial project, with no affiliation to the original developers or rights holders. Original game assets retain their existing copyrights.

## Build and play locally

Install Node.js 24+ and clone the repository (the included assets are about 1.09 GB):

```sh
git clone https://github.com/Vheissu/hit-and-run-web.git
cd hit-and-run-web
npm ci
npm run dev -- --port 5174
```

Open the address printed by Vite. The server binds to `127.0.0.1`.

Press Start, then New Game. Escape opens the pause menu. Options contains the level, vehicle, lighting and rendering settings.

| Control | Action |
| --- | --- |
| W A S D / arrows | Drive or move on foot |
| Space | Handbrake; jump, then press again near the apex to double jump |
| E | Talk, enter buildings, enter or leave your vehicle |
| F | Kick on foot |
| Enter | Retry a failed mission |
| Shift | Run on foot |
| C | Change camera |
| B | Look behind |
| H | Cruise at 50 km/h |
| R | Return to the road and repair |
| M | Zoom radar |
| P | Hide/show HUD |
| Escape | Pause/resume |
| F3 | Frame timings and diagnostics |

Touch driving controls and standard gamepad steering/triggers are available. Full gamepad menu navigation remains unfinished.

## Current work

- Seven level variants and five player characters, with original geometry, character animations, UI artwork, bitmap fonts, and the animated living-room menu.
- Four-wheel vehicle suspension, tyre forces, airborne rotation and collision recovery. Traffic, police and mission vehicles use steering and pedal inputs on the same solver. Source lane data replaces the earlier two-way interpretation of directional road quads. [Physics findings and remaining differences](docs/MOVEMENT_PHYSICS.md).
- Walking, double jumping, vehicle-roof support, coin trails and bouncing crate rewards. The world includes 5,486 static and interactive prop placements. Vehicle damage, local saves and the added five-stop time trial remain available.
- Interpolated player and NPC motion, continuous junction paths, and grass placement spread across frames.
- Walking collision uses 9,549 original exterior static shapes across seven levels, plus 487 shapes from the 19 interiors. Buildings block movement before the door interaction; entering switches to the room's original floor and solid shapes. Primitive dimensions were checked against the PS2 executable.
- Hit & Run heat, police pursuit, capture and the 50-coin penalty use rules traced through the PS2 executable. Level seven uses the original pursuit hearses. Traffic uses the original five-slot groups, and NPC impacts play the original flail/get-up animations. [Pursuit findings and remaining differences](docs/PURSUIT_PARITY.md).
- A Blender scenery pass over 100 exterior/interior files: preserved UVs and baked colors, rounded hard edges, and 11 surface-detail material classes covering 1,672 textures. Enlarging source artwork does not recover missing detail; signs and illustrations still retain their original designs and resolution limits.
- 89 scripted missions across seven chapters: 49 story missions, the opening tutorial, four chapter transitions, seven bonus missions, 21 street races and seven wager races. The 610 stages include original objectives, timers, failure conditions, checkpoints, purchases, rewards and chapter progression.
- Original mission dialogue, opening/campaign movies, briefings, NPC conversation animations, accessible interiors, delivery and destruction targets, multi-lap races and nuclear-waste/UFO objectives. There are 67 character models, 71 vehicle models and 549 dialogue clips, plus 55 original mission briefing pictures.
- Saves resume from the latest mission checkpoint and preserve coins, purchased cars, outfits and completed missions. Bonus missions return to the story checkpoint afterward.

This is not yet a 1:1 port. Vehicle handling and AI now use rules recovered from the executable, but the rigid-body solver, collision response and driver control remain reconstructed systems. Traffic lights, parked traffic, boarding ordinary traffic vehicles, gags, free prop motion and debris, collectible-card gameplay and menu parity still need work. Mission AI and the UFO sequence use reconstructed behavior; their timing and difficulty have not been validated against complete original-game playthroughs. The original executable is not being recompiled.

## Around Springfield

| Evergreen Terrace | Downtown |
| --- | --- |
| ![Homer and Marge outside the Simpsons house](docs/media/homer-and-marge.jpg) | ![Bart driving through Downtown with the original HUD](docs/media/downtown.jpg) |

| The waterfront | Kwik-E-Mart |
| --- | --- |
| ![Lisa at the Springfield waterfront](docs/media/waterfront.jpg) | ![Homer and Apu inside the Kwik-E-Mart](docs/media/kwik-e-mart.jpg) |

## How this came together

This began with a PAL PS2 ISO and the idea of driving around Springfield in a browser. The archives were extracted, Pure3D geometry and PS2 vertex data were decoded, and the original textures, skeletons, animations and mission scripts were converted for a new Three.js runtime. The PS2 executable is not being emulated or recompiled.

The first build used custom menus and a custom HUD. Those were replaced with the original Scrooby artwork and bitmap fonts. Blender handled the scenery and vehicle passes; Codex worked through the reconstruction, and Claude improved loading with WebP textures and concurrent downloads.

[Read the full porting backstory](docs/PORTING.md) for the format problems, the campaign pipeline and the work that remains.

## Rebuild assets from a disc

The included browser assets are already converted. To regenerate them, install Python 3.11+, 7-Zip (`7zz`), FFmpeg with AAC/IPU support, and Blender 5.1+. Conversion is tested against the PAL PS2 disc; other releases have not been verified.

```sh
python3 -m pip install -r requirements.txt
npm run extract -- --iso '/path/to/your/Hit and Run.iso'
npm run convert
npm run campaign:convert
npm run pursuit:convert
npm run remaster
blender --background --factory-startup --python tools/campaign_cars.py
blender --background --factory-startup --python tools/scenery_remaster.py
npm run pursuit:remaster
npm run movement:convert
npm run vehicles:repair-uv
npm run bus:remaster
```

The input ISO is only read. On macOS, `npm run remaster` detects `/Applications/Blender.app`. Set `BLENDER_PATH` for another installation. Use Blender's full executable path in the two direct commands if it is not on `PATH`.

## Tests

```sh
npm run test:unit  # Uses included browser assets; no raw disc extraction
npm run build
npm test           # Also checks locally converted assets
```

CI runs the full suite against the included browser assets, then builds the code. Checks cover geometry, collision datasets, character textures, skin weights, UI resources, Blender exports, pursuit rules and traffic spawning. The raw extraction-manifest check runs only when the disc has been extracted locally. Campaign checks exercise every compiled stage with valid objective events and verify resource references; they do not establish that every mission has been played through in the browser. The production build currently has a bundle-size warning.

## Format references

- [Donut Team Pure3D documentation](https://docs.donutteam.com/docs/Pure3DFiles/Intro)
- [Donut Team mission command documentation](https://docs.donutteam.com/docs/TheSimpsonsHitAndRun/Scripting/ConsoleCommands/AllCommands)
- [Hampo's LuaP3DLib](https://github.com/Hampo/LuaP3DLib)
- [Luigi Auriemma's Radcore archive documentation](https://aluigi.altervista.org/bms/atg_core_cement.bms)
- [PS2SDK VIF documentation](https://ps2dev.github.io/ps2sdk/group__packet2__vif.html)

Original project code is available under the MIT license. That license does not grant rights to the original game or its assets.
