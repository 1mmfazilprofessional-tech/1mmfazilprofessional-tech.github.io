# Handover

## Current state
The particle experiment is isolated in `particle-lab/`. The original supplied portrait and derived depth map are embedded in `index.html` for offline preview.

The renderer is a custom WebGL2 instanced-particle scene with six timed states and a 14-second timeline. The preview has been visually polished and its JavaScript passes Node syntax validation.

## Important limitations
- Browser/WebGL runtime testing was not completed in the build environment because a Chromium executable was unavailable. Validate on the user's Windows machine before calling it release-ready.
- The MP4 is a separately rendered particle-portrait teaser from the same photograph; it is not a capture of the WebGL scene.
- The original reference video was discussed and its timing is represented in the existing camera/shot keyframes, but its raw file was not available as a transferable asset during this pass.

## Safe next steps
1. Open `particle-lab/index.html` locally in Chrome or Edge.
2. Check each scene button and let the timeline play through the full sequence.
3. Capture a screen recording of the actual WebGL scene if a faithful renderer video is required.
4. Make any final changes only on `feature/fazil-3d-particle-lab`.
5. Request explicit approval before merging or deploying anything to `main` / GitHub Pages.
