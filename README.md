# The White Cloud — Close Enough · EP 17

A 65-second vertical 3D explainer about the white condensation cloud that wraps around a jet as it nears Mach 1.

- **Watch:** https://thelocalwifi.github.io/white-cloud/
- **Film:** 1080 × 1920, 30 fps, 64.7 s, H.264 + AAC, loudness ≈ −14 LUFS, hard-coded captions.
- **Everything is original code:** procedural three.js scenes (no external textures, no AI images, no stock footage), an original Python-synthesised score, and synthesized narration (en-GB).
- **Honesty label:** the film is marked `3D ILLUSTRATION` on screen and in the end card. The jet is a generic twin-engine fighter built for illustration, not an actual aircraft.

## Site

`index.html` is a self-contained static page. It embeds the vertical film (`media/white-cloud.mp4`) and its poster (`media/poster.jpg`, frame 0 of the film).

## Deployment

`.github/workflows/deploy.yml` builds the site on every push to `main` (and on manual dispatch):

1. Copies `index.html` into `_site/`.
2. Downloads `white-cloud.mp4` and `poster.jpg` from the public media base URL into `_site/media/` (the film is around 45 MB, so it is not stored in the repository).
3. Publishes `_site/` to GitHub Pages using the official Pages actions.

To rebuild with a different host for the film, run the workflow manually and set `media_base_url` to a URL that serves `/media/white-cloud.mp4` and `/media/poster.jpg`.

## Source of the film

The film was generated in the parent workspace under `tools/studio3d/` (`film_cloud.html`, `scenes_cloud.js`, `cloud_jet.js`, `cloud_vapor.js`, `cloud_env.js`, `cloud_fx.js`, `overlay_cloud.js`) with the score and mix in `tools/cloud_audio.py`.

## Credits

- Series: Close Enough · Episode 17 · Next: Episode 18
- 3D illustration, code, edit, score, mix: Close Enough
- Narration: synthesized voice (Speechify, en-GB)
- No real footage is used. Not actual aircraft or footage.
