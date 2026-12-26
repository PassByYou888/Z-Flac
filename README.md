# Z-FLAC

> **Z 系开源项目导航**：本项目属于 Z 系开源生态。项目入口 [zpascal.net/capabilities.html?cat=media](https://zpascal.net/capabilities.html?cat=media) · 能力与下载总览 [zpascal.net](https://zpascal.net/) · 桌面工作台 [Z-Studio](https://zpascal.net/zstudio.html) · 开源主页 [GitHub @PassByYou888](https://github.com/PassByYou888) · 问题反馈 [Issues](https://github.com/PassByYou888/Z-Flac/issues)

> 中文版：[README.md](README.md) | English version: [README_en.md](README_en.md)

> **开发理念：以人类为中心，借助 AI 的力量。** 老张的所有项目都坚持这一原则：离开 AI 之后，人类仍然可以胜任并接手现有的开发。例如，你现在使用一个仓库的代码继续开发，可以完全脱离 AI，依靠源码、文档和常规工程流程独立完成；AI 只是加速开发的力量，不是接手项目的门槛。

**Z-FLAC 是一个独立的纯 Pascal 原生 FLAC 编解码库，兼容 FPC 与 Delphi。**

---

## 这个仓库有什么用

- **原生 FLAC 编解码**：支持把 PCM/WAV 编码为原生 FLAC 流，也支持把 FLAC 解码回 PCM/WAV；包含 `STREAMINFO` / `VORBIS_COMMENT` 元数据读写、CRC-8/CRC-16、MD5 校验，并提供流式与内存接口。
- **纯 Pascal，零外部依赖**：只使用标准 RTL 的 `SysUtils`、`Classes`、`Math`，不链接 libFLAC、FFmpeg 或其它 C 库；`src/` 下的 8 个单元可直接复制到自己的工程。
- **同一份源码兼容双编译器**：FPC 3.2.2 / Lazarus 4.8 与 Delphi 13 共用同一套源码，已在 Windows x64 下通过库自测与 FLAC 1.5.0 双向互通验证。
- **可自由修改与集成**：MIT 许可，代码结构直白，无框架约束，可按项目需要修改、裁剪并集成。
- **降低集成成本与 token 开销**：这是一个剥离后的完善组件，接口、验证结论和演示都已就绪；接入新项目或让 AI 继续修改时，不需要重新阅读庞大的 Z 体系。

### 适用场景

- 需要导入/导出 FLAC 的桌面工具、音频转换器、压缩/归档工具和录音软件。
- 只需要 FLAC 编码或解码，不想引入 FFmpeg、libFLAC 等外部依赖的播放器与音频处理管线。
- 对部署体积、源码可控性和跨编译器兼容性敏感的 Pascal 项目。
- 学习 FLAC 码流格式以及纯 Pascal 编解码实现的参考工程。

如果需要容器封装、播放、采集、推流或更完整的媒体管线，本仓库不承担这些职责，应选择更完整的媒体体系，例如 Z 系 MediaKit、MiniAudio 的 Pascal 移植版或 FFmpeg。Z-FLAC 也可以作为这些体系底层的 FLAC 编解码组件使用。

---

## 独立组件说明

Z-FLAC 原本是 Z 系中深度绑定基础库的 `Z.FLAC.*` 组件；剥离后它成为一个独立小项目，可以直接复制、修改、分发并集成到任意 FPC/Delphi 工程中，不依赖也不再引入 Z 体系的任何单元。

---

## 算法、著作权与专利说明

> 本节不是法律意见。商业使用请结合所在法域咨询专业律师。

- **著作权与许可**：本仓库的 Pascal 源码与文档由作者编写，按根目录 [`LICENSE`](LICENSE) 中的 MIT 协议发布（Copyright (c) 2026 老张）。MIT 允许使用、复制、修改、合并、发布、分发、再许可和出售，条件是保留版权声明与许可声明。
- **格式与实现**：FLAC 是公开的音频压缩格式规范，当前正式规范为 RFC 9639。本仓库实现该公开规范定义的位流，不包含 libFLAC、Xiph.Org 参考实现或 FFmpeg 的源码，也不链接这些库。
- **算法**：固定预测、线性预测（LPC）、Golomb-Rice 编码、MD5 和 CRC 都是公开的数学与工程方法。著作权通常保护具体代码表达，不延及抽象算法、数学公式或格式思想；不同法域的具体认定不同，本说明不构成法律保证。
- **专利**：就作者所知，FLAC 格式及常见实现没有需要支付许可费的专利池，也未发现本实现落入已知有效专利的主张。专利具有地域性和时效性，作者无法对任何国家或地区的专利状况作保证；计划大规模商业分发、硬件嵌入或进入专利活跃市场时，请自行检索或寻求法律意见。
- **名称与标识**：`Z-FLAC` / `Z-Flac` 用于表明这是一个独立的 FLAC 实现，不代表 Xiph.Org 的官方认证、赞助或背书，请勿以官方实现的名义宣传。
- **无担保**：本项目按“现状”提供，不提供任何明示或暗示担保，使用风险由使用者自行承担，详见 [`LICENSE`](LICENSE)。

---

## 仓库结构与使用

```text
src/      8 个纯 Pascal 单元：类型、CRC、MD5、位读写、元数据、解码器、编码器、门面
demos/    Lazarus 演示工程、pmmake.pms 构建脚本与 screenshots/（4 张 q50 JPG 截图）
README.md 中文说明
README_en.md 英文说明
LICENSE   MIT 许可证
```

把 `src/` 加入工程单元搜索路径，在代码中 `uses FLAC` 即可开始编码或解码。仓库同时提供 4 个 Lazarus 演示工程和 `demos/pmmake.pms`，可用 Pascal Make（pmmake）重新生成工程文件并构建。

---

## 项目状态与边界

- **核心能力**：✅ 原生 FLAC 编码、解码、元数据、CRC-8/CRC-16、MD5、WAV 与内存 PCM 接口均已实现。
- **双编译器验证**：✅ FPC 3.2.2 / Lazarus 4.8 与 Delphi 13 共用同一份源码；Windows x64 下 1489 项库自测全部通过，并与 FLAC 1.5.0 完成双向互通验证。
- **演示工程**：✅ 4 个 Lazarus UI 演示均通过构建与自测，由 `demos/pmmake.pms` 统一管理工程文件。
- **跨平台**：⚠️ 目前仅在 Windows x64 实测；Linux / macOS 需使用者自行验证。
- **能力边界**：仅处理原生 FLAC 流与 PCM/WAV；不包含 Ogg FLAC、随机 Seek、容器封装、播放、采集或网络推流。

---

## 许可证

**MIT** —— 拿去用，拿去改，拿去分发，不需要额外授权；保留版权声明与许可声明即可。详见 [`LICENSE`](LICENSE)。

---

## 相关项目：Z 系音视频技术体系

Z 系音视频技术体系由**音视频应用框架**、**基础视频支持库**和**基础音频支持库**组成。各仓库之间**没有强制代码依赖**，都能单独复制使用；但在技术体系上它们同属一个整体，由上层应用框架把编解码库集结成一套完整的纯 Pascal 媒体栈。

- **音视频应用框架（上层，集结编解码库）**
  - **[Z-MediaKit](https://github.com/PassByYou888/Z-MediaKit)** —— 纯 Pascal 音视频容器、播放与流媒体框架：原生完成 MP4 / MKV / FLAC 的封装与解封装，调度 H.264 / H.265 视频编解码与 MP3 / AAC / FLAC / Opus 音频编解码（在 `dep/` 中以 `Z.*` 原名随库提供），支持 RTSP / RTMP 推流拉流和以音频为主时钟的原生播放器。
  - **[MiniAudioPortPascal](https://github.com/PassByYou888/MiniAudioPortPascal)** —— 应用级 Pascal 音频框架：把 MP3 / AAC / FLAC / Opus 四个基础音频编解码库（以 `MA.MP3.*` / `MA.AAC.*` / `MA.FLAC.*` / `MA.Opus.*` 形态）连同 MiniAudio 引擎、播放与采集、混音和空间音效集结为一套统一的 `MA.*` 音频栈。
- **基础视频支持库（视频编解码，独立仓库）**
  - **[Z-H264](https://github.com/PassByYou888/Z-H264)** —— 纯 Pascal H.264 Baseline 编解码库：Annex-B 裸流读写门面、片级并行多线程编码、多线程解码、Win64 x64 SIMD，GPL-3.0-or-later。
  - **[Z-H265](https://github.com/PassByYou888/Z-H265)** —— 纯 Pascal H.265/HEVC 帧内 IRAP 编解码库：Annex-B 裸流读写门面、16x16 CTB 帧内编码与解码、片级并行多线程和帧级批解码、Win64 x64 SIMD，GPL-3.0-or-later。
  - **[Z-GIF](https://gitee.com/passbyyou888/Z-GIF)** —— 纯 Pascal GIF87a/GIF89a 编解码库：完整 LZW、精确/中位切分 256 色量化、Floyd-Steinberg 抖动、透明、隔行、delta 动画优化、逐帧合成、TMRaster 门面，GPL-3.0-or-later。
- **基础音频支持库（音频编解码，四个库互不依赖）**
  - **[Z-MP3](https://github.com/PassByYou888/Z-MP3)** —— 独立的纯 Pascal MP3 编解码库（MPEG-1 Layer III 编码器 + 解码器，支持 WAV / ID3 / Xing-LAME）。
  - **[Z-AAC](https://github.com/PassByYou888/Z-AAC)** —— 独立的纯 Pascal AAC-LC 编解码库（支持 ADTS / M4A / WAV 读写）。
  - **[Z-Flac](https://github.com/PassByYou888/Z-Flac)** —— 独立的纯 Pascal 原生 FLAC 编解码库。
  - **[Z-Opus](https://github.com/PassByYou888/Z-Opus)** —— 独立的纯 Pascal Opus（CELT-only）与 Ogg Opus 编解码库。
- **构建工具**：**[Z-PasMake / pmmake](https://github.com/PassByYou888/Z-PasMake)** —— 上述仓库的演示工程统一由 pmmake 生成与构建。

**本仓库在体系中的位置**：本仓库（Z-Flac）是**基础音频支持库**，只解决一种音频格式的编解码；四个基础音频库之间互不依赖。把它们集结成应用级音频框架的是 [MiniAudioPortPascal](https://github.com/PassByYou888/MiniAudioPortPascal)；把音频编解码与视频（[Z-H264](https://github.com/PassByYou888/Z-H264)、[Z-H265](https://github.com/PassByYou888/Z-H265)）连同 MP4 / MKV / FLAC 容器封装、播放与 RTSP / RTMP 推拉流连成一体的是 [Z-MediaKit](https://github.com/PassByYou888/Z-MediaKit)（其 `dep/` 中以 `Z.MP3.*` / `Z.AAC.*` / `Z.FLAC.*` / `Z.Opus.*` 形态带入这些音频编解码单元）。

---

## 技术体系构成

按项目源码文件归类：

- 音频编解码与语音体系（S16）

---

## 代码量统计

- 代码行（非空、非注释）：6,883 行
- 物理行：8,360 行
- 代码文件：18 个
- 语言构成：Pascal 6,883 行（100.0%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），按统计学估算，平均每个项目会失败 3 次以上；这里按 3 次失败保守计算（1 次成功 + 3 次失败重试，共 4 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。
>
> 所有项目都不是凭空造出来的，而是在反反复复的失败、跌倒与重试中不断尝试做出来的，这也是 AI 智能体开发项目的常态。在智能体与 AI 时代普及之前，作者经常推翻自己的设计与架构；每一次推翻都是一次进步，每一次推翻也都是从头再来。大家可以从 ZServer4D，以及从 ZNet 到 ZNetV2 等项目的演进中看到这种蛛丝马迹。

- 源码规模：约 75,955 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 1,519,100 tokens、输出约 607,640 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥30.08（$4.24）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥64.71（$9.11）
- GPT（GPT-6.2 Sol）：约 ¥64.71（$9.11）

---

## 全部 Demo 界面截图

以下截图来自仓库自带的 4 台 Lazarus 演示工程，已用 MemoryRaster 光栅库转为质量 50 的 JPG，保存在 `demos\screenshots\`。

**_990_FLAC_HelloWorld**：入门自检台，一键完成原生 FLAC 编码/解码往返并显示日志。

![](demos/screenshots/_990_FLAC_HelloWorld.jpg)

**_991_FLAC_Encode**：编码工作台，把 PCM WAV 编码为原生 FLAC，并回读校验生成的码流。

![](demos/screenshots/_991_FLAC_Encode.jpg)

**_992_FLAC_Decode**：解码工作台，检查 FLAC 流并把原生 FLAC 解码回 PCM WAV，校验 CRC 与 MD5。

![](demos/screenshots/_992_FLAC_Decode.jpg)

**_993_FLAC_LevelLab**：压缩等级实验台，对同一多音 WAV 扫描压缩等级 0..8，比较字节数、压缩比与耗时，并逐级回读验证 bit-exact。

![](demos/screenshots/_993_FLAC_LevelLab.jpg)

---

## 授权与法律风险自评清单

> 本清单为工程自评，不构成法律意见，也不构成权利无瑕疵担保；使用或分发前请阅读根 `LICENSE`、`THIRD_PARTY_NOTICES.md` 与 `LICENSES/`。

- **根许可**：MIT（见根目录 `LICENSE`）；第三方组件（如有）保留其原许可。
- **源码再分发**：保留根 `LICENSE`、版权声明、源文件头归属与第三方许可提示；修改第三方文件须保留原声明并注明修改。
- **二进制与模型分发**：随包附带本仓库的许可与第三方声明；若 Release 附件包含第三方库/模型，按上游要求附带其许可全文与归属。
- **商业/闭源分发**：可保留版权与许可声明后使用原创部分；如包含 GPL/LGPL/专有第三方文件，须先逐项核对其义务并替换或取得授权。
- **专利与标准**：如涉及编解码、算法、模型或行业标准，仓库许可不授予专利许可，商业分发前自行做 FTO/专利评估。
- **无担保**：软件按“现状”提供，不附带适销性、特定用途适用性或不侵权担保，使用风险自担。
- **结论**：如不能接受上述任一残余风险，请先替换相关组件、取得授权或停止使用/分发。

## 关于作者

**老张（QQ: 600585）**

习惯把底层能力做成可以直接拿走用的独立组件。Z-FLAC 从 Z 系剥离出来，就是为了让需要 FLAC 编解码的人不必先搬来整套框架。

欢迎提 Issue、PR 或直接拿去集成。**采用前请务必自行编译并验证你的实际场景。**

---

*项目始于 2026 年，持续维护中。*
