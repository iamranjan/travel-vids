# Travel Vids

Workspace for organizing, inspecting, editing, and exporting travel video projects.

## Folder Structure

| Folder | Purpose |
| --- | --- |
| `raw/` | Original camera clips, audio recordings, and source footage |
| `reference/` | Style references, music tracks, LUTs, or inspiration clips |
| `export/` | Rendered cuts, thumbnails, and final deliverables |

Large video, audio, and raw image files (plus raster images in `raw/`, `reference/`, and `export/`) are excluded from Git via `.gitignore`, while `.gitkeep` placeholders and text assets (notes, shot lists, captions, scripts) remain tracked.

## Environment Setup

Cloud environments automatically run the `install` command in `.agents/environment.json`, which installs:

- `ffmpeg` & `ffprobe` — transcoding, trimming, muxing, and stream inspection
- `mediainfo` — container and codec metadata summaries
- `exiftool` (`libimage-exiftool-perl`) — camera, GPS, and timestamp metadata
- `imagemagick` (`convert`, `identify`, `montage`) — thumbnail and contact-sheet generation

### Manual Setup (Debian/Ubuntu)

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends \
  ffmpeg mediainfo libimage-exiftool-perl imagemagick
```

## Quick Commands

```bash
# Inspect streams & duration
ffprobe -hide_banner raw/clip.mp4

# Full metadata summary
mediainfo raw/clip.mp4

# Check camera/GPS/creation metadata
exiftool raw/clip.mp4

# Quick trim without re-encoding
ffmpeg -i raw/clip.mp4 -ss 00:00:05 -to 00:00:20 -c copy export/clip_cut.mp4

# Extract a thumbnail frame
ffmpeg -i export/clip_cut.mp4 -ss 00:00:02 -frames:v 1 export/thumb.jpg
```
