# Third-party licences

What VAS contains or downloads, and under which licence. Versions and locations are in `INSTALLED.md`.

## In short

- **VAS.exe and VAS_Setup.exe contain** the fonts and icons, Python, Qt (PySide6) and the packages in the `runtime` folder, edge-tts (LGPL v3) among them. All of them may be shared, with their licence texts.
- **PySide6 and edge-tts (LGPL v3)**: their files stay separate and replaceable in the `runtime` folder, and VAS does not change them. Keep it that way, name them, and keep this file with the program.
- **piper-tts and FFmpeg (GPL v3), and soxr (LGPL)** are separate programs or packages that the user's PC downloads from their own sites. VAS starts them as separate processes and does not contain them. Whoever puts them inside an installer must follow the GPL, with its source code offer.
- **RealVisXL (OpenRAIL++-M)** may be used and shared, but its list of forbidden uses goes with it.
- **To solve before sharing them**: the Arabic Piper voice "kareem" (its recordings name no licence) and the English voice "lessac" (recordings under a research licence; not installed since 0.12.0). VAS does not contain either one.
- **pytorch-wavelets** (a package of ACE-Step) calls itself "Free To Use But Restricted" in its package data. VAS does not contain it.
- **edge-tts** uses an online service of Microsoft. The package is free; the service has its own terms.

## Fonts and icons (inside the program)

| Item | Licence | Licence text |
|---|---|---|
| IBM Plex Sans Arabic | SIL Open Font License 1.1 | `app\vas\assets\fonts\OFL-IBMPlexSansArabic.txt` |
| Inter | SIL Open Font License 1.1 | `app\vas\assets\fonts\OFL-Inter.txt` |
| Noto Sans Arabic, and VAS Arabic Captions Bold made from it | SIL Open Font License 1.1 | `app\vas\assets\fonts\OFL.txt` |
| Lucide icons 1.96.0 | ISC (some icons come from Feather, MIT) | `app\vas\assets\icons\lucide\LICENSE` |

## Tools (separate programs that VAS starts)

| Item | Licence |
|---|---|
| FFmpeg, gyan.dev "essentials" build | GPL v3 |
| Ollama | MIT |
| Chromium, the Playwright build (browser agent) | BSD 3-Clause and others, see `chrome://credits` |
| Python | PSF License |
| ACE-Step 1.5 | MIT |
| Real-ESRGAN ncnn Vulkan | BSD 3-Clause |
| Inno Setup (only for building the installer) | Inno Setup License |

## Models

| Item | Licence |
|---|---|
| qwen3 | Apache 2.0 |
| nomic-embed-text | Apache 2.0 |
| RealVisXL V5.0 Lightning | OpenRAIL++ |
| FastWan 2.2 TI2V 5B | Apache 2.0 |
| Falconsai nsfw_image_detection | Apache 2.0 |
| CATT tashkeel | Apache 2.0 |
| Whisper large-v3-turbo | MIT |
| CLIP ViT-B-32 (OpenAI weights) | MIT |
| Piper voice en_US-ljspeech-medium | recordings in the public domain |
| Piper voice en_US-lessac-medium | recordings under the Blizzard 2013 / Lessac research licence; not installed since 0.12.0 |
| Piper voice ar_JO-kareem-medium | the recordings' repository names no licence |
| Other Piper voices the user downloads | set per voice, see the model card of each voice |
| ACE-Step 1.5 models | MIT |

## Python packages

As stated by the packages themselves.

| Package | Version | Licence |
|---|---|---|
| aiohappyeyeballs | 2.7.1 | Python Software Foundation License |
| aiohttp | 3.14.5 | Apache-2.0 AND MIT |
| aiosignal | 1.4.0 | Apache Software License |
| altgraph | 0.17.5 | MIT License |
| annotated-types | 0.8.0 | MIT |
| anyio | 4.16.0 | MIT |
| attrs | 26.1.0 | MIT |
| av | 19.1.0 | BSD-3-Clause |
| catt-tashkeel | 1.0.2 | Apache Software License |
| certifi | 2026.11.20 | Mozilla Public License 2.0 (MPL 2.0) |
| cffi | 2.1.1 | MIT-0 |
| charset-normalizer | 3.5.3 | MIT |
| click | 8.5.1 | BSD-3-Clause |
| cloudpickle | 3.1.3 | BSD-3-Clause |
| colorama | 0.4.6 | BSD License |
| comtypes | 1.5.1 | MIT |
| courlan | 1.5.0 | Apache-2.0 |
| cryptography | 51.0.1 | Apache-2.0 OR BSD-3-Clause |
| ctranslate2 | 4.9.4 | MIT |
| dateparser | 1.5.1 | BSD-3-Clause |
| ddgs | 9.16.1 | MIT |
| decorator | 5.3.2 | BSD-2-Clause |
| defusedxml | 0.7.1 | Python Software Foundation License |
| dulwich | 1.2.22 | Apache-2.0 OR GPL-2.0-or-later |
| edge-tts | 7.4.2 | LGPL-3.0-only AND MIT |
| et_xmlfile | 2.0.0 | MIT License |
| faster-whisper | 1.2.1 | MIT License |
| filelock | 4.6.1 | MIT |
| flatbuffers | 26.12.11 | Apache 2.0 |
| frozenlist | 1.8.0 | Apache-2.0 |
| fsspec | 2026.9.0 | BSD-3-Clause |
| ftfy | 6.3.1 | Apache-2.0 |
| greenlet | 3.5.6 | MIT AND PSF-2.0 |
| h11 | 0.16.0 | MIT License |
| hf-xet | 1.8.2 | Apache-2.0 |
| htmldate | 1.11.0 | Apache-2.0 |
| httpcore | 1.0.9 | BSD-3-Clause |
| httpcore2 | 2.18.1 | BSD-3-Clause |
| httpx | 0.29.0 | BSD-3-Clause |
| httpx2 | 2.18.1 | BSD-3-Clause |
| huggingface_hub | 2.8.0 | Apache Software License |
| idna | 3.22 | BSD-3-Clause |
| jaraco.classes | 3.4.0 | MIT License |
| jaraco.context | 6.1.2 | MIT |
| jaraco.functools | 4.6.0 | MIT |
| Jinja2 | 3.1.6 | BSD License |
| joblib | 1.6.0 | BSD-3-Clause |
| jsonschema | 4.26.0 | MIT |
| jsonschema-specifications | 2025.9.1 | MIT |
| keyring | 25.7.0 | MIT |
| lazy-loader | 0.6 | BSD-3-Clause |
| librosa | 1.0.1 | ISC License (ISCL) |
| llvmlite | 0.50.0 | BSD-2-Clause AND Apache-2.0 WITH LLVM-exception |
| lxml | 6.2.1 | BSD-3-Clause |
| Markdown | 3.11.4 | BSD-3-Clause |
| MarkupSafe | 3.0.3 | BSD-3-Clause |
| mcp | 2.4.0 | MIT License |
| mcp-types | 2.4.0 | MIT License |
| more-itertools | 11.2.1 | MIT |
| mpmath | 1.3.0 | BSD License |
| msgpack | 1.2.4 | Apache-2.0 |
| multidict | 7.3.0 | Apache-2.0 |
| narwhals | 2.31.0 | MIT |
| networkx | 3.7 | BSD-3-Clause |
| numba | 0.68.1 | BSD License |
| numpy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| nvidia-ml-py | 13.620.70 | BSD License |
| onnxruntime | 1.32.0 | MIT License |
| open_clip_torch | 4.3.0 | MIT License |
| openpyxl | 3.1.5 | MIT License |
| opentelemetry-api | 1.46.2 | Apache-2.0 |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause |
| pathvalidate | 3.3.1 | MIT License |
| pefile | 2024.8.26 | MIT |
| pillow | 13.0.0 | MIT-CMU |
| piper-tts | 1.9.2 | GPL-3.0-or-later |
| platformdirs | 4.16.0 | MIT |
| playwright | 1.66.1 | Apache-2.0 |
| pooch | 1.9.0 | BSD-3-Clause |
| primp | 2.0.2 | MIT License |
| propcache | 0.5.4 | Apache-2.0 |
| protobuf | 7.37.1 | BSD-3-Clause |
| psutil | 7.2.2 | BSD-3-Clause |
| pycparser | 3.12 | BSD-3-Clause |
| pydantic | 2.14.4 | MIT |
| pydantic_core | 2.50.5 | MIT |
| pyinstaller | 6.22.3 | GNU General Public License v2 (GPLv2) |
| pyinstaller-hooks-contrib | 2026.11 | Apache Software License; GNU General Public License v2 (GPLv2) |
| PyJWT | 2.15.1 | MIT |
| pypdf | 7.4.2 | BSD-3-Clause |
| PySide6 | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| PySide6_Addons | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| PySide6_Essentials | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| PySide6_Pdf | 6.12.1.140 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| PySide6_WebEngine | 6.12.1.140 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| python-dateutil | 4.0.0 | BSD-3-Clause |
| python-docx | 1.2.0 | MIT License |
| python-multipart | 0.0.37 | Apache-2.0 |
| python-pptx | 1.0.2 | MIT License |
| pytz | 2026.6 | MIT License |
| pywin32 | 312 | Python Software Foundation License |
| pywin32-ctypes | 0.2.3 | BSD-3-Clause |
| pywinauto | 0.6.9 | BSD License |
| PyYAML | 6.0.5 | MIT License |
| referencing | 0.37.0 | MIT |
| regex | 2026.12.10 | Apache-2.0 AND CNRI-Python |
| requests | 2.34.2 | Apache Software License |
| rpds-py | 2026.9.1 | MIT |
| safetensors | 0.8.0 | Apache Software License |
| scikit-learn | 1.10.0 | BSD-3-Clause |
| scipy | 1.18.1 | BSD License |
| setuptools | 78.1.0 | MIT License |
| shiboken6 | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| six | 1.17.0 | MIT License |
| soundfile | 0.14.0 | BSD License |
| soxr | 1.2.0 | LGPL-2.1-or-later |
| sqlite-vec | 0.1.9 | MIT License, Apache License, Version 2.0 |
| sse-starlette | 4.0.1 | BSD-3-Clause |
| starlette | 1.11.2 | BSD-3-Clause |
| sympy | 1.14.0 | BSD License |
| tabulate | 0.10.0 | MIT |
| threadpoolctl | 3.8.0 | BSD-3-Clause |
| tiktoken | 0.14.0 | MIT License |
| timm | 1.0.32 | Apache Software License |
| tokenizers | 0.23.3 | Apache Software License |
| torch | 2.11.0+cu128 | BSD-3-Clause |
| torchvision | 0.26.0+cu128 | BSD |
| tqdm | 4.70.2 | MPL-2.0 AND MIT |
| trafilatura | 2.4.0 | Apache-2.0 |
| truststore | 0.10.5 | MIT |
| typing-inspection | 0.4.5 | MIT |
| typing_extensions | 4.16.0 | PSF-2.0 |
| tzdata | 2026.6 | Apache-2.0 |
| tzlocal | 5.4.5 | MIT |
| urllib3 | 2.8.1 | MIT |
| uvicorn | 0.58.0 | BSD-3-Clause |
| wcwidth | 0.9.6 | MIT License |
| xlsxwriter | 3.3.7 | BSD-2-Clause |
| yarl | 1.25.1 | Apache-2.0 |
| youtube-transcript-api | 1.2.6 | MIT License |
| yt-dlp | 2026.12.12 | Unlicense |

## Python packages of ACE-Step

Downloaded by the user with "AI songs", in a folder of their own.

| Package | Version | Licence |
|---|---|---|
| absl-py | 2.4.0 | Apache-2.0 |
| accelerate | 1.12.0 | Apache Software License |
| ace-step | 1.5.0 | MIT |
| aiofiles | 24.1.0 | Apache Software License |
| aiohappyeyeballs | 2.6.1 | Python Software Foundation License |
| aiohttp | 3.13.3 | Apache-2.0 AND MIT |
| aiosignal | 1.4.0 | Apache Software License |
| annotated-doc | 0.0.4 | MIT |
| annotated-types | 0.7.0 | MIT License |
| anyio | 4.12.1 | MIT |
| attrs | 25.4.0 | MIT |
| bitsandbytes | 0.51.0 | MIT |
| brotli | 1.2.0 | MIT |
| certifi | 2026.1.4 | Mozilla Public License 2.0 (MPL 2.0) |
| cffi | 2.0.0 | MIT |
| charset-normalizer | 3.4.4 | MIT |
| click | 8.3.1 | BSD-3-Clause |
| colorama | 0.4.6 | BSD License |
| contourpy | 1.3.3 | BSD License |
| cycler | 0.12.1 | BSD License |
| diffusers | 0.37.1 | Apache Software License |
| diskcache | 5.6.3 | Apache Software License |
| einops | 0.8.2 | MIT License |
| einx | 0.3.0 | MIT License |
| fastapi | 0.128.0 | MIT |
| ffmpy | 1.0.0 | MIT |
| filelock | 3.20.3 | Unlicense |
| fonttools | 4.61.1 | MIT |
| frozendict | 2.4.7 | GNU Lesser General Public License v3 (LGPLv3) |
| frozenlist | 1.8.0 | Apache-2.0 |
| fsspec | 2026.1.0 | BSD-3-Clause |
| gguf | 0.19.0 | MIT License |
| gradio | 6.2.0 | Apache-2.0 |
| gradio_client | 2.0.2 | Apache-2.0 |
| groovy | 0.1.2 | MIT License |
| grpcio | 1.78.0 | Apache-2.0 |
| h11 | 0.16.0 | MIT License |
| httpcore | 1.0.9 | BSD-3-Clause |
| httptools | 0.7.1 | MIT |
| httpx | 0.28.1 | BSD License |
| huggingface-hub | 0.36.0 | Apache Software License |
| idna | 3.11 | BSD-3-Clause |
| importlib_metadata | 8.7.1 | Apache-2.0 |
| Jinja2 | 3.1.6 | BSD License |
| kiwisolver | 1.4.9 | BSD License |
| lightning | 2.6.1 | Apache Software License |
| lightning-utilities | 0.15.2 | Apache-2.0 |
| llvmlite | 0.46.0 | BSD-2-Clause AND Apache-2.0 WITH LLVM-exception |
| loguru | 0.7.3 | MIT License |
| lycoris_lora | 3.4.0 | Apache-2.0 |
| Markdown | 3.10.1 | BSD-3-Clause |
| markdown-it-py | 4.0.0 | MIT License |
| MarkupSafe | 3.0.3 | BSD-3-Clause |
| matplotlib | 3.10.8 | Python Software Foundation License |
| mdurl | 0.1.2 | MIT License |
| modelscope | 1.34.0 | Apache-2.0 |
| mpmath | 1.3.0 | BSD License |
| multidict | 6.7.1 | Apache License 2.0 |
| nano-vllm | 0.2.0 | MIT |
| networkx | 3.6.1 | BSD-3-Clause |
| numba | 0.63.1 | BSD License |
| numpy | 2.3.5 | BSD License |
| orjson | 3.11.5 | Apache-2.0 OR MIT |
| packaging | 26.0 | Apache-2.0 OR BSD-2-Clause |
| pandas | 2.3.3 | BSD License |
| peft | 0.18.1 | Apache Software License |
| pillow | 12.1.0 | MIT-CMU |
| propcache | 0.4.1 | Apache Software License |
| protobuf | 6.33.5 | 3-Clause BSD License |
| psutil | 7.2.1 | BSD-3-Clause |
| pycparser | 3.0 | BSD-3-Clause |
| pydantic | 2.12.5 | MIT |
| pydantic_core | 2.41.5 | MIT |
| pydub | 0.25.1 | MIT License |
| Pygments | 2.19.2 | BSD License |
| pyparsing | 3.3.2 | MIT |
| python-dateutil | 2.9.0.post0 | BSD License; Apache Software License |
| python-dotenv | 1.2.1 | BSD-3-Clause |
| python-multipart | 0.0.22 | Apache-2.0 |
| pytorch-lightning | 2.6.1 | Apache Software License |
| pytorch-wavelets | 1.3.0 | "Free To Use But Restricted" in its package data |
| pytz | 2025.2 | MIT License |
| PyWavelets | 1.9.0 | MIT AND BSD-3-Clause |
| PyYAML | 6.0.3 | MIT License |
| regex | 2026.1.15 | Apache-2.0 AND CNRI-Python |
| requests | 2.32.5 | Apache Software License |
| rich | 14.3.1 | MIT License |
| safehttpx | 0.1.7 | MIT License |
| safetensors | 0.7.0 | Apache Software License |
| scipy | 1.17.0 | BSD License |
| semantic-version | 2.10.0 | BSD License |
| setuptools | 71.1.0 | MIT License |
| shellingham | 1.5.4 | ISC License (ISCL) |
| six | 1.17.0 | MIT License |
| soundfile | 0.13.1 | BSD License |
| starlette | 0.50.0 | BSD-3-Clause |
| sympy | 1.14.0 | BSD License |
| tensorboard | 2.20.0 | Apache Software License |
| tensorboard-data-server | 0.7.2 | Apache Software License |
| tokenizers | 0.22.2 | Apache Software License |
| toml | 0.10.2 | MIT License |
| tomlkit | 0.13.3 | MIT License |
| torch | 2.7.1+cu128 | BSD License |
| torchao | 0.16.0 | BSD-3-Clause (from its repository; the package does not say) |
| torchaudio | 2.7.1+cu128 | BSD License |
| torchcodec | 0.10.0 | BSD 3-Clause License |
| torchmetrics | 1.8.2 | Apache Software License |
| torchvision | 0.22.1+cu128 | BSD |
| tqdm | 4.67.1 | MIT License; Mozilla Public License 2.0 (MPL 2.0) |
| transformers | 4.57.6 | Apache Software License |
| typer | 0.21.1 | MIT |
| typer-slim | 0.21.2 | MIT |
| typing-inspection | 0.4.2 | MIT |
| typing_extensions | 4.15.0 | PSF-2.0 |
| tzdata | 2025.3 | Apache-2.0 |
| urllib3 | 2.6.3 | MIT |
| uvicorn | 0.40.0 | BSD-3-Clause |
| vector-quantize-pytorch | 1.27.20 | MIT License |
| watchfiles | 1.1.1 | MIT License |
| websockets | 16.0 | BSD-3-Clause |
| Werkzeug | 3.1.5 | BSD-3-Clause |
| win32_setctime | 1.2.0 | MIT License |
| xxhash | 3.6.0 | BSD License |
| yarl | 1.22.0 | Apache Software License |
| zipp | 3.23.0 | MIT |
