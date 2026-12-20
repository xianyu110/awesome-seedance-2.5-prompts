# Awesome Seedance 2.5 Prompts

> 非官方精选合集：收录字节跳动 **Seedance 2.5 / 2.5 Baseline** 的提示词、可复现案例与开源索引，并收纳不带版本号的通用 Seedance 提示词。
> 提示词与示例图均整理自公开上游仓库，版权归原作者 / 相应仓库所有，仅作学习索引。

<!-- NAV:VERSIONS:START -->
> 📚 **Seedance 提示词系列**：[2.6](https://github.com/xianyu110/awesome-seedance-2.6-prompts) · [2.5（本仓库）](https://github.com/xianyu110/awesome-seedance-2.5-prompts) · [2.0](https://github.com/xianyu110/awesome-seedance-2.0-prompts)
<!-- NAV:VERSIONS:END -->

<!-- SEO:NORCANVAS:START -->
> 🎬 **在线试用**：本仓库的 Seedance 2.5 提示词可在 [Nor Canvas 提示词库](https://norcanvas.com/prompts) 按模型浏览，或[直接打开视频工作台](https://norcanvas.com/video?utm_source=github&utm_medium=awesome-seedance-2-5-prompts)。
<!-- SEO:NORCANVAS:END -->

<!-- SYNC:START -->
## 自动同步案例库（Seedance 2.5 / 2.5 Baseline）

> 由 GitHub Actions 每日从多个公开仓库合并、去重、署名后自动生成。完整索引见 [SYNCED_CASES.md](SYNCED_CASES.md)，结构化数据见 `data/cases.json`。

**当前合计 2019 条案例**（2026-12-20 更新）

同步逻辑见 `scripts/sync.py`，上游清单见 `sources.yml`，可在 Actions 页面手动触发。
<!-- SYNC:END -->

## 简介

Seedance 2.5 是字节跳动即梦 / 火山方舟的视频生成模型，支持文生视频、图生视频、首尾帧与多参考素材。本仓库聚焦 2.5 系列（含 2.5 Baseline）的可复现提示词与案例，兼容 2.5 时代的最佳实践。

> 版本说明：本仓库只保留 2.5 与未标注版本号的通用 Seedance 提示词；2.6 案例见 [awesome-seedance-2.6-prompts](https://github.com/xianyu110/awesome-seedance-2.6-prompts)，2.0 案例见 [awesome-seedance-2.0-prompts](https://github.com/xianyu110/awesome-seedance-2.0-prompts)。

## 提示词写法要点

1. **动作按发生顺序写**：每一步独立成句，模型会逐条执行。
2. **时间码分段**：多镜头用 `0–5s / 5–10s / 10–15s`，每段一个镜头 + 一个主动作 + 一行声音。
3. **单一主要运镜**：写清机位与移动方式；设定非常规机位时，补一句「主体全程保持在画面内」。
4. **参考素材一号一职**：`@Image1` / `@Video1` / `@Audio1`，一个素材只负责身份 / 环境 / 运镜 / 声音中的一件事。
5. **对白加引号并标说话人**：给人物写动机而非细到每秒的表情。
6. **写限制词**：`No subtitles.` / `No music.` / 不要旁白画外音。

更多案例见 [SYNCED_CASES.md](SYNCED_CASES.md) 与 `data/cases.json`。

## 数据来源

本仓库通过 [sources.yml](sources.yml) 配置上游，由 [sync.py](scripts/sync.py) 自动合并去重，只保留 2.5 / 通用版本。上游包括 BeatAPI、Hugging Face、Evolink、LearnPrompt、ZeroLu、YouMind 以及 [@xianyu110/awesome-seedance-2.5](https://github.com/xianyu110/awesome-seedance-2.5) 等公开仓库。各条案例保留作者、原帖链接与来源署名。

## 友链

- [LINUX DO](https://linux.do/) —— 感谢社区佬友对开源分享的支持与讨论氛围。
- [awesome-seedance-2.6-prompts](https://github.com/xianyu110/awesome-seedance-2.6-prompts) —— 2.6 案例库。
- [awesome-seedance-2.0-prompts](https://github.com/xianyu110/awesome-seedance-2.0-prompts) —— 2.0 案例库。

## 免责声明

- 本仓库为**非官方**学习索引，与字节跳动 / 火山引擎无隶属关系。
- 提示词、示例图与视频版权归原作者 / 上游仓库；镜像仅供教育索引，请勿商用盗用。
- 模型能力、价格、限额以官方最新文档为准，本 README 可能滞后。
- 生成内容须遵守当地法律与平台使用政策。

## License

教程与仓库编排代码采用 [MIT](LICENSE)。第三方提示词与素材保留原权利。

---
