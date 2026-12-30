# Lingnan Courtyard Dataset & ComfyUI Workflow

**岭南庭园数据集与布局生成工作流**

[Dataset · 63 组图文](dataset/) · [Catalogue · 样本清单](sample_list.xlsx) · [ComfyUI JSON · 工作流](workflow/Lingnan_Courtyard.json) · [Inputs · 示例输入](workflow/input/) · [Weights · 微调权重](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/tag/v1.0.0) · [Paper · 数据集论文](https://doi.org/10.3390/buildings16173549)

本项目收录 63 例岭南庭园的标准化色块平面与结构化英文描述，并提供一个可在 ComfyUI 中编辑的布局生成工作流。设计者可以先用文字和用地底图探索布局，再加入庭院范围图，推敲各庭院的位置与尺度。

This repository pairs 63 color-coded plans of Lingnan courtyard gardens with structured English prompts. A single editable ComfyUI graph supports two ways to explore a layout on the same site. Start with a text description and site boundary, or add a map of the intended courtyard locations and sizes.

> **运行条件 · Model access**
>
> JSON 可直接导入 ComfyUI。请自行准备 Stable Diffusion 1.5 基础模型。两种模式均需岭南庭园 LoRA，联合控制还需 E07 ControlNet。可在[模型下载表](#weights)分别下载，也可前往 [GitHub Releases · v1.0.0](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/tag/v1.0.0)。
>
> The graph imports directly into ComfyUI. Supply your own Stable Diffusion 1.5 base checkpoint. Both modes require the Lingnan LoRA. Joint control also requires the E07 ControlNet. Download each file from the [model table](#weights) or [GitHub Releases · v1.0.0](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/tag/v1.0.0).

## 01　广府园北部庭园 · Example 37

| 用地底图 · Site | 庭院范围 · Courtyard map | 原园平面 · Dataset reference |
|:---:|:---:|:---:|
| [<img src="workflow/input/G037_base.png" width="225" alt="用地底图，黑色为可生成范围">](workflow/input/G037_base.png) | [<img src="workflow/input/G037_control.png" width="225" alt="两个白色区域标示并排双庭">](workflow/input/G037_control.png) | [<img src="dataset/37.png" width="225" alt="广州市文化馆广府园北部庭园原园色块平面">](dataset/37.png) |
| A 和 B 共用 · Both modes | 仅 B 使用 · B only | 只供比较 · Reference only |

广州市文化馆广府园北部庭园为双庭并排布局。保持用地、文字和随机种子不变，分别启用和旁路庭院范围控制，即可比较两种方案中庭院的位置与形态。右侧为数据集原园色块图，生成时不输入模型。

The example uses two side-by-side courtyards in the northern garden of Guangfu Garden, Guangzhou Cultural Center. Switch the courtyard map on and off with the same site, text and seed to compare how the two courtyards are placed. The right-hand plan is a reference from the dataset. It is never used as a generation input.

## 02　工作流 · ComfyUI workflow

### 导入与运行 · Quick start

**中文**

1. 下载 [Lingnan_Courtyard.json](workflow/Lingnan_Courtyard.json) 和 [用地底图](workflow/input/G037_base.png)、[庭院范围图](workflow/input/G037_control.png)。在 GitHub 文件页选择 **Download raw file**。将两幅 PNG 放入 `ComfyUI/input/`，或在对应节点上传。
2. 按下表放置权重并刷新模型列表。将 JSON 拖入 ComfyUI 画布，核对两个图像预览和三个模型文件名。所有计算节点均为 ComfyUI 内置节点。
3. 默认使用 **B 联合控制**。如只需 **A 语义控制**，选中紫色的“范围控制”节点（#52），右键选择 **Bypass / 旁路**，或按 `Ctrl+B`（macOS 用 `⌘B`）。再次切换即可恢复 B。两种模式都保留用地掩膜。
4. 点击 **运行 / Run**。原始解码平面保存至 `ComfyUI/output/Lingnan/`。左侧设计任务单供记录构思。实际参与生成的英文描述填在绿色的“语义条件”节点（#6）。

**English**

1. Download the [workflow JSON](workflow/Lingnan_Courtyard.json), [site PNG](workflow/input/G037_base.png) and [courtyard PNG](workflow/input/G037_control.png) using **Download raw file**. Copy the PNGs to `ComfyUI/input/` or upload them in the image nodes.
2. Install the weights listed below and refresh the model list. Drop the JSON onto the canvas. Check the two image previews and model selectors. No custom nodes or separate app are required.
3. **B · Joint control** is on by default. For **A · Semantic control**, select the purple node (#52, `ControlNetApplyAdvanced`) and choose **Bypass** or press `Ctrl+B` (`⌘B` on macOS). Toggle it again to restore B. Both modes keep the site mask.
4. Select **Run**. The decoded PNG goes to `ComfyUI/output/Lingnan/`. Edit the English prompt at #6. The design brief on the left is a note for the designer and has no effect on generation.

<a id="weights"></a>

### 权重下载与放置位置 · Weights and installation

| 模型 · Model | 下载 · Download | 相对于 ComfyUI 根目录 · Relative path | 模式 · Mode |
|---|---|---|---|
| Stable Diffusion 1.5 | 自行准备 · Supply separately | `models/checkpoints/v1-5-pruned-emaonly.safetensors` | A + B |
| Lingnan LoRA · 10,080 steps | [LoRA · 31.6 MiB](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/lingnan_v0.1_10080.safetensors) | `models/loras/lingnan_v0.1_10080.safetensors` | A + B |
| Courtyard ControlNet · E07, 6,000 steps | [ControlNet · 1.35 GiB](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/diffusion_pytorch_model.safetensors) | `models/controlnet/diffusion_pytorch_model.safetensors` | B |

仓库的 ZIP 压缩包包含工作流与示例图。微调权重需单独下载，保留上表中的文件名。放置后，在 #4、#11 和 #51 分别核对基础模型、LoRA 和 ControlNet。

The repository ZIP includes the workflow and example images. Download the trained weights separately and keep the filenames above. Check the base checkpoint at #4, LoRA at #11 and ControlNet at #51.

<details>
<summary>核对两份微调权重 · Verify the two trained weights (SHA-256)</summary>

不同训练步数的 ControlNet 文件可能同名。请核对下列校验值。若已有同名文件，另存到对应模型文件夹的子目录，然后在节点中重新选择。

Different checkpoints can share the same filename. Check the hashes below. If a name is already in use, save the model in a subfolder and select it in the loader.

```text
3495479016b13b11fcd0ab4971ba2893d903a506169bc8fb83aa8f6de0f4902e  lingnan_v0.1_10080.safetensors
b86399b7809c35d80dd3c83872858403a5612e2e1685d86769b19b79bab7e620  diffusion_pytorch_model.safetensors
```

</details>

### 修改方案 · Explore alternatives

| 设计意图 · Design question | 调整方式 · Change |
|---|---|
| 同一构思下比较多个方案 · Compare variants | 保留输入，修改 #3 的种子 · Keep inputs fixed and change the seed at #3. |
| 比较庭院位置或尺度 · Move or resize a courtyard | 用 B，保持用地、文字和种子不变，替换 #50 的范围图 · In B, replace the map at #50 and keep the site, prompt and seed fixed. |
| 改变庭院组合 · Change the arrangement | 调整 #6 的描述，使用 B 时同步修改范围图 · Edit #6 and update the map if B is enabled. |
| 更换地块 · Try another site | 替换 #14 的底图，B 另需与新地块对齐的范围图 · Replace #14 and align the B map with the new site. |

输入图采用 **512 × 512 像素、无透明通道的 RGB PNG**。两图保持相同的方向、缩放和位置。底图中黑色为界内，白色为界外。范围图中白色为庭院，深灰（64）为其余界内区域，黑色为界外和必要的庭间分隔。各灰度值在三个 RGB 通道中相同。若需将输出的界外区域置白，请另存副本并以用地底图为准。

Use aligned, opaque **512 × 512 RGB PNGs**. In the site image, black marks the site and white marks the exterior. In the courtyard map, white marks courtyards, gray (64) marks the rest of the site, and black marks the exterior and any separating lines. Use equal R, G and B values. To create a white-background evaluation copy, use the site image to identify exterior pixels.

<details>
<summary>实验设置与核验范围 · Experiment settings and validation</summary>

- ComfyUI 0.5.1 · frontend 1.34.9 · workflow JSON 0.4 · 15 native processing nodes + 1 note.
- SD 1.5 · LoRA model / CLIP strengths 0.50 / 0.50 · ControlNet strength 1.0, start 0, end 1.
- Euler · normal · 32 steps · CFG 7 · denoise 0.95 · fixed seed `20261023` · alternate seed `20261022`.
- 示例沿用联合控制对照实验的文本，在 [37.txt](dataset/37.txt) 的双庭标签后加入 `2 distinct courtyards`。数据集原文保持不变。对比两种控制方式时保持同一文本。
- The paired experiment adds `2 distinct courtyards` after the double-courtyard tag in [37.txt](dataset/37.txt). The dataset prompt is unchanged.
- 已在 macOS（MPS）上用上述两份微调权重复测 G037。两种模式分别使用两枚种子，四次运行均生成了 512 × 512 像素的 PNG。各次执行参数与对应实验存档一致，生成图与原 CUDA 环境的输出存在像素差异。
- Tested both modes on macOS (MPS) with the verified weights and both G037 seeds. All four runs produced 512 × 512 PNGs. The execution settings matched the archived experiments. The outputs differed at pixel level from the original CUDA runs.

</details>

[ComfyUI 工作流使用说明 · Official workflow guide](https://docs.comfy.org/basic-concepts/workflow)

## 03　数据集 · Dataset

数据集以庭院为基本空间单元。每个样本包含一幅作者重绘的色块平面和一份同编号的英文描述。图像统一为 512 × 512 像素，实际比例因场地而异。公开文件不含原始平面扫描件。

Each sample pairs an author-redrawn color-coded plan with an English text file of the same ID. All plans use a 512 × 512 canvas. Physical scale varies by site. The dataset excludes scans of the original plans.

| 文件 · Files | 内容 · Contents |
|---|---|
| [dataset/](dataset/) | `01.png` – `63.png` 与同名 `.txt` · 63 image–text pairs |
| [sample_list.xlsx](sample_list.xlsx) | 案例名称、类型、占地面积、建造年代与时代 · Name, type, site area, construction date and era |

| 维度 · Field | 样本数量 · Number of gardens |
|---|---|
| 时代风格 · Era | 传统 Traditional 25 · 现代 Modern 38 |
| 数量结构 · Layout | 单庭 Single 17 · 双庭 Double 23 · 多庭 Multi 23 |
| 组织方式 · Arrangement | 并排 Parallel 9 · 串列 Serial 2 · 错列 Staggered 12 · 综合 Composite 23 |
| 庭院景观类型 · Courtyard type | 平庭 Flat 41 · 水庭 Water 33 · 水石庭 Water-rock 24 · 石庭 Rock 3 |

单庭不标注组织方式。景观类型与构成要素均可多选。串列组织和石庭样本较少，使用时应考虑样本分布对比较结果的影响。

The 46 gardens with two or more courtyards have an arrangement label. Courtyard types and elements can have multiple labels. Serial layouts and rock courtyards have few examples.

### 文本模板 · Prompt template

```text
Lingnan courtyard garden, architectural plan, <era>, <layout>, <arrangement if applicable>, <courtyard types>, <elements>
```

- 时代 · Era — `traditional`, `modern`
- 数量 · Layout — `single-courtyard layout`, `double-courtyard layout`, `multi-courtyard layout`
- 组织 · Arrangement — `parallel arrangement`, `serial arrangement`, `staggered arrangement`, `composite arrangement`
- 庭院 · Courtyard — `flat courtyard`, `water courtyard`, `water-rock courtyard`, `rock courtyard`

### 要素与标准色值 · Elements and reference RGB values

| 类别 · Group | 要素 · Element | 英文标签 · Label | RGB |
|---|---|---|---|
| 建筑 · Architecture | 厅堂 | `hall` | 100,100,100 / 55,55,55 / 255,100,100 |
| 建筑 · Architecture | 居室 | `residential room` | 120,120,120 / 55,55,55 |
| 建筑 · Architecture | 楼阁 | `tower` | 55,55,55 / 255,55,0 |
| 建筑 · Architecture | 亭榭 | `garden pavilion` | 255,255,0 |
| 建筑 · Architecture | 连廊 | `covered corridor` | 160,0,0 |
| 建筑 · Architecture | 隔墙 | `partition wall` | 0,0,0 |
| 景观 · Landscape | 水体 | `water feature` | 0,127,255 |
| 景观 · Landscape | 假山 | `rockery` | 255,10,10 |
| 景观 · Landscape | 草地 | `lawn` | 0,220,0 |
| 景观 · Landscape | 植被 | `vegetation` | 0,127,0 |
| 景观 · Landscape | 硬质铺地 | `stone paving` | 210,210,210 |

厅堂与居室的前两项分别为向阳面和背阴面，厅堂第三项为山墙。楼阁分内部和边缘。部分建筑共用深灰色，边缘像素也可能偏离标准色值。区分建筑子类时需结合相邻颜色和轮廓。

For halls and residential rooms, the first two colors represent sunlit and shaded faces. The third hall color marks gables. Towers use interior and edge colors. Some building classes share dark gray, and edge pixels may vary. Use adjacent colors and outlines when separating architectural subclasses.

## 04　引用与许可 · Citation and license

数据集配套论文 · Dataset paper

Luo, Y., Zhang, Z., & Huang, Y. (2026). [Structured Semantic Translation and Diffusion-Based Generation of Lingnan Courtyard Garden Spatial Layouts: A Multi-Level Evaluation Framework](https://doi.org/10.3390/buildings16173549). *Buildings*, 16(17), 3549.

数据集沿用 [CC BY-NC 4.0](LICENSE)，非商业使用须署名。基础模型由使用者另备。引用工作流时，请注明[项目地址](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset)及所用提交版本。

The dataset retains its [CC BY-NC 4.0](LICENSE) license for noncommercial use with attribution. Users supply their own base checkpoint. When citing the workflow, include the [repository URL](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset) and commit ID.
