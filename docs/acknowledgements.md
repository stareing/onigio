# Open-source projects Onigio is built on

Onigio stands on a lot of open-source work. This page lists the projects that do the heavy lifting in the desktop app and on onigio.com, with a link to each. The full license texts ship with the app (`THIRD_PARTY_LICENSES.txt` in the install folder).

## Desktop app

| Project | What it does in Onigio |
| --- | --- |
| [Tauri](https://tauri.app) | The app shell on Windows and Linux: windows, tray, installer, system integration. |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Runs the on-device speech models for [voice conversation](voice.md): recognition, voice activity detection and speech synthesis. |
| [ONNX Runtime](https://onnxruntime.ai) | The inference engine underneath the on-device speech models. |
| [enigo](https://github.com/enigo-rs/enigo) | Mouse and keyboard input for [computer use](computer-use.md). |
| [Candle](https://github.com/huggingface/candle) | Runs some of the on-device speech models, including Smart Turn, in Rust. |
| [DuckDB](https://duckdb.org) | Local data analysis on files you hand to the agent. |
| [SQLite](https://sqlite.org) via [rusqlite](https://github.com/rusqlite/rusqlite) | Local session history and settings. |

## On-device speech models

| Model | Used for |
| --- | --- |
| [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) | Speech recognition. |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | Higher-quality speech synthesis. |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Lightweight Chinese and English speech synthesis on the CPU. |
| [SenseVoice](https://github.com/FunAudioLLM/SenseVoice) and [Paraformer](https://github.com/modelscope/FunASR) | Fast speech recognition, also used while you are still talking. |
| [Silero VAD](https://github.com/snakers4/silero-vad) | Detects when someone is speaking. |
| [Smart Turn](https://github.com/pipecat-ai/smart-turn) | Decides whether you have finished your sentence, so the agent does not cut in mid-thought. |

## Rendering answers (desktop app and web)

| Project | What it renders |
| --- | --- |
| [Mermaid](https://mermaid.js.org) | Flowcharts, sequence diagrams and other diagrams. |
| [KaTeX](https://katex.org) | Math. |
| [Apache ECharts](https://echarts.apache.org), [Plotly](https://plotly.com/javascript/), [Recharts](https://recharts.org) | Charts. |
| [Markmap](https://markmap.js.org) | Mind maps from Markdown. |
| [alphaTab](https://www.alphatab.net), [OpenSheetMusicDisplay](https://opensheetmusicdisplay.org), [abcjs](https://www.abcjs.net) | Playable sheet music and guitar tabs. |
| [3Dmol.js](https://3dmol.csb.pitt.edu) and [SmilesDrawer](https://github.com/reymond-group/smilesDrawer) | Molecules and chemical formulas. |
| [Leaflet](https://leafletjs.com) | Maps. |
| [three.js](https://threejs.org) | 3D models. |
| [highlight.js](https://highlightjs.org) | Code highlighting. |

## Editing, terminal and media

| Project | What it does |
| --- | --- |
| [CodeMirror](https://codemirror.net) | The text and Markdown editors. |
| [xterm.js](https://xtermjs.org) | The terminal in the agent workspace. |
| [xgplayer](https://github.com/bytedance/xgplayer) and [hls.js](https://github.com/video-dev/hls.js) | Video playback on onigio.com. |
| [OpenCC](https://github.com/BYVoid/OpenCC) via [opencc-js](https://github.com/nk2028/opencc-js) | Traditional Chinese interface, converted from Simplified. |

## Website

| Project | What it does |
| --- | --- |
| [Next.js](https://nextjs.org) and [React](https://react.dev) | The onigio.com front end. |
| [Django](https://www.djangoproject.com) and [Django REST framework](https://www.django-rest-framework.org) | The onigio.com back end. |
| [Umami](https://umami.is) | Privacy-friendly visitor statistics. |

Thank you to everyone who maintains these projects. If you maintain one of them and something here is wrong, [open an issue](https://github.com/stareing/onigio/issues/new/choose).
