# Bundled third-party components

Procut Free's own code (`flow/`, `flow.py`, `procut.py`, `skills/`, `tools/`) is given away free by Ball Chaiyasit Ponpaipan (https://www.facebook.com/ballchaiyasitt/). You may use it for your own and your business's videos, with no warranty. Do not sell it or pass it on as your own product. The parts below belong to their authors and keep their own licences. Their licence/notice files stay beside them in `.runtime`.

| Component | Where | Licence |
|---|---|---|
| CPython 3.12 | `.runtime/python` | PSF License (`.runtime/python/LICENSE.txt`) |
| FFmpeg / FFprobe 8.1.2 Essentials, Windows x64 | `.runtime/bin` | [GPL v3 or later](licenses/FFmpeg-GPLv3.txt). See the [Gyan build release](https://github.com/GyanD/codexffmpeg/releases/tag/8.1.2) and the [FFmpeg source revision used by the build](https://github.com/FFmpeg/FFmpeg/tree/38b88335f99e76ed89ff3c93f877fdefce736c13). |
| NumPy, Pillow, OpenCV, Matplotlib, PyThaiNLP, nlpo3, requests and other Python packages | `.runtime/main-env` | BSD / MIT / Apache-2.0 / HPND (see each `*.dist-info`) |
| MediaPipe and its person, face and pose models | `.runtime/main-env`, `.runtime/support/migration/models` | Apache-2.0 |
| PyTorch, Torchaudio | `.runtime/vad-env` | BSD-3-Clause |
| Silero VAD | `.runtime/vad-env` | MIT |
| Node.js, npm | `.runtime/support/portable/runtime` | MIT and bundled notices |
| HyperFrames, Sharp, ONNX Runtime | `.runtime/support/portable/runtime` | Apache-2.0 / Apache-2.0 / MIT (libvips inside Sharp uses LGPL-2.1-or-later) |
| U²-Net human segmentation model | `.runtime/support/portable/runtime/hyperframes-models` | Apache-2.0 |
| FriBiDi | `assets/shaping` | LGPL-2.1 |
| Kanit font | `assets/font.ttf` | SIL Open Font License 1.1 (`assets/OFL-kanit.txt`) |

`flow/project_writer.py` creates new project structures for each edit. No prebuilt CapCut projects or CapCut application files are bundled.

Claude Code, Codex, CapCut and ElevenLabs accounts or credits are not included.

## FFmpeg 8.1.2 build details

The bundled executables report `8.1.2-essentials_build-www.gyan.dev`. The build provider identifies [FFmpeg commit `38b88335f9`](https://github.com/FFmpeg/FFmpeg/commit/38b88335f99e76ed89ff3c93f877fdefce736c13) for this release.

- [Download the FFmpeg source for that revision](https://github.com/FFmpeg/FFmpeg/archive/38b88335f99e76ed89ff3c93f877fdefce736c13.tar.gz)
- [Official FFmpeg 8.1.2 source tarball](https://ffmpeg.org/releases/ffmpeg-8.1.2.tar.xz)
- [Build provider and external libraries](https://www.gyan.dev/ffmpeg/builds/#libraries)
- The file `app/.runtime/bin/FFMPEG-LICENSE.txt` in the Procut ZIP contains the build string, compiler, configuration flags and license notice. The [full GNU GPL v3 text](licenses/FFmpeg-GPLv3.txt) is also available here.

The source links above identify the upstream FFmpeg code. External libraries have their own sources and licenses. The Procut resale restriction applies only to Procut's own code.
