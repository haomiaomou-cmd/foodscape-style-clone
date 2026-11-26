---
name: foodscape-style-clone
description: 超现实美食场景摄影（Foodscapes）风格分析与生成。当用户提供参考图片要求"总结图片/海报风格特点"、"克隆/仿制/生成同风格图片"、或将一张风景/场景照片转换成"食物超现实版"（如把太阳换成蛋黄）时使用本 skill。触发词：图片风格、风格克隆、同风格图片、美食超现实、把太阳换成食物、Foodscapes。
---

# Foodscape Style Clone — 超现实美食场景摄影风格克隆

## Overview

分析用户提供的参考图片，提炼"超现实美食场景摄影"（Foodscapes，类似 Carl Warner / 田中达也风格）的核心风格要素，然后按两种模式生成新图片：

- **模式 A（组图生成）**：用户只提供风格参考图，要求"生成一组同风格图片" → 文生图产出多张新创意。
- **模式 B（主体转换）**：用户提供一张主体/场景照片（如风景照） → 图生图转换。模式 B 有三个子模式：
  - **B1 全景风格化**：场景所有元素都"食物化"（太阳→蛋黄、云→蛋白霜、草地→抹茶糖霜）。
  - **B2 单元素替换**（实战中最高频，默认优先）：只替换用户指定的一个元素（如"只改太阳"），其余保持原图原貌。
  - **B3 渐进叠加**：在上一张已转换的成品上继续叠加下一个元素转换（如先做果冻海、再在其上把沙滩换成椰蓉），逐步构建"完全体"。
- **迭代模式**：用户说"换一个"时，保持构图与元素不变，只切换食物主角的质感路线（如镜面巧克力→软糯麻薯→蓬松椰丝），产出的多版本可并列放入合集供对比。

## 核心风格框架（分析维度）

按以下六个维度分析参考图，输出风格总结（用户用中文交流时用中文输出）：

1. **食物替换逻辑**：哪些食物被放大/伪装成哪些场景元素（煎蛋=日出、可颂=热气球等），这是风格的灵魂
2. **质感精度**：食物纹理是否摄影级逼真（焦皮、光泽、气孔）——prompt 中必须强调 photorealistic food texture
3. **构图**：一图一个创意主体，居中或占视觉重心，四周大量留白（minimal composition, large negative space）
4. **光线**：电影感自然光且每张有光源叙事（日出暖光/冰川冷调/棚拍光/星空）
5. **配色**：每张仅 2-3 个主色，prompt 中明确写 "only N colors dominate: ..."
6. **排版**：默认无文字、无图形装饰；若参考图带排版则按海报类 skill 处理

## 工作流程

### 第一步：区分素材类型

- **参考图**（1-N 张）：用于提炼风格。
- **主体图**（0-1 张）：要被转换的照片。通常是最后一张或用户明确指定的那张。
- 用 ViewImage 逐张确认内容，**全黑/无法识别的图必须如实告知用户，不得猜测其内容**。
- 用户未指定主体图且存在歧义时，先询问，不要猜。

### 第二步：输出风格分析

按上面六维度输出 markdown 风格总结，先分析后生成。分析要具体到可直接转写成英文 prompt。

### 第三步：告知积分并生成

**生成前必须告知用户：单张图片生成约消耗 5-10 积分。** 用户明确要求生成后即执行，不必反复确认。

通过 ToolSearch 加载 ImageGen，用 DeferExecuteTool 调用。

**模式 A（组图）**——text-to-image，prompt 模板：

```
Hyperrealistic surreal food landscape photography.
[创意描述：A giant <food> <伪装成的场景元素> <所在场景>，主体动作/位置]
Photorealistic food texture details: [纹理细节，如 glossy moist sheen, charred crust, visible grains]
[光线：cinematic natural lighting, sunset/golden hour/midday/starlight]
Minimal composition, large negative space of [天空/水面/沙滩].
Only [N] colors dominate: [色1], [色2], [色3].
Ultra detailed food texture, photorealistic 3D render quality, vertical format, no text.
```

创意选择规则：每个创意必须满足"食物↔场景元素"的形状/质感双关（如寿司船=米饭白+三文鱼橙像浮岛；西瓜=红肉绿皮像海岛）。一次生成 3-4 张，创意之间主题不重复。

**模式 B1（全景风格化）**——image-to-image，image1=主体照片，input_fidelity=high：

```
Transform this [照片类型] photo into a hyperrealistic surreal food landscape
while keeping the exact same composition, framing and lighting:
keep [构图骨架元素清单]。
Replace [元素1] with [食物1，含质感描述]。
Replace [元素2] with [食物2，含质感描述]。
[其余元素的处理]
Hyperrealistic food textures, cinematic lighting, only [N] colors dominate: [...].
Photorealistic 3D render quality, vertical format, no text.
```

**模式 B2（单元素替换）**——image-to-image，image1=主体照片，input_fidelity=high。关键规则是"唯一改动"，prompt 必须显式约束：

```
Edit this photo with ONE single change only:
replace the [目标元素] with a [食物描述，含质感] in exactly the same position/size.
Keep absolutely everything else identical to the original photo:
[逐项列出必须保持不变的元素：clouds stay as normal realistic clouds, mountains unchanged, foreground unchanged].
No other food elements, no texture changes anywhere else.
Photorealistic result, seamless integration, natural lighting, no text.
```

参数约定：size 竖版用 `1024x1536`（横版用 `1536x1024`），quality=high。ImageGen prompt 一律英文，与用户的交流用中文。

**模式 B3（渐进叠加）**——image1 = **上一张已转换的成品**（不是原始照片），prompt 仍然用 B2 的"ONE single change only"模板，只是基准图换成了成品图。适用场景：用户想逐步构建复杂甜品场景（例：先做果冻海 → 在果冻海成品上把沙滩换成椰蓉 → 得到"完全体"）。注意点：
- 每一步都只改一个元素，上一轮已转换的元素要在 prompt 的 keep 清单中明确保护（如 "the glossy translucent blue jelly lagoon with its jelly edge cross-section at the shoreline stays completely unchanged"）。
- 叠加完成后主动告知用户当前是"完全体"，并列出已叠加的元素清单。

### 液态/光滑元素的强化模板（实战验证 ×2）

水面、云海等液态元素转果冻/奶油时，第一版生成常"看起来还是水"。此时按以下强化词重试一次（最多一次）：

```
[元素] must clearly read as [jelly/gelatin dessert], NOT water/liquid:
rich saturated [色] color, thick glossy candy-like surface shine with strong specular highlights,
soft folded [jelly/meringue] layers, small air bubbles trapped inside glowing in the sunlight,
visible rounded thickness cross-sections at the edges, inner frozen wobble ripples like set jelly.
```

### 校验与重试决策表

| 症状 | 处理 |
|---|---|
| 有乱码/多余改动/主体变形 | 缩短文案、加大写 ONLY ONE change，重试一次 |
| 液态元素转换后仍像水 | 用上面的强化模板重试一次 |
| 转换痕迹生硬、接缝明显 | prompt 加 seamless integration，重试一次 |
| 重试后仍不达标 | 如实告知用户两版差异，让用户选择或换创意方向 |

### 第四步：校验与交付

1. 用 ViewImage 查看每张生成结果，核对：
   - 模式 A/B1：食物质感是否逼真、构图是否极简留白、配色是否克制、有无文字乱码
   - 模式 B2：**目标元素已替换 + 其余元素确实未被改动**（重点核对有没有"顺手"把云也变成奶油）
   - 模式 B3：新叠加元素已生效 + 此前已转换的元素仍完整保留
2. 按"校验与重试决策表"决定是否重试（最多一次）。
3. 用 present_files 呈现全部成品，回复中包含：风格总结要点、文件路径、本次积分消耗提示、可调整项（换食物主角/换场景/换比例）。
4. **连续多张产出后**，主动提议整理合集页（HTML 画廊，收录全部成品 + "原元素→食物"转换说明 + 点击放大）。

## 已验证的创意双关库

15+ 组实战验证过的"元素→食物"双关已沉淀在 `references/double-pun-library.md`。选择新创意时优先参考该库，避免撞车并保证双关成立（形状/质感/颜色至少两项吻合）。

## 常见陷阱

- 参考图里混入全黑截图：直接说明无法识别，不要基于猜测生成。
- 模式 B2 时模型"热心过头"把其他元素也食物化：prompt 中用大写强调 ONLY ONE change 和 keep absolutely everything else identical。
- 液态元素（水/云/浪）转果冻、奶油类质感时第一版极易"仍然像水"：必须用强化模板，不能直接交付第一版。
- 一次生成多张时主题撞车（两张都是"海上食物船"）：先列创意清单再逐一检查双关是否成立。
- 竖版手机壁纸类需求优先 1024x1536；用户没提比例时默认竖版。
- 用户说"换一个"时只换食物主角的质感路线，不要改动构图与已确认的其他元素。
