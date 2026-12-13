# Event Horizon

A field guide to black holes with a live, physically based black hole simulator that runs in the browser.

**Live site:** https://melaniesigrid.github.io/horizon_ray_tracer/

![A ray-traced black hole with its accretion disk](assets/cover.jpg)

## What is here

| File | What it is |
| --- | --- |
| `index.html` | The guide: what black holes are, how we know they exist, current research, and interactive figures. |
| `simulator.html` | The real-time ray tracer. Also runs inside the guide's hero as `simulator.html#embed`, and starts a guided tour at `simulator.html#tour`. |
| `assets/cover.jpg` | Social preview image, rendered by the simulator. |

There is no build step and no dependency. Each page is one self-contained HTML file. Fonts load from Google Fonts and fall back to system serif and monospace.

## The simulator

Every pixel is one light ray traced backward from the camera through Schwarzschild spacetime, in a WebGL 2 fragment shader.

- **Geodesics.** In units where the Schwarzschild radius is 1, a photon's path obeys `u'' + u = (3/2) u²` with `u = 1/r`. That is the path of a particle under the acceleration `a = -1.5 h² p / r⁵`, where `h = |p × v|` is conserved. Rays are integrated with leapfrog and a step proportional to `r`.
- **Camera frame.** The camera hovers at fixed radius, so the radial part of each view direction is scaled by `sqrt(1 - 1/r)` to convert from the observer's local frame to coordinates. This is what makes the shadow fill exactly half the sky at the photon sphere.
- **Disk.** A thin disk from the innermost stable orbit (3 r_s) outward, with a Shakura-Sunyaev temperature profile, Keplerian orbital speeds, and the exact Doppler and gravitational frequency shift for each patch of gas. Turbulence is procedural.
- **Stars.** Drawn as point sources through the screen-space Jacobian of the lensed ray direction, so they stay sharp and brighten where lensing magnifies them.
- **Photon ring.** Pixels near the critical impact parameter (3√3/2 r_s) get four rays instead of one.
- **Post.** HDR render target, bloom, ACES tone mapping, and a frame-rate governor that changes the ray count to hold about 50 fps.

What is approximate: the hole does not spin, the disk has no thickness, the camera hovers and does not orbit, and the blueshift a hovering observer would see close to the horizon is capped so the picture stays viewable.

## The guide

Interactive figures, all computed in the page:

- **Squeeze it**: compress Earth, the Sun or the Moon and watch the escape velocity reach the speed of light.
- **Anatomy**: a to-scale cross-section with the horizon, photon sphere, shadow edge, last stable orbit, disk and jets.
- **Build one**: pick any mass and get horizon size, tidal stretch, mean density, Hawking temperature and evaporation time.
- **Time dilation**: clock rate for an observer hovering at a chosen radius.
- **Hear a collision**: gravitational-wave chirps synthesised with the Web Audio API from the standard inspiral and ringdown formulas. These are not detector recordings.

Facts and figures reflect published values as of December 2026. Sources are listed at the bottom of the guide.

## Run it locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` straight from disk also works in most browsers.

## Deploy

GitHub Pages serves the `gh-pages` branch, which mirrors `main`. After changing anything, push both:

```sh
git push origin main main:gh-pages
```

To drop the second branch, open Settings, then Pages, set the source to `main` and `/ (root)`, and delete `gh-pages`. The empty `.nojekyll` file tells Pages to serve the files as they are.
