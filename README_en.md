# Z-FLAC

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net/capabilities.html?cat=media](https://zpascal.net/capabilities.html?cat=media) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/Z-Flac/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

**Z-FLAC is a standalone, pure Pascal native FLAC encoder/decoder library for FPC and Delphi.**

---

## What this repository is for

- **Native FLAC encoding and decoding**: encodes PCM/WAV to native FLAC streams and decodes FLAC back to PCM/WAV, with `STREAMINFO` / `VORBIS_COMMENT` metadata handling, CRC-8/CRC-16 and MD5 verification, plus streaming and in-memory APIs.
- **Pure Pascal, zero external dependencies**: uses only the standard RTL units `SysUtils`, `Classes` and `Math`; it does not link libFLAC, FFmpeg or any other C library. The 8 units under `src/` can be copied directly into your own project.
- **One source tree, two compilers**: the same source compiles with FPC 3.2.2 / Lazarus 4.8 and Delphi 13, and has passed the library self-test and bidirectional interoperability tests with FLAC 1.5.0 on Windows x64.
- **Free to modify and integrate**: MIT licensed, straightforward code, no framework constraints; modify, trim and integrate it as your project requires.
- **Lower integration and token overhead**: this is a complete component after extraction, with APIs, verification results and demos ready to use. Integrating it into a new project or asking an AI to modify it does not require reading through a large framework again.

### Typical use cases

- Desktop tools, audio converters, compression/archiving utilities and recording software that need FLAC import/export.
- Players and audio pipelines that only need FLAC encoding or decoding without pulling in FFmpeg, libFLAC or other external dependencies.
- Pascal projects sensitive to deployment size, source control and cross-compiler compatibility.
- Reference projects for learning the FLAC bitstream format and a pure Pascal codec implementation.

If you need container muxing, playback, capture, streaming or a fuller media pipeline, this repository does not cover those responsibilities; choose a fuller media stack such as Z MediaKit, the MiniAudio Pascal port or FFmpeg. Z-FLAC can also serve as the underlying FLAC codec component inside such stacks.

---

## Standalone component note

Z-FLAC was originally the `Z.FLAC.*` component deeply bound to the foundation libraries inside the Z ecosystem. After extraction it is a small standalone project that can be freely copied, modified, distributed and integrated into any FPC/Delphi project without depending on or pulling in any Z unit.

---

## Algorithms, copyright and patents

> This section is not legal advice. For commercial use, consult a qualified lawyer in your jurisdiction.

- **Copyright and license**: the Pascal source code and documentation were written by the author and are released under the MIT license in [`LICENSE`](LICENSE) (Copyright (c) 2026 Lao Zhang). MIT permits use, copying, modification, merging, publication, distribution, sublicensing and selling, provided the copyright and permission notices are retained.
- **Format and implementation**: FLAC is an open audio compression format; its current formal specification is RFC 9639. This repository implements the bitstream defined by that public specification and contains or links no libFLAC, Xiph.Org reference or FFmpeg code.
- **Algorithms**: fixed prediction, linear predictive coding (LPC), Golomb-Rice coding, MD5 and CRC are public mathematical and engineering methods. Copyright generally protects concrete code expression rather than abstract algorithms, mathematical formulas or format ideas; the scope of protection differs by jurisdiction, and this statement is not a legal guarantee.
- **Patents**: to the author's knowledge, the FLAC format and common implementations are not subject to a royalty-bearing patent pool, and no valid patent claim is known to cover this implementation. Patents are territorial and time-limited, and the author cannot guarantee the patent situation in any country or region; conduct your own search or seek legal advice before large-scale commercial distribution, hardware embedding or entry into litigation-active markets.
- **Names and marks**: `Z-FLAC` / `Z-Flac` indicates an independent FLAC implementation and does not imply official certification, sponsorship or endorsement by Xiph.Org; do not promote it as an official implementation.
- **No warranty**: the project is provided "as is", without any express or implied warranty; users bear the risks of use. See [`LICENSE`](LICENSE).

---

## Repository layout and usage

```text
src/        8 pure Pascal units: types, CRC, MD5, bit I/O, metadata, decoder, encoder, facade
demos/      Lazarus demo projects, the pmmake.pms build script, and screenshots/ (4 quality-50 JPG images)
README.md   Chinese documentation
README_en.md English documentation
LICENSE     MIT license
```

Add `src/` to your project's unit search path and use `FLAC` in your code to start encoding or decoding. The repository also includes 4 Lazarus demo projects and `demos/pmmake.pms`, so the project files can be regenerated and built with Pascal Make (pmmake).

---

## Project status and boundaries

- **Core capabilities**: ✅ native FLAC encoding, decoding, metadata, CRC-8/CRC-16, MD5, WAV and in-memory PCM APIs are implemented.
- **Dual-compiler verification**: ✅ FPC 3.2.2 / Lazarus 4.8 and Delphi 13 share the same source; all 1489 library self-tests passed on Windows x64, along with bidirectional interoperability tests with FLAC 1.5.0.
- **Demo projects**: ✅ all 4 Lazarus UI demos build and pass their self-tests, with project files managed by `demos/pmmake.pms`.
- **Cross-platform**: ⚠️ verified on Windows x64 only; Linux / macOS requires user verification.
- **Scope**: handles native FLAC streams and PCM/WAV only; no Ogg FLAC, random seek, container muxing, playback, capture or network streaming.

---

## License

**MIT** — take it, change it, redistribute it, no extra permission needed; keep the copyright and permission notices. See [`LICENSE`](LICENSE).

---

## Related projects: the Z audio/video technology family

The Z audio/video family consists of **audio/video application frameworks**, **basic video support libraries** and **basic audio support libraries**. The repositories have **no mandatory code dependency** on each other and each can be used standalone, yet they belong to one technical whole: the upper-layer application frameworks gather the codec libraries into a complete pure-Pascal media stack.

- **Audio/video application frameworks (upper layer, gathering the codec libraries)**
  - **[Z-MediaKit](https://github.com/PassByYou888/Z-MediaKit)** — pure-Pascal audio/video container, playback and streaming framework: natively muxes and demuxes MP4 / MKV / FLAC, drives the H.264 / H.265 video codecs and the MP3 / AAC / FLAC / Opus audio codecs (shipped in its `dep/` under their original `Z.*` names), and provides RTSP/RTMP push and pull plus an audio-master A/V-synchronised native player.
  - **[MiniAudioPortPascal](https://github.com/PassByYou888/MiniAudioPortPascal)** — application-level Pascal audio framework: gathers the four basic audio codec libraries (as `MA.MP3.*` / `MA.AAC.*` / `MA.FLAC.*` / `MA.Opus.*`) with the MiniAudio engine, playback/capture, mixing and spatial audio into one unified `MA.*` audio stack.
- **Basic video support libraries (video codecs, standalone repositories)**
  - **[Z-H264](https://github.com/PassByYou888/Z-H264)** — pure-Pascal H.264 Baseline codec library: Annex-B stream Reader/Writer facade, slice-parallel multithreaded encoder, multithreaded decoder, Win64 x64 SIMD, GPL-3.0-or-later.
  - **[Z-H265](https://github.com/PassByYou888/Z-H265)** — pure-Pascal H.265/HEVC intra-IRAP codec library: Annex-B stream Reader/Writer facade, 16x16-CTB intra encoder and decoder, slice-parallel multithreading and frame-batch decoding, Win64 x64 SIMD, GPL-3.0-or-later.
  - **[Z-GIF](https://gitee.com/passbyyou888/Z-GIF)** — pure-Pascal GIF87a/GIF89a codec library: full LZW, exact/median-cut 256-colour quantisation, Floyd-Steinberg dithering, transparency, interlacing, delta-optimised animation, frame compositing, TMRaster facade, GPL-3.0-or-later.
- **Basic audio support libraries (audio codecs, mutually independent)**
  - **[Z-MP3](https://github.com/PassByYou888/Z-MP3)** — standalone pure-Pascal MP3 codec library (MPEG-1 Layer III encoder + decoder with WAV / ID3 / Xing-LAME support).
  - **[Z-AAC](https://github.com/PassByYou888/Z-AAC)** — standalone pure-Pascal AAC-LC codec library (ADTS / M4A / WAV I/O).
  - **[Z-Flac](https://github.com/PassByYou888/Z-Flac)** — standalone pure-Pascal native FLAC codec library.
  - **[Z-Opus](https://github.com/PassByYou888/Z-Opus)** — standalone pure-Pascal Opus (CELT-only) and Ogg Opus codec library.
- **Build tool**: **[Z-PasMake / pmmake](https://github.com/PassByYou888/Z-PasMake)** — generates and builds the demo projects of these repositories.

**Where this repository fits**: this repository (Z-Flac) is a **basic audio support library** covering a single audio format; the four basic audio libraries do not depend on each other. [MiniAudioPortPascal](https://github.com/PassByYou888/MiniAudioPortPascal) is the application-level audio framework that gathers them; [Z-MediaKit](https://github.com/PassByYou888/Z-MediaKit) joins the audio codecs with video ([Z-H264](https://github.com/PassByYou888/Z-H264), [Z-H265](https://github.com/PassByYou888/Z-H265)), MP4 / MKV / FLAC container muxing, playback and RTSP/RTMP streaming (its `dep/` carries these audio codec units under the `Z.MP3.*` / `Z.AAC.*` / `Z.FLAC.*` / `Z.Opus.*` names).

---

## Technology Systems

Classified by source files:

- Audio Codec & Speech (S16)

---

## Code Statistics

- Code lines (non-empty, non-comment): 6,883
- Physical lines: 8,360
- Code files: 18
- Language breakdown: Pascal 6,883 (100.0%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 75,955 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 1,519,100 input tokens, about 607,640 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥30.08 ($4.24)
- Claude (Claude Sonnet 5.5/5.6): about ¥64.71 ($9.11)
- GPT (GPT-6.2 Sol): about ¥64.71 ($9.11)

---

## All demo screenshots

These screenshots come from the four bundled Lazarus demo projects. They were converted to quality-50 JPG with the MemoryRaster library and stored under `demos\screenshots\`.

**_990_FLAC_HelloWorld**: quick-start self-test running a native FLAC encode/decode round trip and showing the log.

![](demos/screenshots/_990_FLAC_HelloWorld.jpg)

**_991_FLAC_Encode**: encode workbench that turns a PCM WAV into native FLAC and verifies the generated stream by reading it back.

![](demos/screenshots/_991_FLAC_Encode.jpg)

**_992_FLAC_Decode**: decode workbench that inspects a FLAC stream, decodes native FLAC back to PCM WAV and verifies CRC and MD5.

![](demos/screenshots/_992_FLAC_Decode.jpg)

**_993_FLAC_LevelLab**: compression-level lab that sweeps levels 0..8 on one multi-tone WAV, compares bytes, ratio and time, and verifies each level bit-exactly.

![](demos/screenshots/_993_FLAC_LevelLab.jpg)

---

## About the author

**Lao Zhang (QQ: 600585)**

A developer who prefers shipping low-level capabilities as standalone components that can be picked up and used directly. Z-FLAC was extracted from the Z ecosystem so that anyone who needs FLAC encoding and decoding does not have to bring in the entire framework first.

Issues, PRs and direct integration are welcome. **Please compile and verify it against your own scenario before adopting it.**

---

*Started in 2026, maintained in public.*
