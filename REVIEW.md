# Dreamcore Meadow review brief

Start from `index.html` on the `gemini-review` branch. The initial baseline is commit `c5ca4929eea2eea615452abe28f4bd72f5a82028`. For later reviews, use the latest commit on this branch and include that commit ID in the review. Do not substitute another HTML build.

## What must stay
- Smooth, non-voxel outdoor dreamcore: soft hills, hazy skies, pink houses, and a quietly uncanny mood. Minecraft is a reference for ease of movement and interaction only.
- One self-contained Canvas 2D HTML file. No build step, external rendering libraries, CDNs, textures, or required WebGL. Preserve the blue startup background and desktop/touch controls.
- Preserve offline Web Audio, optional click-only YouTube, proximity flowers, and the porch chime.

## Review request
Suggest up to three small, testable changes that improve exploration, interaction, or audio without replacing the way the world looks. For each, identify the code section, the player-visible benefit, tradeoffs, and how to test it. Return a minimal patch for the strongest suggestion, not a replacement file. Include a source and license for any proposed third-party asset or code.

This is a review branch. Do not merge into `main` or deploy. Fresh Gemini imports are snapshots; refresh the import before reviewing a new revision.
