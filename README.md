# FITVibes media

Reels and videos used on [fitvibestherapy.com](https://fitvibestherapy.com), served by GitHub Pages from this repo.

## Layout

- `reels/` — short vertical clips (9:16)
- `videos/` — longer landscape videos (16:9)
- `posters/` — still frames shown before a video plays (`.jpg` / `.webp`)

## URLs

A file at `reels/knee-rehab.mp4` is served at:

    https://codehunter03.github.io/fitvibestherapyclinic-media/reels/knee-rehab.mp4

## Rules

- Each file must be under 100 MB (GitHub's limit); aim for under 10 MB per reel so pages load fast.
- Use lowercase names with hyphens, no spaces.
- Export as H.264 MP4 with the moov atom at the front so it streams:

      ffmpeg -i input.mov -c:v libx264 -crf 26 -preset slow -c:a aac -b:a 128k -movflags +faststart reels/name.mp4

- Don't use Git LFS: GitHub Pages does not serve LFS files.
