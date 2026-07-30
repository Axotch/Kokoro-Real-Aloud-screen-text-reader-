
How it works: Select text, hold Left Alt, and it's read aloud using Kokoro-82M — an open-source TTS model that runs entirely inside your browser via WebAssembly (no server, no API key, no cost). The model (~86MB) downloads once from Hugging Face on first use and is cached by the browser after that.

Install:


Go to chrome://extensions, enable Developer mode
Click Load unpacked, select the extension folder

Use: select text → hold left Alt → it speaks. Press Alt again to stop mid-sentence. Click the extension icon to change voice (English, British, French, Japanese, Chinese, Spanish, and more), speed, and engine (WASM/WebGPU).

Under the hood:

content.js — detects the Alt keypress + current selection, shows a small status toast
background.js — service worker that manages an offscreen document and relays messages
offscreen.html/offscreen.bundle.js — where Kokoro actually loads and runs (offscreen docs have a real DOM, needed for audio playback + WASM), bundled from the kokoro-js npm package with esbuild
popup.html/popup.js — settings UI (voice, speed, engine, precision)

One thing worth knowing: it needs network access to huggingface.co (model weights) and cdn.jsdelivr.net (WASM runtime) the first time each setting is used — after that it's cached and near-instant. Full README with troubleshooting is included in the zip.

Kokoro read aloud extension
ZIP 
