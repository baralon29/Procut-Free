# Bundled third-party components

Procut Free's own code (`flow/`, `flow.py`, `procut.py`, `skills/`, `tools/`) is given away free by Ball Chaiyasit Ponpaipan (https://www.facebook.com/ballchaiyasitt/). You may use it for your own and your business's videos, with no warranty. Do not sell it or pass it on as your own product. The parts below belong to their authors and keep their own licences; their licence/notice files stay beside them in `.runtime`.

| Component | Where | Licence |
|---|---|---|
| CPython 3.12 | `.runtime/python` | PSF License (`.runtime/python/LICENSE.txt`) |
| FFmpeg 8.1 "essentials" build by gyan.dev | `.runtime/bin` | GPL v3 (`.runtime/bin/FFMPEG-LICENSE.txt`). Source: https://ffmpeg.org/download.html and https://www.gyan.dev/ffmpeg/builds/ |
| NumPy, Pillow, OpenCV, Matplotlib, PyThaiNLP, nlpo3, requests and other Python packages | `.runtime/main-env` | BSD / MIT / Apache-2.0 / HPND (see each `*.dist-info`) |
| MediaPipe and its person, face and pose models | `.runtime/main-env`, `.runtime/support/migration/models` | Apache-2.0 |
| PyTorch, Torchaudio | `.runtime/vad-env` | BSD-3-Clause |
| Silero VAD | `.runtime/vad-env` | MIT |
| Node.js, npm | `.runtime/support/portable/runtime` | MIT and bundled notices |
| HyperFrames, Sharp, ONNX Runtime | `.runtime/support/portable/runtime` | Apache-2.0 / Apache-2.0 / MIT (libvips inside Sharp: LGPL-2.1-or-later) |
| U²-Net human segmentation model | `.runtime/support/portable/runtime/hyperframes-models` | Apache-2.0 |
| FriBiDi | `assets/shaping` | LGPL-2.1 |
| Kanit font | `assets/font.ttf` | SIL Open Font License 1.1 (`assets/OFL-kanit.txt`) |

`assets/seed` and `assets/native` are blank CapCut project files with no media in them.

Claude Code, Codex, CapCut and ElevenLabs accounts or credits are not included.
