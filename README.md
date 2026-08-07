# Lingnan Courtyard Dataset 岭南庭园结构化色块数据集

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)

> A structured, color-coded plan dataset of Lingnan (岭南) courtyard gardens, built for machine-learning generation and evaluation of regional garden spatial layouts.
>
> 面向机器学习生成与评价的岭南庭园平面布局结构化色块数据集。

---

## English

### Overview
This dataset accompanies the study *"Structured Semantic Translation and Diffusion-Based Generation of Lingnan Courtyard Garden Spatial Layouts: A Multi-Level Evaluation Framework."* It encodes the plan layouts of 63 representative Lingnan courtyard gardens — spanning traditional (Qing-to-Republican private gardens) and modern (post-1950s Lingnan architecture with courtyard character) examples — into a unified, machine-learnable visual-and-semantic format.

Each sample is a **normalized color-coded plan** paired with a **structured English prompt** that describes its era, spatial structure, courtyard organization, courtyard type, and constituent elements.

### What's inside
| Path | Content |
|---|---|
| `dataset/01.png … 63.png` | Normalized color-coded plan images (512×512, white background) |
| `dataset/01.txt … 63.txt` | Structured prompt for the matching image |
| `sample_list.xlsx` | Sample catalogue: name, courtyard type, site area, construction date, era |

- **63 samples**: 25 traditional + 38 modern; by structure 17 single-courtyard / 23 double-courtyard / 23 multi-courtyard.
- Images contain **only the authors' own normalized color-block redrawings** — no copyrighted original plan scans are distributed.

### Color encoding
Plan elements are grouped into two categories (11 element types). Each element has a fixed RGB code so areas can be measured directly by pixel counting.

| Category | Element | Label | RGB |
|---|---|---|---|
| Architectural | Hall 厅堂 | `hall` | sunlit 100,100,100 / shaded 55,55,55 / gable 255,100,100 |
| Architectural | Residential room 居室 | `residential room` | sunlit 120,120,120 / shaded 55,55,55 |
| Architectural | Tower 楼阁 | `tower` | inner 55,55,55 / edge 255,55,0 |
| Architectural | Garden pavilion 亭榭 | `garden pavilion` | 255,255,0 |
| Architectural | Covered corridor 游廊 | `covered corridor` | 160,0,0 |
| Architectural | Partition wall 隔墙 | `partition wall` | 0,0,0 |
| Natural | Water feature 水体 | `water feature` | 0,127,255 |
| Natural | Rockery 假山山石 | `rockery` | 255,10,10 |
| Natural | Lawn 草地 | `lawn` | 0,220,0 |
| Natural | Vegetation 植被 | `vegetation` | 0,127,0 |
| Natural | Stone paving 硬质铺地 | `stone paving` | 210,210,210 |

### Prompt structure
Prompts are assembled in a fixed order so each image maps to a complete spatial-prototype description:

```
Lingnan courtyard garden, architectural plan, <era>, <spatial structure>,
<courtyard organization>, <courtyard type(s)>, <constituent elements...>
```

Controlled vocabulary:
- **Era**: `traditional` / `modern`
- **Spatial structure**: `single-courtyard layout` / `double-courtyard layout` / `multi-courtyard layout`
- **Organization**: `parallel arrangement` / `serial arrangement` / `staggered arrangement` / `composite arrangement`
- **Courtyard type**: `flat courtyard` / `water courtyard` / `water-rock courtyard` / `rock courtyard`
- **Elements**: `hall`; `residential room`; `tower`; `garden pavilion`; `covered corridor`; `partition wall`; `water feature`; `rockery`; `lawn`; `vegetation`; `stone paving`

### Contributions
- **First structured, color-coded plan dataset dedicated to Lingnan courtyard gardens**, filling a gap left by prior work focused on Jiangnan or generic Chinese gardens.
- **Theory-grounded structured annotation** based on the courtyard-centered compositional logic articulated by Xia Changshi and Mo Bozhi: courtyard units, spatial structure, organization mode, courtyard type, and constituent elements are distinguished through plan-readable criteria.
- **Multimodal, five-layer semantics** — a normalized image is paired with a structured prompt encoding period style, spatial structure, organization mode, courtyard type, and constituent elements — making the data directly usable for text-conditioned generation (e.g. LoRA fine-tuning) and quantitative element-proportion evaluation.
- **Normalized controlled vocabulary** for structured prompts, with labels aligned to the annotation framework used in the accompanying manuscript.

### Limitations & roadmap
**Limitations**
- Small scale (63 samples) and uneven sourcing across eras and organization types.
- Normalization to color blocks discards scale, material, and spatial-experience information.
- Serial organization (2 samples) and the rock-courtyard type (3 samples) are underrepresented, limiting reliable control for these low-frequency configurations.

**Planned iterations**
- Expand sample count and rebalance across era / structure / organization.
- Add graph-structured or hierarchical semantic annotations and introduce verifiable relational constraints during generation or screening.
- Explore finer conditioning (boundary, scale) to improve stability on complex composite layouts.

### License
Released under **[CC BY-NC 4.0](LICENSE)**: free to share and adapt for non-commercial purposes with attribution.

### Citation
> Citation to be added upon publication. If you use this dataset, please cite the accompanying paper (details forthcoming).

---

## 中文

### 简介
本数据集为论文《面向机器学习生成的岭南庭园空间布局结构化转译与生成评价》的配套数据。它将 63 例典型岭南庭园的平面布局——涵盖传统（清代至民国私家庭园）与现代（20 世纪 50 年代以来具庭园特征的岭南建筑）两类——编码为统一、可供机器学习的视觉与语义格式。

每个样本由一张**归一化色块编码图**与一段**结构化英文提示词**配对组成，提示词描述其时代风格、空间结构、庭院组织方式、庭院类型与构成要素。

### 目录内容
| 路径 | 内容 |
|---|---|
| `dataset/01.png … 63.png` | 归一化色块编码图（512×512，白底） |
| `dataset/01.txt … 63.txt` | 与图对应的结构化提示词 |
| `sample_list.xlsx` | 样本清单：名称、庭园类型、占地面积、建成时间、所属时代 |

- **63 例样本**：传统 25 例 + 现代 38 例；按结构分为单庭 17、双庭 23、多庭 23。
- 仓库仅发布**作者自绘的归一化色块图**，不包含任何受版权保护的原始平面扫描件。

### 色块编码
平面要素归为建筑、自然两大类共 11 种类型，每种要素设唯一 RGB 编码，便于按像素直接统计面积（编码对照见上方英文表）。

### 提示词结构
提示词以固定顺序拼接，使每张图对应一段完整的空间原型描述：

```
Lingnan courtyard garden, architectural plan, <时代>, <空间结构>,
<组织方式>, <庭院类型>, <构成要素...>
```

受控词表：
- **时代**：`traditional` / `modern`
- **空间结构**：`single-courtyard layout` / `double-courtyard layout` / `multi-courtyard layout`
- **组织方式**：`parallel arrangement` / `serial arrangement` / `staggered arrangement` / `composite arrangement`
- **庭院类型**：`flat courtyard` / `water courtyard` / `water-rock courtyard` / `rock courtyard`
- **构成要素**：`hall`; `residential room`; `tower`; `garden pavilion`; `covered corridor`; `partition wall`; `water feature`; `rockery`; `lawn`; `vegetation`; `stone paving`

### 数据集贡献
- **首个面向机器学习、专门针对岭南庭园的结构化色块平面数据集**，补足了既有研究多集中于江南或泛化中国园林的空白。
- **理论支撑的结构化标注**：依据夏昌世、莫伯治关于岭南庭园以庭院为基本单元的构成逻辑，通过可从平面图中识读的标准区分庭院单元、空间结构、组织方式、庭院类型与构成要素。
- **图文多模态与五层语义**：归一化图与结构化提示词配对，提示词编码时代风格、空间结构、组织方式、庭院类型与构成要素，可直接用于文本条件生成（如 LoRA 微调）与要素占比定量评价。
- **受控词表规范化**：结构化提示词标签已与配套论文中的标注框架保持一致。

### 不足与迭代方向
**不足**
- 样本量有限（63 例），且各时代、各组织方式来源分布不均。
- 色块归一化舍去了尺度、材料与空间体验信息。
- 串列式组织仅有 2 例、山石庭院类型仅有 3 例，对这些低频配置的生成控制仍受限制。

**后续迭代**
- 扩充样本量，并在时代 / 结构 / 组织维度上重新平衡。
- 补充图结构或分层语义标注，并在生成或筛选阶段引入可验证的关系约束。
- 探索更精细的条件控制（边界、尺度），提升复杂综合布局的生成稳定性。

### 许可协议
以 **[CC BY-NC 4.0](LICENSE)** 发布：允许在署名前提下自由共享与改编，**禁止商业用途**。

### 引用
> 论文正式发表后补全引用信息。使用本数据集请引用配套论文（详情待补）。
