# FlashVSR Ultra Fast

用 FlashVSR 提升视频帧的分辨率。先初始化推理管线，再把帧序列送入基础或高级处理节点，适合先截取短片段检查运动区域的细节。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["初始化超分管线"] --> B["送入短片帧序列"] --> C["执行视频超分"] --> D["检查运动区域细节"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-flashvsr-ultra-fast-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **FlashVSR Init Pipeline**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [FlashVSR Init Pipeline](#node-1) | `FlashVSRInitPipe` | 7 / 0 | `PIPE` |
| [FlashVSR Ultra-Fast](#node-2) | `FlashVSRNode` | 8 / 0 | `IMAGE` |
| [FlashVSR Ultra-Fast (Advanced)](#node-3) | `FlashVSRNodeAdv` | 13 / 0 | `IMAGE` |

<a name="node-1"></a>

### FlashVSR Init Pipeline

工作流标识 `FlashVSRInitPipe`　·　菜单 `FlashVSR`

```mermaid
flowchart LR
    N["FlashVSR Init Pipeline"]
    A["alt_vae · COMBO<br/>attention_mode · COMBO<br/>device · COMBO<br/>force_offload · BOOLEAN<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["pipe · PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### FlashVSR Ultra-Fast

工作流标识 `FlashVSRNode`　·　菜单 `FlashVSR`

```mermaid
flowchart LR
    N["FlashVSR Ultra-Fast"]
    A["frames · IMAGE<br/>mode · COMBO<br/>model · COMBO<br/>scale · INT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-3"></a>

### FlashVSR Ultra-Fast (Advanced)

工作流标识 `FlashVSRNodeAdv`　·　菜单 `FlashVSR`

```mermaid
flowchart LR
    N["FlashVSR Ultra-Fast (Advanced)"]
    A["color_fix · BOOLEAN<br/>frames · IMAGE<br/>kv_ratio · FLOAT<br/>local_range · INT<br/>另有 9 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="original"></a>

## 原版说明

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
