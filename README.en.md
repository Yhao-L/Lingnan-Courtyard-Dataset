# Lingnan Courtyard Dataset and ComfyUI Workflow

[简体中文](README.md) · **English**

[Dataset](dataset/) · [Sample catalog](sample_list.xlsx) · [Workflow JSON](workflow/Lingnan_Courtyard.json) · [Example inputs](workflow/input/) · [Model weights](#weights) · [Paper](https://doi.org/10.3390/buildings16173549)

This project pairs 63 color-coded plans of Lingnan courtyard gardens with structured English prompts. The editable ComfyUI workflow lets you explore layouts within a site boundary. Start with a prompt describing the number, arrangement, and landscape types of the courtyards. Add a courtyard map to guide their placement and size.

> **Download the trained weights separately.** Both [LoRA (31.6 MiB)](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/lingnan_v0.1_10080.safetensors) and [ControlNet (1.35 GiB)](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/diffusion_pytorch_model.safetensors) are available under **Assets** on the [v1.0.0 release page](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/tag/v1.0.0). The repository ZIP includes the dataset, workflow, and example images. It excludes model weights.

## Example · Northern section of Guangfu Garden

The northern section of Guangfu Garden at the Guangzhou Cultural Center has two courtyards side by side. To see how the courtyard map affects their placement and shape, switch between the two modes while keeping the site, prompt, and seed fixed.

| Site image | Courtyard map | Reference plan |
|:---:|:---:|:---:|
| [<img src="workflow/input/G037_base.png" width="225" alt="Black marks the site boundary and interior">](workflow/input/G037_base.png) | [<img src="workflow/input/G037_control.png" width="225" alt="Two white regions mark the side-by-side courtyards">](workflow/input/G037_control.png) | [<img src="dataset/37.png" width="225" alt="Color-coded plan of the northern section of Guangfu Garden">](dataset/37.png) |
| Both modes | Mode B only | For comparison only, never used as input |

- **A · Semantic control** uses the prompt to generate a layout within the site boundary.
- **B · Joint control (default)** adds the courtyard map to guide the location and size of each courtyard.

<a id="weights"></a>

## Download and install the models

Both modes require a Stable Diffusion 1.5 checkpoint and the Lingnan LoRA. Mode B also requires the courtyard ControlNet. Keep the filenames below, refresh the model list in ComfyUI, and check the model selected at each node.

| Model and node | Download | Path relative to the ComfyUI directory |
|---|---|---|
| Stable Diffusion 1.5 · `#4` | Supply separately | `models/checkpoints/v1-5-pruned-emaonly.safetensors` |
| Lingnan LoRA · `#11` | [10,080 steps](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/lingnan_v0.1_10080.safetensors) | `models/loras/lingnan_v0.1_10080.safetensors` |
| Courtyard ControlNet · `#51` | [E07, 6,000 steps](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/diffusion_pytorch_model.safetensors) | `models/controlnet/diffusion_pytorch_model.safetensors` |

<details>
<summary>Verify the SHA-256 checksums of the trained weights</summary>

ControlNet checkpoints from different training steps can share a filename. If a file with the same name already exists, save the new download in a subfolder of the corresponding model directory and select it in the loader.

```text
3495479016b13b11fcd0ab4971ba2893d903a506169bc8fb83aa8f6de0f4902e  lingnan_v0.1_10080.safetensors
b86399b7809c35d80dd3c83872858403a5612e2e1685d86769b19b79bab7e620  diffusion_pytorch_model.safetensors
```

</details>

## Run the workflow in ComfyUI

1. Download the [workflow JSON](workflow/Lingnan_Courtyard.json), [site image](workflow/input/G037_base.png), and [courtyard map](workflow/input/G037_control.png). Select **Download raw file** on each GitHub file page. Copy both PNGs to `ComfyUI/input/` or upload them through the image nodes.
2. Drag the JSON file onto the ComfyUI canvas. Check the model filenames and both image previews. The workflow uses only built-in nodes.
3. Review or edit the English prompt in the green **Prompt** node `#6`. The design brief on the left is a note for the designer and has no effect on generation.
4. Start with **B · Joint control**. To switch to **A · Semantic control**, right-click the purple `ControlNetApplyAdvanced` node `#52` and choose **Bypass**, or select it and press `Ctrl+B` (`⌘B` on macOS). Toggle it again to restore B. The site mask stays active in both modes.
5. Select **Run**. ComfyUI saves the decoded plan as a PNG in `ComfyUI/output/Lingnan/`.

### Explore design alternatives

| Design task | What to change |
|---|---|
| Compare variations on one idea | Keep all inputs fixed and change only the seed at `#3`. |
| Move or resize a courtyard | In mode B, replace the map at `#50`. Keep the site, prompt, and seed fixed. |
| Change the arrangement | Edit the prompt at `#6`. In mode B, update the map to match. |
| Try a different site | Replace the site image at `#14`. In mode B, align the courtyard map with the new site. |

For your own site and courtyard images, use **512 × 512 RGB PNGs with no alpha channel**. Match their orientation, scale, and position. Use the same value for all three RGB channels.

| Input | Black (0) | Dark gray (64) | White (255) |
|---|---|---|---|
| Site image `#14` | Inside the site | — | Outside the site |
| Courtyard map `#50` | Outside the site and any lines separating courtyards | Rest of the site | Courtyards |

For evaluation on a white background, save a copy of the output and use the site image to set exterior pixels to white.

<details>
<summary>Example settings and validation</summary>

- ComfyUI 0.5.1, frontend 1.34.9, workflow JSON 0.4. The graph contains 15 built-in processing nodes and one note.
- SD 1.5 with LoRA model and CLIP strengths of 0.50 each. ControlNet strength is 1.0, with a start fraction of 0 and an end fraction of 1.
- Euler sampler, `normal` scheduler, 32 steps, CFG 7, denoise 0.95. The default fixed seed is `20261023`. The second test seed is `20261022`.
- The example uses the paired experiment prompt, which adds `2 distinct courtyards` after `double-courtyard layout` in [37.txt](dataset/37.txt). The dataset file is unchanged. Use the same prompt in both modes for comparison.
- Both modes were tested on macOS (MPS) with the two trained weights and both seeds for G037. All four runs produced 512 × 512 PNGs. The settings matched the archived experiments. The outputs differed at pixel level from the original CUDA runs.

</details>

[Official ComfyUI workflow guide](https://docs.comfy.org/basic-concepts/workflow)

## Dataset

The [dataset directory](dataset/) pairs `01.png` through `63.png` with matching `.txt` files. Each pair contains a color-coded plan redrawn by the authors and a structured English prompt. All plans use a 512 × 512 canvas. Physical scale varies by site. The public files exclude scans of the original plans. The [sample catalog](sample_list.xlsx) lists each garden's name, type, site area, construction date, and era.

| Field | Number of gardens |
|---|---|
| Era | Traditional 25 · Modern 38 |
| Layout | Single 17 · Double 23 · Multi 23 |
| Arrangement | Parallel 9 · Serial 2 · Staggered 12 · Composite 23 |
| Courtyard type | Flat 41 · Water 33 · Water-rock 24 · Rock 3 |

Only the 46 gardens with two or more courtyards have an arrangement label. Each garden can have multiple courtyard types and elements. Account for the small numbers of serial layouts and rock courtyards when comparing categories.

### Prompt template

```text
Lingnan courtyard garden, architectural plan, <era>, <layout>, <arrangement if applicable>, <courtyard types>, <elements>
```

- Era · `traditional`, `modern`
- Layout · `single-courtyard layout`, `double-courtyard layout`, `multi-courtyard layout`
- Arrangement · `parallel arrangement`, `serial arrangement`, `staggered arrangement`, `composite arrangement`
- Courtyard type · `flat courtyard`, `water courtyard`, `water-rock courtyard`, `rock courtyard`

### Elements and reference colors

| Group | Prompt label | RGB |
|---|---|---|
| Architecture | `hall` | 100,100,100 / 55,55,55 / 255,100,100 |
| Architecture | `residential room` | 120,120,120 / 55,55,55 |
| Architecture | `tower` | 55,55,55 / 255,55,0 |
| Architecture | `garden pavilion` | 255,255,0 |
| Architecture | `covered corridor` | 160,0,0 |
| Architecture | `partition wall` | 0,0,0 |
| Landscape | `water feature` | 0,127,255 |
| Landscape | `rockery` | 255,10,10 |
| Landscape | `lawn` | 0,220,0 |
| Landscape | `vegetation` | 0,127,0 |
| Landscape | `stone paving` | 210,210,210 |

For halls and residential rooms, the first two colors represent sunlit and shaded faces, respectively. The third hall color marks gables. Tower colors mark the interior and edge. Several building types share dark gray, and edge pixels can differ from the reference colors. Use adjacent colors and outlines to distinguish building types.

## Citation and license

The dataset is licensed under [CC BY-NC 4.0](LICENSE) for noncommercial use with attribution. When citing the workflow, include the [repository URL](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset) and the commit ID you used.

**Dataset paper**

Luo, Y., Zhang, Z., & Huang, Y. (2026). [Structured Semantic Translation and Diffusion-Based Generation of Lingnan Courtyard Garden Spatial Layouts: A Multi-Level Evaluation Framework](https://doi.org/10.3390/buildings16173549). *Buildings*, 16(17), 3549.
