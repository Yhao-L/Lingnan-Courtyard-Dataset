# 岭南庭园数据集与 ComfyUI 布局生成工作流

**简体中文** · [English](README.en.md)

[图文数据集](dataset/) · [样本清单](sample_list.xlsx) · [工作流文件](workflow/Lingnan_Courtyard.json) · [示例底图与范围图](workflow/input/) · [模型权重](#weights) · [配套论文](https://doi.org/10.3390/buildings16173549)

本项目收录 63 例岭南庭园的标准化色块平面及对应的英文描述，并提供可直接导入 ComfyUI 的布局生成工作流。设计者可以先给定用地边界，用文字描述庭院数量、组合方式和景观类型，再通过庭院范围图调整各庭院的位置与尺度。

> **微调权重需单独下载。** [LoRA（31.6 MiB）](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/lingnan_v0.1_10080.safetensors) 和 [ControlNet（1.35 GiB）](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/diffusion_pytorch_model.safetensors) 均位于 [v1.0.0 发布页](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/tag/v1.0.0) 的 **Assets** 中。仓库 ZIP 包含数据集、工作流和示例图，不含模型权重。

## 示例 · 广府园北部庭园

广州市文化馆广府园北部庭园由两个并排的庭院组成。使用相同的用地底图、英文描述与随机种子，切换以下两种模式，即可比较庭院范围图对双庭位置和形态的影响。

| 用地底图 | 庭院范围图 | 原园色块平面 |
|:---:|:---:|:---:|
| [<img src="workflow/input/G037_base.png" width="225" alt="黑色区域表示用地范围">](workflow/input/G037_base.png) | [<img src="workflow/input/G037_control.png" width="225" alt="两个白色区域表示并排的庭院">](workflow/input/G037_control.png) | [<img src="dataset/37.png" width="225" alt="广府园北部庭园的标准化色块平面">](dataset/37.png) |
| 两种模式共用 | 仅模式 B 使用 | 仅供对照，不输入模型 |

- **A · 语义控制**　给定用地边界，根据英文描述生成布局。
- **B · 联合控制（默认）**　在模式 A 的基础上加入庭院范围图，进一步指定各庭院的位置与尺度。

<a id="weights"></a>

## 模型下载与安装

两种模式都需要 Stable Diffusion 1.5 基础模型和岭南庭园 LoRA。模式 B 还需要庭院范围 ControlNet。请按下表放置模型，保留文件名，刷新 ComfyUI 的模型列表后核对对应节点。

| 模型与节点 | 下载 | 存放路径（相对于 ComfyUI 根目录） |
|---|---|---|
| Stable Diffusion 1.5 · `#4` | 自行准备 | `models/checkpoints/v1-5-pruned-emaonly.safetensors` |
| 岭南庭园 LoRA · `#11` | [10,080 步](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/lingnan_v0.1_10080.safetensors) | `models/loras/lingnan_v0.1_10080.safetensors` |
| 庭院范围 ControlNet · `#51` | [E07，6,000 步](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset/releases/download/v1.0.0/diffusion_pytorch_model.safetensors) | `models/controlnet/diffusion_pytorch_model.safetensors` |

<details>
<summary>核对微调权重的 SHA-256 校验值</summary>

不同训练步数的 ControlNet 权重可能同名。若本地已有同名文件，可在对应模型目录下新建子目录存放下载的权重，再在加载节点中选择该文件。

```text
3495479016b13b11fcd0ab4971ba2893d903a506169bc8fb83aa8f6de0f4902e  lingnan_v0.1_10080.safetensors
b86399b7809c35d80dd3c83872858403a5612e2e1685d86769b19b79bab7e620  diffusion_pytorch_model.safetensors
```

</details>

## 在 ComfyUI 中运行

1. 下载[工作流文件](workflow/Lingnan_Courtyard.json)、[用地底图](workflow/input/G037_base.png)和[庭院范围图](workflow/input/G037_control.png)。在 GitHub 文件页选择 **Download raw file**。将两幅 PNG 放入 `ComfyUI/input/`，也可以在图像节点中分别上传。
2. 将 JSON 文件拖入 ComfyUI 画布，核对模型文件名和两幅输入图的预览。工作流使用 ComfyUI 内置节点，无需安装额外节点。
3. 在绿色的「语义条件」节点 `#6` 中查看或修改英文描述。左侧的「设计任务单」仅供记录构思，不参与生成。
4. 首次运行可保留默认的 **B 联合控制**。切换到 **A 语义控制** 时，选中紫色的「范围控制」节点 `#52`，右键选择 **旁路（Bypass）**，或按 `Ctrl+B`（macOS 使用 `⌘B`）。再次切换即可恢复模式 B。用地掩膜始终生效。
5. 点击 **运行**。解码后的原始平面将以 PNG 格式保存至 `ComfyUI/output/Lingnan/`。

### 调整设计方案

| 设计意图 | 操作 |
|---|---|
| 比较同一构思下的多个方案 | 保留所有输入，仅修改 `#3` 的随机种子。 |
| 移动庭院或调整尺度 | 在模式 B 中替换 `#50` 的范围图，保持用地、文字和种子不变。 |
| 改变庭院组合方式 | 修改 `#6` 的英文描述。使用模式 B 时，同步调整范围图。 |
| 更换用地 | 替换 `#14` 的底图。使用模式 B 时，将范围图与新底图对齐。 |

自备输入图时，两图均使用 **512 × 512 像素、无透明通道的 RGB PNG**，方向、缩放和位置保持一致。各灰度值在 R、G、B 三个通道中相同。

| 输入图 | 黑色（0） | 深灰（64） | 白色（255） |
|---|---|---|---|
| 用地底图 `#14` | 用地以内 | — | 用地以外 |
| 庭院范围图 `#50` | 用地以外及必要的庭院分隔线 | 其余界内区域 | 庭院范围 |

如需白底图用于评价，可另存一份输出图，依据用地底图将界外区域置白。

<details>
<summary>示例参数与复测记录</summary>

- 运行环境为 ComfyUI 0.5.1，前端版本 1.34.9，工作流 JSON 版本 0.4。工作流包含 15 个内置处理节点和 1 个备注节点。
- 基础模型为 SD 1.5。LoRA 的模型与 CLIP 强度均为 0.50。ControlNet 强度为 1.0，起止比例分别为 0 和 1。
- 采样器为 Euler，调度器为 `normal`，采样 32 步，CFG 为 7，降噪强度为 0.95。默认固定种子为 `20261023`，另一组测试种子为 `20261022`。
- 示例沿用配对实验的英文描述，在 [37.txt](dataset/37.txt) 的 `double-courtyard layout` 后加入 `2 distinct courtyards`。数据集原文保持不变。比较两种模式时使用相同的描述。
- 已在 macOS（MPS）上使用上述两份微调权重复测 G037。两种模式各使用两枚种子，四次运行均生成 512 × 512 像素的 PNG。执行参数与实验存档一致，输出与原 CUDA 环境的结果存在像素差异。

</details>

[ComfyUI 官方工作流指南](https://docs.comfy.org/basic-concepts/workflow)

## 数据集

[数据集目录](dataset/)包含 `01.png` 至 `63.png` 及同编号的 `.txt` 文件。每组样本由一幅作者重绘的色块平面和一份结构化英文描述组成。图像统一为 512 × 512 像素，各园实际比例不同。公开文件不含原始平面扫描件。[样本清单](sample_list.xlsx)记录案例名称、类型、占地面积、建造年代与时代。

| 语义字段 | 样本分布（例） |
|---|---|
| 时代风格 | 传统 25 · 现代 38 |
| 数量结构 | 单庭 17 · 双庭 23 · 多庭 23 |
| 组织方式 | 并排 9 · 串列 2 · 错列 12 · 综合 23 |
| 庭院景观类型 | 平庭 41 · 水庭 33 · 水石庭 24 · 石庭 3 |

仅 46 例双庭及多庭样本标注组织方式。庭院景观类型和构成要素可多选。串列组织和石庭的样本较少，比较不同类型时应考虑样本数量的差异。

### 英文描述模板

```text
Lingnan courtyard garden, architectural plan, <era>, <layout>, <arrangement if applicable>, <courtyard types>, <elements>
```

- 时代风格 · `traditional`、`modern`
- 数量结构 · `single-courtyard layout`、`double-courtyard layout`、`multi-courtyard layout`
- 组织方式 · `parallel arrangement`、`serial arrangement`、`staggered arrangement`、`composite arrangement`
- 庭院景观类型 · `flat courtyard`、`water courtyard`、`water-rock courtyard`、`rock courtyard`

### 构成要素与标准色值

| 类别 | 要素 | 英文标签 | RGB |
|---|---|---|---|
| 建筑 | 厅堂 | `hall` | 100,100,100 / 55,55,55 / 255,100,100 |
| 建筑 | 居室 | `residential room` | 120,120,120 / 55,55,55 |
| 建筑 | 楼阁 | `tower` | 55,55,55 / 255,55,0 |
| 建筑 | 亭榭 | `garden pavilion` | 255,255,0 |
| 建筑 | 连廊 | `covered corridor` | 160,0,0 |
| 建筑 | 隔墙 | `partition wall` | 0,0,0 |
| 景观 | 水体 | `water feature` | 0,127,255 |
| 景观 | 假山 | `rockery` | 255,10,10 |
| 景观 | 草地 | `lawn` | 0,220,0 |
| 景观 | 植被 | `vegetation` | 0,127,0 |
| 景观 | 硬质铺地 | `stone paving` | 210,210,210 |

厅堂与居室的前两项色值依次表示向阳面和背阴面，厅堂第三项表示山墙。楼阁的两项色值分别表示内部和边缘。部分建筑共用深灰色，边缘像素也可能偏离标准色值，区分建筑子类时需结合相邻颜色与轮廓。

## 引用与许可

数据集采用 [CC BY-NC 4.0](LICENSE) 许可，限非商业使用并须署名。引用工作流时，请注明[项目地址](https://github.com/Yhao-L/Lingnan-Courtyard-Dataset)及所用提交版本。

**数据集配套论文**

Luo, Y., Zhang, Z., & Huang, Y. (2026). [Structured Semantic Translation and Diffusion-Based Generation of Lingnan Courtyard Garden Spatial Layouts: A Multi-Level Evaluation Framework](https://doi.org/10.3390/buildings16173549). *Buildings*, 16(17), 3549.
