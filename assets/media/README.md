This folder contains placeholder images and video posters for the MinamiounmaBC site.

Placement and naming conventions:
- images/: place JPEG/PNG/SVG images here. Use descriptive filenames like `hakkaisan.jpg`, `maiko.jpg`, `anderson.jpg`.
- videos/: add actual video files here (MP4/WebM). Use names like `hero.mp4` or `safety-case.mp4`.

How to reference from pages:
- Use root-relative paths (recommended when serving the site): `/assets/media/images/hakkaisan.svg`
- Or use relative paths from the page location (e.g. `../assets/media/images/hakkaisan.svg` for files in `pages/`).

Notes:
- I added SVG placeholders. Replace them with optimized JPEG/PNG files for production.
- For video sections, add a video file into `assets/media/videos/` and set the `<source>` element in the page. Keep a `poster` image for browsers that can't load the video.
