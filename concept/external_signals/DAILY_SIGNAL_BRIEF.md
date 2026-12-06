# External Signal Radar

Generated: 2026-12-06T20:39:43+00:00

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
- **[Panniantong/Agent-Reach: v1.4.0 — 上游大迁移：更稳定、更简单、更可靠](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.4.0)** — github_release (score 0). ## 核心变更：6 大上游迁移 本版本对多个渠道的上游工具进行了大规模迁移，解决了已弃用工具、不稳定方案和部署门槛高的问题。 ### 上游迁移 | 渠道 | 旧方案 | 新方案 | 效果 | |------|--------|--------|------| | **Twitter/X** | bird CLI（repo 已 404） | twitter-cli (2,137 ⭐) | 修复完全不可用的渠道 | | **Reddit** | Exa crawling（经常超时） | rdt-cli (304 ⭐) | 搜索+全文+评论全通，无需登录 | 
- **[Panniantong/Agent-Reach: v1.4.1 — 修复源码安装失败(wheel 重复打包)](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.4.1)** — github_release (score 0). ## 修复 **修复了源码安装失败的问题。** 近期从 GitHub 安装(`pip install .../archive/main.zip`、`pipx`、`uvx`)会因 wheel 重复打包直接构建失败: ``` ValueError: A second file is being added to the wheel archive at the same path: `agent_reach/guides/setup-exa.md` ``` 原因是 `pyproject.toml` 中 `packages = ["agent_reach"]`

## Render Intelligence

- **[Comfy-Org/ComfyUI: v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)** — github_release (score 5). ## What's Changed * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918 * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173 * [Partner Nodes] feat(Tri
- **[Comfy-Org/ComfyUI: v0.43.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.43.0)** — github_release (score 4). ## What's Changed * model_prefetch: syncrhonize all graph cleanups by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/17178 * Add rope scaling support to MOSS-image by @kijai in https://github.com/Comfy-Org/ComfyUI/pull/17172 * [Partner Nodes] Renew partner-node sign-in t
- **[Comfy-Org/ComfyUI: v0.44.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.44.0)** — github_release (score 4). ## What's Changed * [Partner Nodes] feat(Patina): add Patina texture nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17384 * [Partner Nodes] feat(VEED): add VEED Dubbing node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17388 * Update workflow templat
- **[Comfy-Org/ComfyUI: v0.45.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.45.0)** — github_release (score 4). ## What's Changed * Bump comfyui-frontend-package to 1.58.5 by @comfy-pr-bot in https://github.com/Comfy-Org/ComfyUI/pull/17442 * Add better error for when pixel_space VAE wrongly selected. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17518 * Make SeedVR2 VAE s
- **[Comfy-Org/ComfyUI: v0.46.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.46.0)** — github_release (score 4). ## What's Changed * [Partner Nodes] feat(LTX): add AlphaGen, SDR to HDR, Reframe and Upscale nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17664 * [Partner Nodes] feat(MiniMax): add MiniMax H3 Image node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/
- **[Comfy-Org/ComfyUI: v0.42.1](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.42.1)** — github_release (score 2). Fix some crashing issues a few users experienced when running the MOSS image template workflow.

## Belief Analysis

- **[Comfy-Org/ComfyUI: v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)** — github_release (score 5). ## What's Changed * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918 * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173 * [Partner Nodes] feat(Tri

## Editorial handoff

Before any item becomes a concept: identify the human question, verify the
claim with primary sources, state the strongest alternative, define the safe
landing, and hand James the choice.
