# POLYTRON 360

An interactive 3D build of the POLYTRON 360, a four-lens omni-directional camera for security and surveillance. It runs on a live physics solver: as the scene light changes, it works out exposure, sensor noise and infrared range, and reports how far away the camera can recognise a face.

![POLYTRON 360](media/polytron-360-still.jpg)

## Open it

Open `index.html` in a browser over http (for example GitHub Pages, or `npx serve .` locally). It is a single self-contained page; three.js and the Geist fonts load from public CDNs.

## What you can do

| Control | What it does |
|---|---|
| Scene light slider | Moves from moonless night (0.01 lux) to full sun (100,000 lux). Below 3 lux the IR-cut filter slides out and the 850 nm IR LEDs come on. |
| Explode (E) | Takes the camera apart along each part's assembly axis. |
| Cut away (C) | Removes the front-left quarter to show the lens, IR-cut filter, sensor, SoC and battery in section. |
| X-ray (X) | Turns the housing to glass so the internals show while it runs. |
| Labels (L) | Live values on each part: shutter, SNR, SoC load and temperature, battery runtime. |
| Spray-paint a lens (B) | A vandal blinds lens 1. The solver computes the blind sector (68°), the arc of ground lost at the recognition range, and the tamper alarm time. |

## How the numbers are computed

Per lens, at the centre of the field:

- Focal length from the sensor and field of view: `f = (w p / 2) / tan(HFOV / 2) = 2.59 mm`, 1,295 px/rad (3840 px at 2.0 µm, 112° HFOV)
- Visible signal: `S = E ρ T / (4N²) · p² t · 4.09e15 · QE` electrons
- IR signal, falling off with the square of distance: `S_IR = (I / d²) ρ T / (4N²) · p² t · λ/hc · QE`
- Noise: `SNR = S / √(S + σ²)`, read noise σ = 1.6 e⁻
- Usable pixel density: `px/m = (f/p) / d · SNR² / (SNR² + 25)`, recognised at 125 px/m (DORI)

Operating point: about 10.3 m face recognition and 51.8 m detection in daylight; about 7.5 m recognition and 16.6 m detection on IR at night. Simplified: centre of field, pinhole lens, no vignetting or motion blur; power and temperature are steady state.

## Film

[`media/polytron-360-film.mp4`](media/polytron-360-film.mp4) is a 28-second, 1080p film of the page: build, dusk to night, cutaway, exploded view, and the spray-paint tamper test.

## Credits

Built with the Machine Skill kit (MIT licensed, see [`licenses/machine-skill-kit.txt`](licenses/machine-skill-kit.txt)) and three.js r170.
