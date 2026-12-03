# Third-party notices

Gatefold 2 is proprietary software ([EULA](EULA.md)); the 1.x source (`v1.*` tags) is under the [MIT License](LICENSE). Full license texts ship with each package.

The foo_gatefold component:

| Component | Author | License |
|---|---|---|
| foobar2000 SDK | Peter Pawlowski | BSD-style |
| pfc | Peter Pawlowski | zlib-style |
| JSON for Modern C++ | Niels Lohmann | MIT |
| Microsoft Edge WebView2 SDK (static loader) | Microsoft Corporation | BSD-3-Clause-style |
| Signalsmith Stretch, Signalsmith Linear | Geraint Luff / Signalsmith Audio | MIT |

The interface:

| Files | Project | License | License text |
|---|---|---|---|
| `fonts/inter-*.woff2` | Inter — © 2016 The Inter Project Authors | SIL Open Font License 1.1 | `fonts/OFL.txt` |
| `js/vendor/ort/*` | ONNX Runtime Web 1.22.0 — © Microsoft Corporation | MIT | `js/vendor/ort/LICENSE` |
| `js/vendor/kuromoji.js` | kuromoji.js 0.1.2 — © 2014 Takuya Asano (changed: its dictionary loader takes files from the page) | Apache License 2.0 | `js/vendor/kuromoji-LICENSE.txt`, `js/vendor/kuromoji-NOTICE.md` |
| `js/autotag/chromaprint.js` | A port of Chromaprint's fingerprint algorithm (its MIT-licensed part) — © 2010–2016 Lukas Lalinsky | MIT | `js/autotag/LICENSE-chromaprint.txt` |

Installed by the Gatefold installer or used from your system:

| Software | License | Source |
|---|---|---|
| foobar2000 | Freeware; only unmodified installers may be redistributed | https://www.foobar2000.org/license |
| Microsoft Edge WebView2 Runtime | Microsoft software license | https://developer.microsoft.com/microsoft-edge/webview2/ |

Downloaded by the theme only when you turn on «Sound analysis (AI)» (not bundled, not in the installer):

| Files | License | Source |
|---|---|---|
| Discogs-EffNet and its classification heads (mood, danceability, voice/instrumental, …) — Music Technology Group, Universitat Pompeu Fabra; heads converted to ONNX, weights unchanged | **CC BY-NC-SA 4.0** — non-commercial use only | https://essentia.upf.edu/models.html |
| ONNX Runtime Web WebAssembly binary — Microsoft | MIT | https://github.com/microsoft/onnxruntime |

Downloaded by the theme only when you turn on «Romaji for Japanese songs» (not bundled, not in the installer):

| Files | License | Source |
|---|---|---|
| kuromoji's dictionary (12 `.dat.gz` files, built from mecab-ipadic-2.7.0-20070801) | Apache License 2.0; IPADIC: its own permissive license (NAIST), see `js/vendor/kuromoji-NOTICE.md` | https://www.npmjs.com/package/kuromoji |

Downloaded by the theme only when you open «Equalizer → Headphones» (not bundled; kept in the `eq-db` branch of the releases repository):

| Data | License | Source |
|---|---|---|
| Headphone frequency-response measurements, targets and the parametric equalizer settings computed from them with AutoEq — © Jaakko Pasanen and the measurement authors (oratory1990, Rtings, Innerfidelity, HypetheSonics, Headphone.com and others) | MIT (AutoEq) | https://github.com/jaakkopasanen/AutoEq |

Online services are used only through their public APIs, or — when you turn them on yourself — through unofficial interfaces described in the README. Trademarks belong to their owners. Gatefold is not affiliated with foobar2000, YouTube/Google, Apple, Deezer, MusicBrainz, LRCLIB, Musixmatch, NetEase, Tencent or Kugou.
