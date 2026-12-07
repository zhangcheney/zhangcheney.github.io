# zhangcheney.github.io

Plain HTML/CSS single-page site. No build step: GitHub Pages serves these files as they are.

## Files
- `index.html`: all content, one `<section>` per nav tab
- `style.css`: colors, fonts, layout (change `--accent` at the top to re-theme)
- `assets/thumbs/`: small thumbnails (jpg/png/gif or short muted mp4, about 480px wide, 16:10)
- `assets/videos/`, `assets/images/`: full-size media
- `gammabot/`, `grdeff/`, `robonata/`, `pages/*`: redirects so old links and QR codes keep working

## Yearly update
1. Add a paper: copy one `<div class="item">` block in the Research section, edit title/authors/venue/links and the Summary / Abstract / Story behind panels, and point the thumbnail at a file in `assets/thumbs/`.
   Add news: copy one `<li>` in the News section (newest first).
2. Make a video thumbnail from a clip:
   `ffmpeg -i clip.mp4 -an -t 6 -vf "scale=480:-2" -c:v libx264 -crf 28 -pix_fmt yuv420p -movflags +faststart assets/thumbs/name.mp4`
3. Preview locally: `python3 -m http.server` in this folder, open http://localhost:8000
4. Commit and push to the `zhangcheney.github.io` repo.
