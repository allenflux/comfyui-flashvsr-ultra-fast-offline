# FlashVSR Ultra Fast

简体中文 · [English](README.en.md)

## 简介

用 FlashVSR 提升视频帧的分辨率。

**主要功能**

- 可选 `tiny`、`tiny-long` 和 `full` 推理模式
- 分别控制 DiT 与 VAE 的分块处理
- 支持 FlashVSR 和 FlashVSR v1.1 模型

<details>
<summary>常用参数的可选值</summary>

- [FlashVSR Init Pipeline](#node-1) · `attention_mode`  
  `sparse_sage_attention` · `block_sparse_attention`
- [FlashVSR Init Pipeline](#node-1) · `mode`  
  `tiny` · `tiny-long` · `full`
- [FlashVSR Init Pipeline](#node-1) · `precision`  
  `fp16` · `bf16`

</details>

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>提升视频分辨率并检查细节</summary>

相关节点　[FlashVSR Init Pipeline](#node-1) · [FlashVSR Ultra-Fast](#node-2)

![提升视频分辨率并检查细节](docs-cn/art/workflow.svg)

![FlashVSR Init Pipeline 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>对照原始帧与视频超分结果</summary>

![对照原始帧与视频超分结果](img/preview.jpg)

</details>

## ComfyUI 工作流

在画布上添加 [FlashVSR Init Pipeline](#node-1)。

初始化 FlashVSR 推理管线后，先截取包含快速运动的短片段进行超分。检查人物轮廓与纹理在连续帧中的变化，再处理整段视频。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-flashvsr-ultra-fast-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `FlashVSR Ultra-Fast`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>FlashVSR Init Pipeline</summary>

工作流标识 `FlashVSRInitPipe`　·　菜单 `FlashVSR`

![FlashVSR Init Pipeline · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `alt_vae` | `COMBO` | 下拉选项 |
| 必填 | `attention_mode` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 必填 | `force_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `mode` | `COMBO` | `tiny` / `tiny-long` / `full` |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `precision` | `COMBO` | `fp16` / `bf16` |
| 输出 1 | `pipe` | `PIPE` | — |

</details>

<a name="node-2"></a>

<details>
<summary>FlashVSR Ultra-Fast</summary>

工作流标识 `FlashVSRNode`　·　菜单 `FlashVSR`

![FlashVSR Ultra-Fast · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `frames` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | `tiny` / `tiny-long` / `full` |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `scale` | `INT` | 2 ～ 4 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `tiled_dit` | `BOOLEAN` | 布尔值 |
| 必填 | `tiled_vae` | `BOOLEAN` | 布尔值 |
| 必填 | `unload_dit` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

</details>

<a name="node-3"></a>

<details>
<summary>FlashVSR Ultra-Fast (Advanced)</summary>

工作流标识 `FlashVSRNodeAdv`　·　菜单 `FlashVSR`

![FlashVSR Ultra-Fast (Advanced) · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color_fix` | `BOOLEAN` | 布尔值 |
| 必填 | `frames` | `IMAGE` | 图像批次 |
| 必填 | `kv_ratio` | `FLOAT` | 1.0 ～ 3.0 |
| 必填 | `local_range` | `INT` | 9 ～ 11 |
| 必填 | `pipe` | `PIPE` | — |
| 必填 | `scale` | `INT` | 2 ～ 4 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `sparse_ratio` | `FLOAT` | 1.5 ～ 2.0 |
| 必填 | `tile_overlap` | `INT` | 8 ～ 512 |
| 必填 | `tile_size` | `INT` | 32 ～ 1024 |
| 必填 | `tiled_dit` | `BOOLEAN` | 布尔值 |
| 必填 | `tiled_vae` | `BOOLEAN` | 布尔值 |
| 必填 | `unload_dit` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-flashvsr-ultra-fast-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-FlashVSR_Ultra_Fast](https://github.com/lihaoyun6/ComfyUI-FlashVSR_Ultra_Fast.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `3` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `2` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
