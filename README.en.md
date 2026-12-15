# FlashVSR Ultra Fast

[简体中文](README.md) · English

## About

Upscale video frame sequences with FlashVSR using a shared inference pipeline and a choice of basic or advanced controls.

**Features**

- Choose `tiny`, `tiny-long` or `full` inference
- Enable tiling independently for DiT and VAE
- Run FlashVSR or FlashVSR v1.1

<details>
<summary>Supported options for common parameters</summary>

- [FlashVSR Init Pipeline](#node-1) · `attention_mode`  
  `sparse_sage_attention` · `block_sparse_attention`
- [FlashVSR Init Pipeline](#node-1) · `mode`  
  `tiny` · `tiny-long` · `full`
- [FlashVSR Init Pipeline](#node-1) · `precision`  
  `fp16` · `bf16`

</details>

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Upscale video and inspect motion detail</summary>

Nodes · [FlashVSR Init Pipeline](#node-1) · [FlashVSR Ultra-Fast](#node-2)

![Upscale video and inspect motion detail (Chinese diagram)](docs-cn/art/workflow.svg)

![FlashVSR Init Pipeline wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Compare an original video frame with its upscaled version</summary>

![Compare an original video frame with its upscaled version](img/preview.jpg)

</details>

## ComfyUI workflow

Start with [FlashVSR Init Pipeline](#node-1).

1. Initialize the upscaling pipeline.
2. Load a short frame sequence.
3. Run video super-resolution.
4. Inspect detail in moving areas.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-flashvsr-ultra-fast-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `FlashVSR Ultra-Fast`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>FlashVSR Init Pipeline</summary>

Workflow ID `FlashVSRInitPipe` · Menu `FlashVSR`

![FlashVSR Init Pipeline · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `alt_vae` | `COMBO` | Dropdown |
| Required | `attention_mode` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | Dropdown |
| Required | `force_offload` | `BOOLEAN` | Boolean |
| Required | `mode` | `COMBO` | `tiny` / `tiny-long` / `full` |
| Required | `model` | `COMBO` | Dropdown |
| Required | `precision` | `COMBO` | `fp16` / `bf16` |
| Output 1 | `pipe` | `PIPE` | — |

</details>

<a name="node-2"></a>

<details>
<summary>FlashVSR Ultra-Fast</summary>

Workflow ID `FlashVSRNode` · Menu `FlashVSR`

![FlashVSR Ultra-Fast · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `frames` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | `tiny` / `tiny-long` / `full` |
| Required | `model` | `COMBO` | Dropdown |
| Required | `scale` | `INT` | 2 to 4 |
| Required | `seed` | `INT` | Integer |
| Required | `tiled_dit` | `BOOLEAN` | Boolean |
| Required | `tiled_vae` | `BOOLEAN` | Boolean |
| Required | `unload_dit` | `BOOLEAN` | Boolean |
| Output 1 | `image` | `IMAGE` | Image batch |

</details>

<a name="node-3"></a>

<details>
<summary>FlashVSR Ultra-Fast (Advanced)</summary>

Workflow ID `FlashVSRNodeAdv` · Menu `FlashVSR`

![FlashVSR Ultra-Fast (Advanced) · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color_fix` | `BOOLEAN` | Boolean |
| Required | `frames` | `IMAGE` | Image batch |
| Required | `kv_ratio` | `FLOAT` | 1.0 to 3.0 |
| Required | `local_range` | `INT` | 9 to 11 |
| Required | `pipe` | `PIPE` | — |
| Required | `scale` | `INT` | 2 to 4 |
| Required | `seed` | `INT` | Integer |
| Required | `sparse_ratio` | `FLOAT` | 1.5 to 2.0 |
| Required | `tile_overlap` | `INT` | 8 to 512 |
| Required | `tile_size` | `INT` | 32 to 1024 |
| Required | `tiled_dit` | `BOOLEAN` | Boolean |
| Required | `tiled_vae` | `BOOLEAN` | Boolean |
| Required | `unload_dit` | `BOOLEAN` | Boolean |
| Output 1 | `image` | `IMAGE` | Image batch |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
