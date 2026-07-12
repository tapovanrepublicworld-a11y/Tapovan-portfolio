# ASTRA — Anatomy of a Beyond-Visual-Range Missile

An interactive 3D explainer showing **how a modern air-to-air missile finds, tracks
and hunts an enemy aircraft**, presented on India's DRDO **Astra Mk-1** BVRAAM.

Open `index.html` (served over HTTP — see below) to explore:

- **Rotatable 3D model** — drag to orbit, scroll to zoom, click any marker.
- **Six major components** explained one by one — active radar seeker, guidance &
  navigation (INS), warhead & proximity fuze, mid-course data link, rocket motor,
  and the tail control fins.
- **The Kill Chain** — an animated diagram walking through the four phases of a BVR
  shot: launch & boost → mid-course (INS + data link) → terminal (seeker active) →
  intercept.

## Running it

Because it loads an ES-module build of three.js and a `.glb` model, it must be
served over HTTP (opening the file directly will be blocked by the browser):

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
| `index.html` | The whole visual (HTML + CSS + three.js scene, self-contained). |
| `astra.glb` | The 3D missile, Draco-compressed (~5.8 MB). |
| `vendor/` | A local copy of three.js + the Draco decoder, so there are no CDN dependencies. |

## Credits & licence

The 3D model is *"AIM-120 AMRAAM Air To Air Missile"* by **Batuhan KOÇ**
([Sketchfab](https://sketchfab.com/3d-models/aim120-amraam-air-to-air-missile-2bd6c745b93547aebbb27bf2b9e300af)),
licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). For this
educational illustration the body texture was re-worked — the original
manufacturer/type markings were removed and the airframe re-labelled **ASTRA**.
Attribution to the original author is retained here and in the page footer as the
licence requires. Built with [three.js](https://threejs.org).

*Specifications shown are approximate, public-domain figures for the Astra Mk-1 and
this page is intended purely as an educational visual.*
