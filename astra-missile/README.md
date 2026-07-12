# ASTRA — How a Missile Hunts

A **self-playing cinematic** showing how a modern beyond-visual-range air-to-air
missile finds and hunts its target, presented on India's DRDO **Astra**. It plays
automatically on load — no reading required, just short captions on each beat.

The sequence:

1. **Title** — the missile in space.
2. **Component fly-through** — the camera pushes in on each major part with a
   one-line caption: active radar seeker, guidance (INS), warhead & fuze,
   data link, rocket motor, control fins.
3. **The Hunt** — a climactic run: launch (motor ignites) → mid-course (flies on
   INS + data link) → terminal (seeker locks the target reticle) → intercept
   (proximity detonation).
4. Loops via the **Replay** button.

Minimal controls sit at the bottom: play/pause, restart, skip, and a scene
scrubber. Drag to look around; tap to pause. Everything else runs itself.

## Running it

It loads an ES-module build of three.js and a `.glb` model, so it must be served
over HTTP (opening the file directly is blocked by the browser):

```bash
cd astra-missile
python3 -m http.server 8000
# then open http://localhost:8000
```

To publish it, drop the `astra-missile/` folder on any static host (e.g. GitHub
Pages) and link to `astra-missile/index.html`.

## What's inside

| Path | Purpose |
|------|---------|
| `index.html` | The whole cinematic (HTML + CSS + three.js scene, self-contained). |
| `astra.glb` | The 3D missile, Draco-compressed (~5.8 MB). |
| `vendor/` | A local copy of three.js + the Draco decoder, so there are no CDN dependencies. |

## Credits & licence

The 3D model is *"AIM-120 AMRAAM Air To Air Missile"* by **Batuhan KOÇ**
([Sketchfab](https://sketchfab.com/3d-models/aim120-amraam-air-to-air-missile-2bd6c745b93547aebbb27bf2b9e300af)),
licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). For this
educational illustration the body texture was re-worked — the original
manufacturer/type markings were removed and the airframe re-labelled **ASTRA**.
Attribution to the original author is retained here as the licence requires.
Built with [three.js](https://threejs.org).

*Specifications and phases shown are approximate and for educational illustration
only.*
