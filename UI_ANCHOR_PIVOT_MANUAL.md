# UI 手册：Anchor、Pivot 与图形坐标原点

> 适用范围：TDSheepGodot 的界面定位、贴图摆放、缩放与旋转。  
> 最后更新：2026-12-22  
> 本文是独立手册，不依赖具体代码分支；第 4 节用大地图选关界面的真实数值举例。

## 1. 先把四个概念分开

做 UI 时最容易把「锚点」「pivot」「贴图左上角」「图形中心」混成同一个点。它们回答的是不同问题：

| 概念 | 回答的问题 | Godot 里通常对应 |
|---|---|---|
| 布局锚点 Anchor | 父容器变尺寸时，这个控件相对哪里定位 | `Control.anchor_left/top/right/bottom`、`anchors_preset` |
| 节点位置 Position | 控件/节点放在父坐标系的哪里 | `Control.position`（矩形左上角）；`Node2D.position`（本地原点） |
| Pivot / 轴心 | 旋转、缩放时，哪个点保持不动 | `Control.pivot_offset`（相对控件左上角）；对 `Node2D` 而言就是节点自己的原点 |
| 图形注册点 / 原点 | 原画师或 Flash symbol 的 `(0,0)` 落在一块贴图的哪里 | 由每个 Shape 的包围盒反推，不是天生等于贴图中心 |

要点：

- **Anchor 管「摆哪里」，Pivot 管「从哪儿缩放/旋转」。**
- **Pivot 不等于贴图中心。** 原版旗子、云纹、锁的 pivot 甚至可能落在图形右下角或底部。
- **Pivot 也不等于布局锚点。** 子控件自己的 pivot 只影响它自己被旋转/缩放的变换；父控件缩放时，绕的是父控件自己的 pivot。
- **修改 `pivot_offset` 不会移动静态位置。** 它只改变旋转/缩放的支点；静态位置仍由 `position`（以及父节点的 transform）决定。
- 读任何「偏移」前先问一句：**相对哪个原点和坐标系？** 父控件坐标、地图坐标、贴图局部坐标不能混用。

```text
父容器坐标
└─ Control 的矩形（position 是它的左上角）
   ├─ top-left ────────────── position
   ├─ pivot 点 ───────────── position + pivot_offset   ← 缩放/旋转绕这里
   └─ 贴图的视觉包围盒 ─────── 不一定和矩形/中心重合
```

## 2. Godot 的具体行为

### 2.1 Control

- `position` 是 Control 矩形的**左上角**（相对于父 Control）。
- `pivot_offset` 默认是 `(0, 0)`，也就是默认绕左上角缩放。
- 旋转/缩放绕 `position + pivot_offset`。
- `anchor_left/top/...` 决定控件矩形如何跟随父容器尺寸变化；它们不决定贴图的视觉中心。
- 只给 Control 设 `anchors_preset = CENTER` 不会自动把它的 pivot 改到中心；需要单独设 `pivot_offset`。

### 2.2 Node2D / Sprite2D / AnimatedSprite2D

- `Node2D.position` 就是节点原点在父坐标系的位置。
- `Sprite2D.centered = true` 时，贴图以节点原点为中心绘制；`centered = false` 时从节点原点向右下绘制。
- `offset` 是**绘制偏移**，不是 pivot。`centered = false` 时可用 `position + offset` 把原版 symbol origin 对准语义锚点，同时让节点 `position` 本身继续保持为语义 pivot。
- 父节点缩放时仍只认父节点的 pivot；子节点自己的 `pivot_offset`/原点不会改变父节点的缩放支点。

### 2.3 最稳妥的摆放公式

已知一张图的包围盒左上角相对「原版语义原点」的偏移是 `art_offset`，要让这个语义原点落在父坐标的 `target_anchor`：

```gdscript
# Control（例如 TextureRect）
control.position = target_anchor + art_offset
control.pivot_offset = -art_offset
# 静态绘制左上角仍是 target_anchor + art_offset；
# 但 control.position + control.pivot_offset == target_anchor
```

```gdscript
# Node2D / AnimatedSprite2D（例如原版 challenge arrow）
sprite.centered = false
sprite.position = target_anchor       # 节点原点 = 语义 pivot
sprite.offset = art_offset            # 画布左上角相对语义原点的偏移
```

不要把 `art_offset` 直接加进 pivot，也不要把 `pivot_offset` 当定位工具；它只负责「从哪里变换」。

## 3. 命名和坐标空间约定

在本项目的大地图里，至少有三层坐标，任何偏移都要写明单位/原点：

1. **外框坐标系**：根控件局部坐标，`frame_page.png` 的左上角是 `(0,0)`。
2. **地图坐标系**：650×450 遮罩内坐标，原点在原版 `worldMapMc` 中心；遮罩范围是 `[-325,325] × [-225,225]`。
3. **节点/标记局部坐标**：每个节点的按钮左上角、贴图左上角等。

推荐的数值命名：

- `*_OFFSET`：贴图左上角相对语义原点的偏移（通常是负数）。
- `*_POS`：某个语义点在父坐标系里的位置。
- `*_PIVOT`：只写旋转/缩放轴心的局部位置，不混用页面绝对坐标。
- `NODE_ART[level_id]`：每关 `_m_mc`（锁/箭头的注册点）相对节点中心的偏移，不是 bbox 偏移。

## 4. 实例：大地图选关界面的 anchor / pivot

### 4.1 四张底图、木框、遮罩共用同一套坐标

选关界面以原版 **650×450 遮罩**为权威，而不是木框的透明开口：

- 遮罩左上在原版舞台坐标：`(-325, -225)`。
- 木框 `side_mc` 舞台左上：`(-346.10, -273.72)`，舞台尺寸 `(720.61, 511.36)`。
- 所以 Godot 外框坐标系里，地图左上角 `map_pos` 应为：

```text
map_pos = (-325, -225) - (-346.10, -273.72)
        = (21.10, 48.72)
```

- 木框素材烘焙尺寸 `714×506`，还原到原版舞台要按轴分别缩放：

```text
frame_scale_x = 720.61 / 714 = 1.00926
frame_scale_y = 511.36 / 506 = 1.01060
```

- 地图 `map_scale` 必须是 `(1, 1)`：底图是原图的 1:1 遮罩裁切，不再缩放。
- 场景里不要保留随手调的 `frame_scale = 1.05`、`map_pos = (20,25)`、`map_scale = 1.1`；它们会破坏底图与木框的原版关系。
- 窗口适配用 `WorldMapPageView.place_in()` 对**整块舞台**统一缩放：
  - 根 Control 的 `pivot_offset = PAGE_SIZE * 0.5 = (325, 225)`；
  - 用 `visual_rect()`（含溢出画框的装饰）的中心对准区域中心；
  - 这样底图、关卡点、木框、牌匾、船和翻页箭头保持原版的相对位置。
- 这里的 `(325,225)` 是**舞台适配用 pivot**；下面单个标记的 pivot 是另一层坐标，不要混为一谈。

### 4.2 底图本身要先按遮罩裁，不是缩放整页

FFDec 导出的整张 `TheWorld_ui_N` PNG 反而带外发光/滤镜多出来的一圈透明边距，尺寸比 sprite bounds 大。**PNG 的 (0,0) 不是 Flash stage 原点**。正确处理是：

1. 用 XML 的 sprite bounds 找到真正的 sprite 原点。
2. 用 alpha 扫描找 PNG 不透明内容的起点，校正 FFDec 的额外边距。
3. 用原版居中 650×450 遮罩去裁原像素，**不是把整张 PNG 缩成 650×450**。

本项目的四页取景框（源图 1:1 像素）：

| 页 | FFDec 原图 | 裁切 `(x, y, 650, 450)` |
|---|---|---|
| 羊羊大陆 | 703×488 | `(16, 38)` |
| 冰火岛 | 677×480 | `(16, 22)` |
| 工业城市 | 712×484 | `(52, 52)` |
| 第四大陆 | 703×488 | `(16, 38)` |

工业城市原图比遮罩底边少 18px，用原版 `_bg` 颜色 `#EBB26F` 补齐，不要透明洞/拉伸。

> 踩坑记录：曾经把 FFDec `TheWorld_fun_2` 整页导出图的透明边距当成舞台偏移，给第 2 页 12 个节点统一加了 `(+39,+39)`；后来发现真正的问题是四张底图被整页缩放，底图按遮罩重裁之后这 39px 必须撤掉。**导出图的 canvas padding 不是 anchor，也不是 pivot。**

### 4.3 状态标记：原版 tag_mc 的 (0,0) 才是 pivot

`TheWorld.swf` 里状态 Shape 是 `tag_mc` / `tag_curr_mc` 的子对象，父级注册点是 `(0,0)`。Shape 的视觉包围盒并不以原点为中心，因此原版数值本身就是「左上角相对原点的偏移」：

| 状态 | 原版 Shape | 左上角相对语义原点 `*_OFFSET` | 贴图尺寸 |
|---|---|---|---|
| 锁定 | DefineShape3 | `(-16.80, -20.75)` | 34×42 |
| 通关 | DefineShape7 | `(-34.60, -41.75)` | 38×42 |
| 噩梦战斗中 | DefineShape8 | `(-22.95, -32.10)` | 46×34 |
| 噩梦开启 | DefineShape9 | `(-22.95, -32.10)` | 46×34 |
| 普通战斗中 | DefineShape11 | `(-18.80, -20.25)` | 38×41 |

Godot 里 `mark` 是透明 64×64 点击按钮的 `TextureRect` 子节点；按钮中心 = 节点地图锚点。落地代码：

```gdscript
# base = node_clip_pos(node)；按钮 position = base + NODE_HIT_OFFSET
mark.position = pivot_pos + shape_offset - NODE_HIT_OFFSET
mark.pivot_offset = -shape_offset
```

- 对通关/战斗中/噩梦：`pivot_pos = Vector2.ZERO`，语义 pivot 落在 **节点中心**。
- 对锁定：`pivot_pos = NODE_ART[level_id]`，语义 pivot 落在 **每关 `_m_mc`（锁）位置**；所以锁的偏移还需叠加每关 `NODE_ART`。
- 检查式：`mark.position + mark.pivot_offset`（再加按钮自身位置）必须等于语义锚点。
- 注意：`-shape_offset` 只是把 pivot 挪到原版原点，**不改变静态绘制位置**。所以补 pivot 前后静态截图应该逐像素一致；改变的只是以后单独缩放/旋转 `mark` 时是否绕正确支点。

### 4.4 挑战箭头：AnimatedSprite2D.position 是原版 m_mc，画布偏移放 offset

原版 `check_lock()` 可以挑战时使用 `GuideMask.ARROWHEAD`（`effect.swf` 的 19 帧 `DefineSprite_110_arrowhead`），并设：

```as3
_s.x = m_mc.x;
_s.y = m_mc.y;
```

19 帧并集的画布左上角相对符号原点是 `(-25.90, -93.30)`，画布 52×89。Godot 实现：

```gdscript
const CHALLENGE_ARROW_OFFSET := Vector2(-25.90, -93.30)  # 画布左上角 - pivot

arrow.centered = false
arrow.position = Vector2(art[0], art[1]) - NODE_HIT_OFFSET  # 节点原点 = base + art = m_mc
arrow.offset = CHALLENGE_ARROW_OFFSET                       # 仅绘制偏移
```

错误写法：把 `arrow.position` 设成画布左上角、让 pivot 停在贴图左上角；那样做只有静态显示可能碰巧对，节点原点/箭头 pivot 已经错了。这里刻意**不**把 pivot 改成 52×89 图片的几何中心：原版箭头符号的原点在画布偏下，是动画跳动和旋转的依据。

### 4.5 按钮 hover 缩放：缩的是父按钮，pivot 在它自己身上

- 节点按钮是 64×64 透明点击区：`btn.position = base + (-32,-32)`。
- 设 `btn.pivot_offset = (32,32)`，所以按钮缩放 1.08 倍时绕按钮中心，也就是节点地图锚点 `base`。
- 子节点 `mark.pivot_offset` / `arrow.position` 是它们**自己被单独变换**时才起作用的 pivot；父按钮 `btn.scale = 1.08` 时，整组子节点绕父按钮的 pivot 缩放。不要期待子节点 pivot 会改变父按钮的缩放中心。
- 如果只想让某个标记自己呼吸/抖动/旋转，就对标记自身做变换，此时它正确的 pivot（原版注册点）才会生效。

## 5. 常见错误清单

- [ ] **把贴图中心/包围盒中心当 pivot。** 不对称的旗子、云纹、箭头尤其容易错；应以原版 symbol 的注册点为准。
- [ ] **只设 anchor（或 position）不设 pivot。** 静态可能对，但一缩放或旋转就绕左上角飞出去。
- [ ] **以为改 pivot 就等于搬位置。** `pivot_offset` 不参与静态布局；定位仍要改 `position`。
- [ ] **混淆 Node2D 原点与 Control 左上角。** `AnimatedSprite2D.centered = true/false`、`offset` 和 `position` 各管一件事。
- [ ] **把父控件缩放与子控件缩放混为一谈。** 父级变换绕父级 pivot；子级 pivot 不影响父级。
- [ ] **裁掉透明边距后不重算 offset。** 本项目的 shape/贴图不 trim，偏移全部按原图原尺寸量。
- [ ] **拿 FFDec 导出图的 canvas 当作舞台坐标。** 透明边距、滤镜外扩都是导出画布的事，不是原版 anchor/pivot。
- [ ] **把底图整页压缩来凑画框。** 原版以 650×450 遮罩为准；应该按遮罩裁 1:1 原像素，木框按 `side_mc` 的舞台比例还原。
- [ ] **为了对齐美术平台/奶油圆盘去改节点坐标。** 原版 XML 锚点和美术画心不一定重合；权威是原始 `mX_mc` / `mX_m_mc` 和遮罩坐标。
- [ ] **在场景里存一组手调常量当成规范。** 例如随手把 `map_scale` 调 1.1、`frame_scale` 调 1.05，各层关系会脱节；要么回归原版推导值，要么整体 `place_in()` 统一缩放。

## 6. 自检方法

1. **算一遍支点**：`semantic_pivot = position + pivot_offset`（嵌套时逐层加到父坐标）；必须等于预期语义点。
2. **变换测试**：把该标记 `scale` 从 1.0 改到 1.5，pivot 点应原地不动；如果它往左上/右下跑了，就是 pivot 错。
3. **纯 pivot 重构测试**：只补 `pivot_offset`/改 `offset` 时，静态截图应逐像素一致（diff = 0）。若像素变了，说明同时改了落点。
4. **父子变换分开测**：先单独缩父按钮确认绕节点锚点，再单独缩子标记确认绕原版注册点。
5. **源坐标回归**：底图用原版遮罩裁切后的 RGBA 哈希/像素特征锁版本，场景检查 `frame_scale`、`map_pos`、`map_scale` 必须回到默认推导值。
6. **原文来源**：图名、地名等文字以 `TheWorld.swf` 的 `DefineEditTextTag` 文本项为准（4 个图名 + 46 个地名），不要 OCR 底图或凭记忆拼写。
