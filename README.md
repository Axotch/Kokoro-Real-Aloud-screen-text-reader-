
# Kokoro Read Aloud — Alt+Select TTS

Select text on any webpage, hold **Left Alt**, and it's read aloud using
[Kokoro-82M](https://github.com/hexgrad/kokoro) — a free, open-source TTS model
that runs **entirely in your browser** (via Transformers.js / WebAssembly).
No API key, no server, no subscription.

## How it works

- The model (~86MB by default) is downloaded once from Hugging Face the first
  time you use it, then cached by the browser — after that it works instantly.
- Everything runs locally: your selected text never leaves your machine except
  to fetch the model files themselves.
- Press **Left Alt** again while it's speaking to stop immediately.

## Install (Load unpacked)

1. Open `chrome://extensions` in Chrome (or any Chromium browser: Edge, Brave, etc).
2. Turn on **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select this `extension` folder.
4. Pin the extension (puzzle-piece icon in the toolbar) for easy access.

## Usage

1. Select some text on any page.
2. Hold/press the **left Alt** key.
3. First time: it downloads the model (a toast will show progress) — after
   that, it starts speaking almost instantly.
4. Press **Alt** again to stop mid-sentence.

## Settings

Click the extension icon to:
- Pick a voice (English, British English, French, Japanese, Chinese, Spanish, Hindi, Italian, Portuguese, and more)
- Adjust speed
- Choose the compute engine: **WASM** (works everywhere, default) or **WebGPU** (faster on supported hardware/browsers)
- Choose model precision: `q8` (recommended, ~86MB), `q4` (smallest, ~50MB), or `fp32` (best quality, ~320MB)
- Click **"Pre-download model now"** to fetch it ahead of time instead of waiting for your first Alt press

## Notes / troubleshooting

- **First use is slower** — it's downloading the model. Subsequent uses are fast because the browser caches it.
- If nothing happens on Alt, make sure you actually have text **selected** (highlighted) first — the extension can't guess what to read otherwise.
- WebGPU requires a modern Chrome/Edge version and supported GPU/drivers. If it fails, switch back to WASM in settings.
- This extension needs network access to `huggingface.co` and `cdn.jsdelivr.net` (to fetch the model + WASM runtime) the first time you use each setting combination.
- Everything is free — Kokoro-82M is Apache-2.0 licensed, and Hugging Face hosts the weights for free.

## Rebuilding from source

The heavy lifting (`extension/offscreen.bundle.js`) is generated with esbuild
from `src/offscreen-src.js`, bundling the `kokoro-js` npm package. If you want
to modify the TTS logic:

```bash
npm install
npx esbuild src/offscreen-src.js --bundle --platform=browser --format=iife \
  --target=es2020 --outfile=extension/offscreen.bundle.js --minify
```
