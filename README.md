# Standalone SLMs

Tiny AI models running entirely in your browser. No installation, no backend, no GPU.

## Try it now

| Demo | Live page | Size |
|---|---|---|
| English speech to text | [Open](https://hamy69.github.io/Standalone-SLMs/English-stt-standalone.html) | about 44 MB |
| Persian speech to text (گفتار به متن فارسی) | [Open](https://hamy69.github.io/Standalone-SLMs/Persian-stt-standalone.html) | about 52 MB |

The first visit downloads the whole page, so give it a moment.

## How to use

1. Open a demo and wait until the model is ready.
2. Press the record button and speak, or choose an audio file.
3. Stop recording to get the text.

To use it offline, download the HTML file and open it in your browser.

## How it works

Each HTML file contains everything it needs:

- [Telegram TinyASR](https://huggingface.co/TelegramMessenger/TinyASR): the speech recognition model (the English page uses the English–Persian pack)
- [Silero VAD](https://github.com/snakers4/silero-vad): detects when someone is speaking
- WebAssembly: runs the engine on your CPU

Your audio is processed on your device and is not uploaded.

## Limitations

- Text appears after recording stops, not live.
- Accuracy depends on the microphone, noise and accent.
- Needs a modern browser.

## Credits and license

The engine and models come from [TinyASR](https://github.com/dkaraush/tinyasr), licensed under GPL-3.0-or-later. These demos are shared under the same license (see `LICENSE`). Silero VAD is MIT licensed.