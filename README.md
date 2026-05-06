# CineLUT — AI Cinematic 3D LUT Generator

> Upload any film still → get a production-ready `.cube` LUT for DaVinci Resolve & Premiere Pro.

![CineLUT Screenshot](https://via.placeholder.com/960x480/0d0d0d/D85A30?text=CineLUT)

## What it does

CineLUT analyzes the color science of any film still using Claude AI and generates a calibrated **33×33×33 3D LUT** that replicates that cinematic look — adapted for your specific camera system's log format.

- Extract shadow, midtone, and highlight color casts
- Per-channel Lift / Gamma / Gain computation
- Saturation and color temperature adaptation
- Camera-aware output (BRAW, LogC3/4, S-Log3, IPP2, C-Log3, F-Log2)
- Downloads as `.cube` — works in **DaVinci Resolve** and **Adobe Premiere Pro**

## Quick Start

No build step, no dependencies. Just open the file.

### Option 1 — GitHub Pages (recommended)

Fork this repo → go to **Settings → Pages → Source: main / root** → your app is live at `https://yourusername.github.io/cinelut`

### Option 2 — Local

```bash
git clone https://github.com/yourusername/cinelut.git
cd cinelut
open index.html   # macOS
```

### Option 3 — Direct download

Download `index.html` and open it in any browser.

## API Key Setup

CineLUT uses the [Anthropic API](https://console.anthropic.com) for image analysis.

1. Get a free API key at [console.anthropic.com](https://console.anthropic.com)
2. Paste it into the key field in the app
3. Your key is stored only in your browser's `localStorage` — never sent anywhere else

> **Cost:** A single LUT generation uses ~1,000 tokens ≈ $0.003 USD with Claude Sonnet.

## How to Apply Your LUT

### DaVinci Resolve
1. Copy the `.cube` file to your LUTs folder:
   - macOS: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/LUT/`
   - Windows: `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\LUT\`
2. In DaVinci: **Color → LUTs → right-click → Refresh** → drag to node

### Adobe Premiere Pro
1. Place the `.cube` file anywhere accessible
2. In Premiere: **Lumetri Color panel → Creative → Look → Browse** → select the file

## Camera Systems Supported

| Camera | Log Format |
|--------|-----------|
| Blackmagic | BRAW · Film Gen5 |
| ARRI | LogC3 · LogC4 |
| Sony | S-Log3 · S-Gamut3 |
| RED | IPP2 · Log3G10 |
| Canon | C-Log3 · Cinema Gamut |
| Fujifilm | F-Log2 · Eterna |

## Technical Details

The generated `.cube` file is a standard **3D LUT** (33³ = 35,937 nodes) with the following transformations applied:

```
Input (log) → Gain → Lift → Gamma → Saturation → Output (rec709)
```

Color science parameters extracted by AI:
- Lift R/G/B (shadow offset)
- Gamma R/G/B (midtone power curve)
- Gain R/G/B (highlight scale)
- Saturation delta (global chroma shift)

## Contributing

PRs welcome. Ideas for improvement:
- [ ] 65×65×65 high-precision mode
- [ ] ACES color space support
- [ ] Batch processing (multiple frames → averaged LUT)
- [ ] Export as `.3dl` (Avid / Flame)
- [ ] Hue vs Saturation / Hue vs Hue curves

## License

MIT — use it, modify it, ship it.

---

Made for filmmakers. Powered by [Anthropic Claude](https://anthropic.com).
