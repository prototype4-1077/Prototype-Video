# External Signal Radar

Generated: 2026-12-14T03:49:31+00:00

> External attention is a signal, never authority. Every item is unverified
> until reviewed for evidence, autonomy, sequence, and channel fit.

Agent Reach health: **not_installed**

## Unclustered

- **[Breakthrough/PySceneDetect: PySceneDetect v0.6.7](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.6.7-release)** — github_release (score 0). ### Release Notes Fixes issues with importing EDL files into DaVinci Resolve and other editors, update ffmpeg. ### Changelog - [bugfix] Fix `save-edl` end timestamp being too short by 1 frame [#516](https://github.com/Breakthrough/PySceneDetect/issues/516) - [general] Updates to 
- **[Breakthrough/PySceneDetect: PySceneDetect v0.7](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.7-release)** — github_release (score 0). ## Release Notes PySceneDetect 0.7 is a **major breaking release** which overhauls how timestamps are handled. This allows PySceneDetect to properly process variable framerate (VFR) videos. A significant amount of technical debt has been addressed, including removal of deprecated
- **[Breakthrough/PySceneDetect: PySceneDetect v0.7.1](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.7.1)** — github_release (score 0). ## Release Notes PySceneDetect 0.7.1 adds support for concatenating multiple videos, along with several stability and robustness fixes for the PyAV and OpenCV backends. ## CLI Changes - [feature] `split-video` has a new `--expand` flag: when scenes are detected within a time wind
- **[Breakthrough/PySceneDetect: PySceneDetect v0.7.2](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.7.2)** — github_release (score 0). ## Release Notes PySceneDetect 0.7.2 ships improved defaults for the histogram and perceptual hash detectors, adds PyAV 19 support, and fixes several timing and output bugs. **Default output of `detect-hist` and `detect-hash` will change in this release due to improved default va
- **[Breakthrough/PySceneDetect: PySceneDetect v0.7.3](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.7.3)** — github_release (score 0). PySceneDetect 0.7.3 adds scene-length based image export to `save-images`, a `close()` method and context manager support for `VideoStream`, and fixes several timing bugs: PyAV frame timing for videos without presentation timestamps, `save-edl` timecode drift at NTSC frame rates,
- **[Breakthrough/PySceneDetect: PySceneDetect v0.7.4](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.7.4)** — github_release (score 0). PySceneDetect 0.7.4 adds chapter export via `save-chapters`, piped video input via `--stdin`, `StatsManager.to_dict()`, and PEP 561 `py.typed` typing support. It also fixes CLI validation and exit codes, config file encoding, the `detect-threshold` fade bias, extra spaces in `spl
- **[Panniantong/Agent-Reach: v1.4.1 — 修复源码安装失败(wheel 重复打包)](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.4.1)** — github_release (score 0). ## 修复 **修复了源码安装失败的问题。** 近期从 GitHub 安装(`pip install .../archive/main.zip`、`pipx`、`uvx`)会因 wheel 重复打包直接构建失败: ``` ValueError: A second file is being added to the wheel archive at the same path: `agent_reach/guides/setup-exa.md` ``` 原因是 `pyproject.toml` 中 `packages = ["agent_reach"]`
- **[Panniantong/Agent-Reach: v1.4.2 — 诚实瘦身：移除失修渠道，新增转写与 doctor --json](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.4.2)** — github_release (score 0). ## 渠道调整 **移除抖音、微博、微信公众号三个渠道。** 原因很直接——它们已经名不副实： - **抖音**：上游 douyin-mcp-server 已停止维护（archived），且需要手动起本地服务的 4 步配置，几乎没人能配通 - **微博**：依赖一个久未维护的个人 fork，实际已不可用 - **微信公众号**：全文阅读被反爬拦截越来越严重（#339），却还在宣传"零配置可用" 与其展示坏掉的承诺，不如诚实下架。等有可靠的上游方案时它们会回来（v1.4.0 移除 Discord/头条是同样的逻辑）。现在的口径：**13 个平台，6 个真零

## Render Intelligence

- **[Comfy-Org/ComfyUI: v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)** — github_release (score 5). ## What's Changed * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918 * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173 * [Partner Nodes] feat(Tri
- **[Comfy-Org/ComfyUI: v0.43.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.43.0)** — github_release (score 4). ## What's Changed * model_prefetch: syncrhonize all graph cleanups by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/17178 * Add rope scaling support to MOSS-image by @kijai in https://github.com/Comfy-Org/ComfyUI/pull/17172 * [Partner Nodes] Renew partner-node sign-in t
- **[Comfy-Org/ComfyUI: v0.44.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.44.0)** — github_release (score 4). ## What's Changed * [Partner Nodes] feat(Patina): add Patina texture nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17384 * [Partner Nodes] feat(VEED): add VEED Dubbing node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17388 * Update workflow templat
- **[Comfy-Org/ComfyUI: v0.45.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.45.0)** — github_release (score 4). ## What's Changed * Bump comfyui-frontend-package to 1.58.5 by @comfy-pr-bot in https://github.com/Comfy-Org/ComfyUI/pull/17442 * Add better error for when pixel_space VAE wrongly selected. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17518 * Make SeedVR2 VAE s
- **[Comfy-Org/ComfyUI: v0.46.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.46.0)** — github_release (score 4). ## What's Changed * [Partner Nodes] feat(LTX): add AlphaGen, SDR to HDR, Reframe and Upscale nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17664 * [Partner Nodes] feat(MiniMax): add MiniMax H3 Image node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/
- **[Comfy-Org/ComfyUI: v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)** — github_release (score 4). ## Highlights * Ideogram 4.6 * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node. * Fast PAN2 * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B) * Direct3D-V3 * Many frontend node graph UX improvements. ## What's Changed * ba

## Belief Analysis

- **[Comfy-Org/ComfyUI: v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)** — github_release (score 5). ## What's Changed * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918 * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173 * [Partner Nodes] feat(Tri

## Memory Time

- **[Comfy-Org/ComfyUI: v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)** — github_release (score 4). ## Highlights * Ideogram 4.6 * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node. * Fast PAN2 * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B) * Direct3D-V3 * Many frontend node graph UX improvements. ## What's Changed * ba

## Editorial handoff

Before any item becomes a concept: identify the human question, verify the
claim with primary sources, state the strongest alternative, define the safe
landing, and hand James the choice.
