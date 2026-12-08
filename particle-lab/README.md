# Mohamed Fazil — Particle Lab

An isolated, self-contained WebGL2 portrait experiment for the developer portfolio.

## Safety boundary
- This work lives on `feature/fazil-3d-particle-lab` under `particle-lab/`.
- The `main` branch and live GitHub Pages portfolio are unchanged.
- Do not merge or deploy this experiment without Mohamed's explicit approval.

## Preview
Open `index.html` in a modern desktop browser with WebGL2 enabled. The HTML embeds its portrait and depth-map textures so the preview works as a single offline file.

## Experience
- Custom WebGL2 renderer with instanced particles and post-process bloom.
- Six staged states: pillars, relief, terrain, hands, skills tiles, and the portrait.
- 56,000 desktop particles / 26,000 compact-screen particles by default.
- Timeline scrubber, scene jump buttons, play/pause, replay, and pointer-driven camera sway.
- Reduced-motion preference support and a portrait fallback when WebGL2 is unavailable.
- Palette: near-black/navy, signature red, electric blue, and restrained gold.

## Controls
- Play / Pause and Replay buttons.
- Scrub the timeline or jump to a scene using the scene buttons.
- Space toggles playback; left/right arrows step by half a second when the page body has focus.

The separately rendered teaser MP4 and extracted portrait/depth source copies are included in the downloadable source package, not in this GitHub branch.
