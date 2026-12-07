# Browser Image Tools

Convert, resize & compress images — 100% in your browser. Files never leave your device.

Open `index.html` (or serve the folder statically) and drop images in. No build step, no dependencies, works offline.

## Features

- **Format conversion** — PNG, JPEG, WebP (per image, or apply one format to all)
- **Resize** — set a max width; aspect ratio is preserved
- **Compression** — quality slider for JPEG/WebP, with live before/after file sizes and savings %
- **Batch processing** — drop many files at once, download them all with one click
- **Privacy by design** — everything runs on the Canvas API locally; re-encoding also strips EXIF metadata
- **Paste support** — paste an image straight from the clipboard

## Notes

- Animated GIFs are converted to a static frame (first frame).
- GIF and BMP inputs are converted to PNG when "Keep format" is selected, since Canvas cannot re-encode them.
- JPEG output gets a white background (no alpha channel).

## Usage

```bash
# Just open it — no install needed
open index.html

# …or serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## License

MIT — see [LICENSE](LICENSE).
