---
layout: post
title: UE5《江南》中式油纸伞使用说明（UE 5.9）
date: 2027-01-01 03:57:00 +0800
description: 从组装中式油纸伞、保存自定义款式，到为 Control Rig 的 15 个通道设置关键帧、对比流苏运动效果，以及为不同镜头选择合适的细节层级。
categories: [Coding]
tags: [UE5, Jiangnan, ControlRig]
comments: true
math: false
image:
  path: /assets/img/photos/Jiangnan_Wedding.jpg
  alt: 七大系列演示序列中，灯笼映照下的红金婚伞
---

## 1. 简介

**《江南》（Jiangnan）** 是一套适用于 Unreal Engine 5.9 的可自由组合的中式油纸伞资产。整把伞由一个蓝图 `BP_SevenSeries` 以握持点为基准组装。你可以从一款成品伞开始，按名称更换配件，再根据镜头节奏调整开合速度。

[在 YouTube 观看完整演示](https://youtu.be/cUtIBWb8ejA)，了解七大系列的外观、蓝图换装、Control Rig 开合、流苏物理和整伞 LOD 切换。

{% include embed/youtube.html id='cUtIBWb8ejA' %}

| 江南烟雨 · 柳枝 | 仙侠清梦 · 紫藤 | 暗夜江湖 · 凤凰 |
| :---: | :---: | :---: |
| ![浅色伞面上的柳枝](/assets/img/photos/Jiangnan_Jiangnan.jpg) | ![逆光下的紫藤与花瓣](/assets/img/photos/Jiangnan_Dream.jpg) | ![黑色伞面上的金色凤凰](/assets/img/photos/Jiangnan_Night.jpg) |

> 本文以**七展台版本**为例。选中关卡里的 `BP_SevenSeries`，在细节面板中找到 **10 Rendering → LOD Mode**。如果你的展厅只展示到第 06 台，可以在网格体编辑器中查看四级 LOD。整伞 LOD 下拉菜单、第 01 台旁的操作指引和第 03 台的流苏并排对比均为七展台版本新增的功能。
{: .prompt-info }

**制作静帧**时，请先看第 2、3 节。**制作角色打伞的镜头**时，先确定握持位置，再按第 5 节的示例设置三个关键帧。**布置一排背景伞**时，可以用第 4 节的锁定功能保留部分配件，随机改变风的相位，再按第 7 节的说明选择 **Auto**。

## 2. 使用方法

### 2.1 将《江南》添加到工程

**打开示例工程。** 如果拿到的是工程压缩包，先解压，再用 UE 5.9 打开 `Jiangnan.uproject`，等待着色器编译完成。如果已经通过 Fab 将资产添加到现有工程，请在内容浏览器中打开 `Content/Jiangnan`。下文的文件夹路径均以此为起点。

**迁移油纸伞。** 在源工程中右键单击 `ChineseOilPaperUmbrella` 文件夹，选择 **Migrate（迁移）**。保留依赖项，选择目标工程的 **Content** 文件夹。如果还需要两张示例关卡，请迁移上一级 `Jiangnan` 文件夹。迁移后保留原有的文件夹名称。

| 文件夹 | 主要内容 |
| --- | --- |
| `ChineseOilPaperUmbrella/Blueprints` | 主蓝图 `BP_SevenSeries`，以及 `Types` 中的系列预设类型、基础款式类型和下拉菜单枚举 |
| `ChineseOilPaperUmbrella/Presets` | 七大系列、雨后旧化款和你保存的自定义预设 |
| `ChineseOilPaperUmbrella/ControlRigs` | 伞 Actor 的 `Board` 组件所用的控制绑定 `CR_Parasol` |
| `ChineseOilPaperUmbrella/Editor` | 可选的油纸伞设计器和用于同步暂停预览的工具 |
| `ChineseOilPaperUmbrella/Meshes` | 静态配件、带骨骼的伞架、包边、编线和流苏。主骨架位于 `Skeletal/Skeletons/SK_Umbrella_Skeleton` |
| `ChineseOilPaperUmbrella/Materials` 和 `Textures` | 油纸、竹木、饰件所用的材质与贴图 |
| `Demo` | 展示关卡、展台蓝图、序列、渲染预设，以及布景材质和网格体。单独使用油纸伞时可以不迁移此文件夹 |

启用 **Control Rig**。迁移时请将 `EUB_ParasolPreview` 和核心资产一起保留，完成后重新打开编辑器。Sequencer 生成镜头缩略图时，这个工具会同步暂停状态下的伞姿态。设计器使用 **Editor Utility Widgets**，渲染预设需要启用 **Movie Render Queue**。使用这套资产无需安装自定义引擎插件。

示例工程使用 Substrate、Lumen 和虚拟阴影贴图。如果目标工程的灯光或渲染设置不同，建议先在实际镜头的光照下观察伞面，再调整材质。

### 2.2 制作第一把伞

**第 1 步　放置伞 Actor。** 将 `ChineseOilPaperUmbrella/Blueprints/BP_SevenSeries` 拖入关卡，保持 Actor 的缩放为 `1, 1, 1`。选中它并打开 **Details（细节）** 面板。下图展示了接下来会用到的分组。

![新放置的 BP_SevenSeries 在细节面板中的起始设置与配件选项](/assets/img/photos/Jiangnan_Basics.png)
_新放置的伞默认采用柳枝款，配有 28 根伞骨，每隔一根伞骨挂一条流苏。_

**第 2 步　应用款式。** 在 **00 Start Here** 中将 **Collection** 设为 `DA_03_Dream`，单击 **Apply Collection**。伞面会变为紫藤图案，**Rib Set** 会变为 **24 Ribs**。这个按钮会将预设参数复制到当前 Actor，接下来就可以逐件更换配件了。

**第 3 步　检查轮廓。** 依次单击 **Fold（收伞）**、**Half Open（半开）** 和 **Open（完全撑开）**。对应的 **Open Amount（开合度）** 分别为 `0`、`0.5` 和 `1`。拖动数值可以检查任意中间姿态。这些按钮会关闭 **Use Board** 并预览姿态，不会添加关键帧。

**第 4 步　对比两种搭配。** 单击 **Store Look** 保存当前外观。将 **Handgrip** 改为 **Lacquer**，**Edging** 改为 **Pearl Garland**，**Fringe Density** 改为 **No Fringe**。单击 **Recall Look** 即可恢复之前的外观。保存关卡后，这份快照会随 Actor 一起保留。

> **Apply Collection** 会替换配件、伞面、染色、表面效果和组装比例，锁定的配件也会被替换。应用后，款式恢复为手动编辑，流苏切换到 Procedural 模式。重新应用预设前，建议先用 **Store Look** 保存当前外观。
{: .prompt-warning }

### 2.3 浏览两张展示关卡

打开 `Demo/Maps/L_Components`，可以逐一比较各类组件。为方便观察，部分小配件已放大展示。**07** 区展示五种编线，**08** 区从伞底展示三种伞架，**09** 区展示同一图案的四种纸面效果。

![L_Components 关卡中的九组伞面、配件、编线、伞架和材质样本](/assets/img/photos/Jiangnan_Components.jpg)
_可以先在这里挑选配件，再到组装好的伞上确认实际尺寸。_

打开 `Demo/Maps/L_Collections` 查看成品伞。要单独观察某一把伞，请先停止播放，在世界大纲视图（World Outliner）中展开 **01 Gallery**，选中一把伞并按 **F** 聚焦。要观看蓝图功能演示，请单击 **Play（运行）**，再单击游戏视口，让它接收键盘输入。

![L_Collections 关卡中依次排列的七个蓝图功能展台](/assets/img/photos/Jiangnan_Gallery.jpg)
_展厅在 Play 模式下通过蓝图运行，无需播放关卡序列。选择 Simulate（模拟）可以自由移动编辑器视角。_

| 快捷键（数字用键盘上排） | 演示内容 |
| --- | --- |
| **0** | 返回展厅总览 |
| **1** | **Open & Close（开合）** 演示伞面、包边和编线同步收放。左侧面板列出了第 5 节的关键帧练习 |
| **2** | **Spin & Tilt（旋转与倾斜）** 演示伞围绕握持点旋转和倾斜 |
| **3** | **Tassel Motion（流苏运动）** 用两把相同的伞并排对比，左侧为 Procedural，右侧为 Physics |
| **4** | **Paper Finish（纸面效果）** 展示 Wetness（湿润度）、Patina（旧化程度）、Ink Fade（墨色褪淡）和 Edge Wear（边缘磨损） |
| **5** | **Mix Parts（配件组合）** 锁定伞面和伞骨数量，每 3.25 秒执行一次 Next Design |
| **6** | **Seven Styles（七大系列）** 每 3.25 秒切换一次系列预设 |
| **7** | **Level of Detail（细节层级）** 从头播放 LOD 对比。按下并松开 **←** 或 **→**，可在四个固定档位和 Auto 之间逐档切换 |
| **Space（空格键）** | 暂停或继续镜头巡览。按数字键选定视角后，巡览会暂停 |

镜头在前六个展台各停留约 6.5 秒，在第七个展台停留 18 秒。暂停镜头巡览后，各展台的功能演示仍会继续运行。

想了解演示的实现方式，可以在世界大纲视图中展开 **04 Blueprint Gallery**。在 `Demo/Blueprints` 下，`BP_UmbrellaExhibit` 继承自 `BP_SevenSeries`，通过 **Station** 选择演示内容。`BP_ExhibitCamera` 负责控制镜头和按键。在自己的关卡中请使用父蓝图 `BP_SevenSeries`，以免展台逻辑自动改变你的搭配。

## 3. 组合一把油纸伞

### 3.1 选择系列预设

设计器的按钮使用简称。下表列出了各按钮在细节面板中对应的预设。最后一列只统计伞沿流苏，不含伞柄下方的挂坠。

| 系列预设 | 设计器按钮 | 伞面 | 伞骨数 | 流苏数 |
| --- | --- | --- | ---: | ---: |
| `DA_01_Jiangnan` 江南烟雨 | Willow | 柳枝油纸（Willow Oil） | 28 | 14 |
| `DA_02_Court` 宫廷华贵 | Court | 牡丹绢面（Peony Silk） | 36 | 18 |
| `DA_03_Dream` 仙侠清梦 | Dream | 紫藤透光（Wisteria Light） | 24 | 12 |
| `DA_04_Scholar` 文人雅士 | Mist | 烟岚油纸（Mist Oil） | 28 | 0 |
| `DA_05_Market` 民间市井 | Indigo | 靛蓝旧纸（Indigo Aged） | 24 | 0 |
| `DA_06_Wedding` 喜庆婚嫁 | Wedding | 婚庆绢面（Wedding Silk） | 36 | 36 |
| `DA_07_Night` 暗夜江湖 | Phoenix | 凤凰油纸（Phoenix Oil） | 28 | 0 |
| `DA_RainPatina` 紫藤雨韵 | 在 Collection 中选择 | 紫藤透光（Wisteria Light） | 24 | 12 |

| 宫廷华贵 · 牡丹 | 文人雅士 · 烟岚 | 民间市井 · 靛蓝 |
| :---: | :---: | :---: |
| ![红色牡丹与伞沿装饰](/assets/img/photos/Jiangnan_Court.jpg) | ![文人雅士款伞面上的水墨山水](/assets/img/photos/Jiangnan_Scholar.jpg) | ![从伞底看到的民间市井款伞骨排列](/assets/img/photos/Jiangnan_Market.jpg) |

### 3.2 更换配件

手动编辑时，将 **08 Base Styles → Variation** 保持为 `-1`。在 **01 Parts** 中先选择伞架，再挑选其他配件。

| 控件 | 可选款式与用途 |
| --- | --- |
| **Rib Set（伞架）** | 28 Ribs、24 Ribs、36 Ribs。伞骨数量也决定了伞面折痕和伞沿挂点的间距 |
| **Finial（伞顶）** | 伞面上方的顶饰。可选 Wood（木帽）、Lotus（莲瓣）、Pagoda（楼阁）、Dark Pearl（玄珠）、Gold Gourd（金葫芦）、Ruby（红宝） |
| **Handgrip（伞柄）** | Bamboo（原竹）、Fluted（雕棱）、Jade（玉柄）、Silk Wrap（绢缠）、Reed（芦苇）、Lacquer（漆柄） |
| **Edging（包边）** | Bare Edge（素边）、Brocade（织锦）、Petal（花瓣）、Damask（锦缎）、Pearl Garland（珠帘） |
| **Show Weave（显示编线）** 和 **Weave Style（编线款式）** | 控制伞下编线的显隐和款式。可选 Plain（单线）、Diamond（菱形）、Striped（彩线）、Dense（密织）、Tri-Color (28 Ribs)（三色编线） |
| **Fringe Density（流苏密度）** | No Fringe（无流苏）、Alternate Ribs（隔一根伞骨挂一条）、Every Rib（每根伞骨都挂）。以 28 骨为例，分别对应 0、14、28 个挂点 |
| **Tassel Style（流苏款式）** | Blossom（花穗）、Short（短穗）、Long（长穗）、Pearls（珠穗）、Twin（双层）。选择 Alternate Ribs 或 Every Rib 即可看到流苏 |
| **Show Pendant（显示挂坠）** 和 **Pendant Style（挂坠款式）** | 控制伞柄下方挂坠的显隐和款式。可选 Jade（玉佩）、Chinese Knot（中国结）、Coin（铜钱）、Sachet（香囊）、Gourd（葫芦）、Silk Tassel（丝穗） |
| **Span Scale（伞面宽度比例）** 和 **Height Scale（高度比例）** | 两项均可在 `0.85` 至 `1.15` 之间独立调节。**Reset Scale** 将两项恢复为 `1`，保留 Actor 本身的 Transform（变换） |

**试试三色编线。** 启用 **Show Weave** 并选择 **Tri-Color (28 Ribs)**，蓝图会自动选用 28 骨伞架。如果切换到 24 骨或 36 骨，编线会改为 **Dense**。随机组合时若想保留三色编线，请启用 **Lock Weave**。随机生成新款式时，编线只会从其余四种款式中选取。

![从下方观察透光伞面、伞骨和交叉编线](/assets/img/photos/Jiangnan_Lacing.jpg)
_从伞底可以看清编线。打开 LS_Umbrella 可观察三色编线随伞开合的效果。_

### 3.3 选择伞面、表面效果和颜色

**选择图案。** 在 **02 Paper and Finish** 中，从 `Materials/Paper` 为 **Paper Override（伞面材质覆盖）** 选择一个材质实例。20 款伞面各有 **Oil（油纸）**、**Light（透光）**、**Silk（绢面）** 和 **Aged（旧纸）** 四种效果，共 80 个材质实例。Amber 和 Rice 共用图案。Light 在不透明表面上模拟逆光透亮的效果。

要使用 **Base Pattern（基础图案）**，请在 **Paper Override** 的资产选择框中执行 **Clear（清除）**，然后选择 **Plum Blossom（梅花）**、**Bamboo Mist（竹影）** 或 **Amber（琥珀）**。再次指定 Paper Override 后，蓝图会优先使用该材质。

![细节面板中的四个表面效果滑杆与十个染色选项](/assets/img/photos/Jiangnan_Color.png)
_在 Actor 上调整表面效果和颜色，只会改变当前这把伞的外观。_

**还原「紫藤雨韵」的雨后旧化效果。** 应用 `DA_03_Dream`，保存当前外观，然后按下表调整四个滑杆。每项的范围都是 `0` 到 `1`，均可在 Sequencer 的 Actor 轨道上设置关键帧。也可以直接选择 `DA_RainPatina` 并单击 **Apply Collection**，加载调好的示例。

| 滑杆 | 紫藤雨韵 | 效果 |
| --- | ---: | --- |
| **Wetness（湿润度）** | 0.68 | 改变湿润纸面的光泽。水滴和降雨需要单独制作 |
| **Patina（旧化程度）** | 0.18 | 调整纸张陈旧泛色的程度 |
| **Ink Fade（墨色褪淡）** | 0.06 | 调整印花图案的褪色程度 |
| **Edge Wear（边缘磨损）** | 0.22 | 调整伞沿附近的磨损程度 |

**Clear Finish** 将四个滑杆归零，同时保留当前伞面和颜色。在 **03 Colors** 中可以分别调整 **Paper（伞面）**、**Ribs（伞骨）**、**Finial（伞顶）**、**Handle（伞柄）**、**Edging（包边）**、**Weave（编线）**、**Fringe（流苏）**、**Pendant（挂坠）**、**Metal（金属）** 和 **Jade（玉石）** 的染色。金属和玉石各有独立通道，调整含多种材质的配件时，记得同时检查这两项。

染色采用线性 RGB 乘法。白色保留原色，纯黑会停用染色乘数。若想得到接近黑色的效果，请使用略大于零的数值。**Reset Tints** 将十个染色通道全部恢复为白色，保留当前纸面效果。

### 3.4 使用自己的图案和材质

1. 将 `MI_Willow_Oil` 等伞面材质实例复制到自己的工程中。保留 `M_ArtisanPaper` 作为父材质，让蓝图能继续传入表面效果、染色和形变参数。
2. 在副本中勾选 **Artwork** 参数的覆盖选项，指定自己的纹理。将新材质赋给伞 Actor 的 **Paper Override**。先完全撑开伞检查图案方向，再收至半开，观察画面中哪些细节落在折痕上。
3. 在镜头实际使用的灯光下比较 **Roughness（粗糙度）**、**Backlight（背光）** 和 **Thickness（厚度）** 的效果。用 **PulpRelief**、**FibreContrast**、**PleatLift** 和 **OilSheen** 调整纸浆凹凸、纤维对比度、折痕起伏和油膜光泽。**Craft → Rib shade** 控制伞骨投在纸面上的阴影，默认值为 `0.49`。**MicroNormal** 和 **FibreMask** 提供细微的表面纹理。
4. 要定制配件材质，可以先从 `Materials/Fittings` 或 `Materials/Frame` 中复制对应实例。调整竹木时，沿着伞杆检查 **Grain（木纹）**、**MicroNormal（微表面法线）** 和 **Roughness**。在饰件材质中，用 **Silk filament** 和 **Craft → Silk sheen** 调整丝线高光，用 **Stone cloud** 调整玉石内部的云纹，用 **Metallic** 调整金属配件。**Silk sheen** 的默认值为 `0.42`。如果只想让新配件使用修改后的材质，请复制网格体，再把材质副本指定给对应的材质槽。

| 伞面与包边 | 挂坠与丝穗 |
| :---: | :---: |
| ![梅花图案、伞沿折痕和垂下的粉色流苏](/assets/img/photos/Jiangnan_Plum.jpg) | ![伞柄下方的玉珠和红色丝穗](/assets/img/photos/Jiangnan_Jade.jpg) |

随附图案主要面向角色打伞的镜头。部分图案来自 616 × 616 像素的原图裁片。拍摄极近特写前，请先用最终机位检查画面。如果整个画面只取伞面的一小部分，建议换用自己准备的更高分辨率图案。

## 4. 随机组合与保存款式

### 4.1 保留喜欢的配件

**04 Randomize** 中的 **Design Seed（设计种子）** 初始值为 `42`，默认只勾选 **Lock Paper（锁定伞面）**。单击 **Next Design** 会将种子值加一，重新组合未锁定的配件。**Replay Seed** 则使用输入框中的当前种子值。要复现同一套搭配，需要保持相同的锁定选项、已锁定配件的取值、颜色和表面效果。

![设计种子、重放种子、生成下一款和八个锁定选项](/assets/img/photos/Jiangnan_Locks.png)
_默认只锁定伞面，方便你在同一幅图案下尝试不同的伞架和配件。_

**只换伞柄。** 勾选 **Lock Paper**、**Lock Ribs**、**Lock Finial**、**Lock Edging**、**Lock Weave**、**Lock Fringe** 和 **Lock Pendant**，只让 **Lock Handle** 保持未勾选。单击几次 **Next Design** 观察伞柄的变化。随机组合有可能连续两次选中同一款伞柄。

**布置一组风格统一的背景伞。** 应用一个系列预设，锁定伞面和伞架，再复制 Actor。为每个副本输入不同的种子值并单击 **Replay Seed**。然后分别使用 **06 Wind → Randomize Phase**，让各把伞的流苏错开摆动。

**恢复之前的款式。** 每个 Actor 可以保留一份外观快照，再次单击 **Store Look** 会覆盖上一次的快照。快照记录配件及其显隐、伞面、染色、表面效果、组装比例、Variation、种子和 Silk Mode。单击 **Recall Look** 即可恢复这些设置。锁定选项、动画关键帧、当前物理模拟状态和 LOD 档位均单独管理。使用 **08 Base Styles → Reset Design** 可恢复柳枝款、Procedural 模式、初始锁定选项和种子 42。

### 4.2 在油纸伞设计器中保存可复用的预设

组装油纸伞所需的核心控件都在细节面板中。需要按图案浏览系列，或将当前款式保存给其他 Actor 使用时，可以打开 `Editor/EUW_UmbrellaDesigner`。

1. 在内容浏览器中右键单击 `EUW_UmbrellaDesigner`，选择 **Run Editor Utility Widget**，将设计器停靠在关卡视口旁边。
2. 选中一把 `BP_SevenSeries`，单击 **Edit selected umbrella**，核对目标名称。每次切换要编辑的伞时，都需要重新执行这一步。**New at origin** 会在世界坐标原点创建一把新伞。
3. 单击带图案的系列按钮，或在 **Parts** 中选择 **Collection**，再单击 **Apply collection**。改动会立即显示在关卡视口中。
4. 在 **Parts** 中调整配件、伞面和比例，在 **Locks** 中设置八组锁定选项，在 **Finish** 中调整颜色和做旧效果，在 **Motion** 中设置姿态、风和流苏。**Replay seed** 和 **Next seed** 使用当前 Actor 的随机组合设置。**Store look** 和 **Recall look** 读写该 Actor 的外观快照。
5. 用英文字母、数字和下划线输入一个未使用的名称，例如 `WisteriaJade_01`。单击 **Save new preset**，即可在 `Presets/Custom/DA_WisteriaJade_01` 找到新预设。若已存在同名资产，请换一个名称。
6. 选中另一把伞，在 **Collection** 中选择刚保存的预设，单击 **Apply Collection**。确认效果后保存关卡。

![油纸伞设计器中的系列图案按钮、配件下拉菜单、选项卡和保存预设按钮](/assets/img/photos/Jiangnan_Designer.png)
_这个示例保留了仙侠清梦款的紫藤伞面，并换用 28 骨伞架来搭配三色编线。_

新预设会保存款式、表面效果、组装比例和三项运动参数。如果想保留目标伞原有的 **Wind Influence（风力影响）**、**Physics Weight（物理权重）** 和 **Swing Limit（摆角上限，变量名为 `SwingDegrees`）**，请打开新预设并取消勾选 **Apply Tassel Motion**。随附的八个预设默认都关闭了这个选项。应用系列预设后，再为目标伞选择 Silk Mode。随机组合设置和关键帧仍保留在原来的 Actor 或镜头中。

**Fold**、**Half open**、**Open** 和 **Reset pose** 都会关闭 **Use Board**。继续用控制板制作动画前，记得重新启用它。设计器顶部的 **Reset** 按钮用于重置款式。

### 4.3 从其他蓝图控制油纸伞

先保存对场景中已有或运行时生成的 `BP_SevenSeries` 的引用。要在运行时控制开合，请关闭 **Use Board**，创建一个 Timeline（时间轴），添加一条从 `0` 变化到 `1` 的浮点曲线。将曲线输出接到 **Set Open Amount** 的数值输入，再从 **Update** 执行引脚依次连接 **Set Open Amount → Refresh Pose**，两者的目标都设为这把伞。正向播放时间轴即可开伞，反向播放即可收伞。调整关键帧时间或播放速率就能改变开合速度。

要切换款式，先设置 **Collection**，再调用 **Apply Collection**。要用种子生成搭配，先设置锁定选项和 **Design Seed**，再调用 **Replay Seed**（`RollDesign`）或 **Next Design**。直接修改多个属性时，在最后一次修改后调用一次 **Refresh Pose** 即可。`BP_UmbrellaExhibit` 中可以看到修改开合度、切换系列和更换配件的示例。

**使用早期基础款式。** 在 **08 Base Styles** 中展开 **Advanced**，为 **Style Preset** 选择一个 `PDA_UmbrellaStyle` 资产，再单击 **Apply Style**，即可沿用早期的 28 骨款式设置。**Variation** 的 `0–143` 对应不同的基础伞面、伞顶、伞柄、编线、挂坠显隐和流苏密度组合。要逐项手动选择，请将它改回 `-1`。**Paper Override** 仍然优先于基础伞面。

早期的蓝图函数 `ShuffleAll`、`ShuffleCurated` 和 `ShuffleParts` 分别用于随机选择基础组合、从 12 款精选组合中随机选择，以及随机更换单项配件。这些函数会忽略锁定选项。要在随机组合时保留锁定的配件，请使用 **Next Design**。

## 5. 制作油纸伞动画

### 5.1 将伞柄附着到角色手部

伞 Actor 的旋转中心位于握持点，局部 **+Z** 轴沿伞杆向上。选择角色骨骼网格体上的手部插槽（Socket），将**整把伞的 Actor** 附着到这个插槽上。在蓝图中使用 **Attach Actor To Component**，将角色的骨骼网格体组件设为 **Parent**，在 **Socket Name** 中填入插槽名称。让位置和旋转对齐插槽，保持伞的缩放为 1，再调整相对旋转，使伞柄贴合掌心。

在 Sequencer 中，可以用 **Attach** 轨道制作递伞、接伞的动作，或在 Actor 的 **Transform** 轨道上设置关键帧，控制整把伞在场景中的移动。用 **Grip Slide**、**Spin** 和 **Tilt** 调整伞相对手部的滑动、旋转和倾斜。分别在收伞和撑伞状态下检查手指、肩膀和头部是否与伞穿插。角色、手部插槽、IK 和角色动画需要在你的工程中准备。

### 5.2 为姿态选择一个控制来源

| 想要的效果 | Use Board | 操作位置 |
| --- | --- | --- |
| 用一条曲线控制开伞 | 关闭 | 将 `BP_SevenSeries` 添加到 Sequencer。在 Actor 轨道上添加 **Open Amount**，设置从 `0` 到 `1` 的关键帧 |
| 控制整把伞的完整动作 | 开启 | 添加 Actor 的 **Control Rig** 轨道，在 `CR_Parasol` 上为 **Open** 和其他控件设置关键帧 |
| 放置静态道具伞 | 关闭 | 直接使用姿态按钮或在细节面板中调整，无需创建序列 |

开启 **Use Board** 后，控制绑定会接管对应的 15 项姿态输入。请移除或静音 Actor 上同时控制这些参数的曲线。表面效果和 Actor 的世界变换仍可单独制作动画。

### 5.3 用 49 帧完成一次开伞和收伞

![第一个蓝图展台上的紫藤伞在控制板操作指引旁反复开合](/assets/img/gifs/Jiangnan_Opening.gif)
_第 01 台展示了开合动作。设置下面的关键帧前，请先退出 Play 模式。每个镜头都可以采用不同的开伞速度。_

**第 1 步　绑定 Actor。** 在关卡中放置一把新的 `BP_SevenSeries`，启用 **00 Start Here → Use Board** 并保存关卡。新建一个 **24 fps** 的 Level Sequence（关卡序列）。将起始帧设为 `0`，结束边界设为 `49`。播放范围不包含结束边界本身，这样第 48 帧就能完整播放。将伞从世界大纲视图拖入 Sequencer。

**第 2 步　添加现有的控制绑定。** 在伞 Actor 所在行单击 **+ Track → Add Control Rig Track**。UE 会自动找到 **Board** 组件。展开 `CR_Parasol`，选中 **Open**。如果又在 **Frame** 网格体上添加一套控制绑定，两套动画就会同时驱动伞架。

**第 3 步　设置三个关键帧。** 将播放头依次移到下表中的各帧。直接输入数值，或沿控制板的局部 **Z** 轴拖动滑杆。每次调整后，单击 **Open** 旁边的菱形按钮添加关键帧。

| 帧 | 时间 | Open | 预期姿态 |
| ---: | ---: | ---: | --- |
| 0 | 0 秒 | 0 | 完全收拢 |
| 24 | 1 秒 | 1 | 完全撑开 |
| 48 | 2 秒 | 0 | 再次收拢 |

将播放头拖到第 12 帧和第 36 帧。在新序列的默认插值下，这两帧的开合度都应为 `0.5`。把中间的关键帧移到第 12 帧，就能让开伞更快、收伞更慢。要让伞撑开后停留片刻，可以将中间的关键帧留在第 24 帧，再在第 36 帧加一个 **Open** 仍为 `1` 的关键帧。调整曲线切线，可以让动作停得更柔和。

> 新建的 Board 轨道可以独立工作，无需添加重复触发事件（Event Repeater）或 **Wind Time** 轨道。复制随附的动画示例时，请保留原有轨道，以维持原先设计的动作节奏。
{: .prompt-info }

<details markdown="1">
<summary>用编辑器脚本添加 Board 轨道（可选）</summary>

如果习惯使用脚本，可以将以下代码保存为 `BindUmbrella.py`。启用 **Python Editor Script Plugin** 和 **Sequencer Scripting**，单独打开新建的序列，只选中一把尚未绑定且已开启 **Use Board** 的 `BP_SevenSeries`。执行 **Execute Python Script** 并选择该文件。运行脚本后，可以跳过第 1 步中拖入 Actor 的操作和第 2 步添加轨道的操作。接下来仍需手动添加三个关键帧，检查后保存。

```python
"""Optional UE editor shortcut for a new umbrella shot. Changes stay unsaved."""
import unreal as ue


def bind_jiangnan_umbrella():
    editor = ue.LevelSequenceEditorBlueprintLibrary
    seq = editor.get_current_level_sequence()
    selection = ue.get_editor_subsystem(ue.EditorActorSubsystem).get_selected_level_actors()
    if not seq or len(selection) != 1:
        raise RuntimeError("Open a Level Sequence and select one umbrella in the World Outliner.")
    actor = selection[0]
    if actor.get_class().get_name() != "BP_SevenSeries_C":
        raise RuntimeError("Choose BP_SevenSeries.")
    if editor.get_focused_level_sequence() != seq:
        raise RuntimeError("Open the shot by itself before binding.")
    if not actor.get_editor_property("UseBoard"):
        raise RuntimeError("Enable Use Board on the selected umbrella first.")
    subsystem = ue.get_editor_subsystem(ue.LevelSequenceEditorSubsystem)
    if any(actor in subsystem.get_bound_objects_for_binding(b) for b in seq.get_bindings()):
        raise RuntimeError("This actor already has a binding. Use a new umbrella or edit the existing tracks.")
    start, end = seq.get_playback_start(), seq.get_playback_end()
    if end <= start:
        raise RuntimeError("Set a non-empty playback range.")
    world = ue.get_editor_subsystem(ue.UnrealEditorSubsystem).get_editor_world()
    with ue.ScopedEditorTransaction("Bind Jiangnan umbrella controls"):
        binding = seq.add_possessable(actor)
        rigs = ue.ControlRigSequencerLibrary.find_or_create_control_rig_component_track(world, seq, binding)
        if not rigs:
            raise RuntimeError("No Board component found. Undo the binding and check the actor.")
        editor.refresh_current_level_sequence()
    ue.log("Bound the umbrella Control Rig component for " + actor.get_actor_label())


bind_jiangnan_umbrella()
```

</details>

### 5.4 查找全部 15 个控制通道

沿控制板的局部 **X** 轴，从左到右查看每一排滑杆。关闭 **Use Board** 后，可以根据表中的细节面板名称找到对应属性。

| 位置 | 控制通道 | 细节面板属性 | 范围与作用 |
| --- | --- | --- | --- |
| 下排 | **Open** | Open Amount | `0–1`，从完全收拢到完全撑开。控制绑定会为伞面、包边和编线计算 16 个折叠权重 |
| 下排 | **Slide** | Grip Slide (cm) | `−2.5–15` 厘米。为零时，旋转中心位于伞柄中央。正值会让伞面下移，靠近手部 |
| 下排 | **Breeze** | Wind Strength | `0–1`，控制基础风力 |
| 下排 | **Trim** | Fringe Length | `0.65–1`，控制流苏长度比例。流苏碰到肩膀时，可以试试 `0.85` |
| 下排 | **Lag** | Rim Lag (deg) | `±12°`，控制流苏沿伞面径向的倾角。伞骨运动时给一个短暂偏角，再让它回到零 |
| 中排 | **Spin** | Spin (deg) | `±720°`，绕伞杆自转。依次设置 `0 → 360 → 720` 的关键帧可以保留完整的两圈旋转 |
| 中排 | **TiltX** | Tilt X (deg) | `±70°`，围绕握持点横滚 |
| 中排 | **TiltY** | Tilt Y (deg) | `±70°`，围绕握持点俯仰 |
| 中排 | **Flex** | Paper Flex | `−1–1`，控制相邻伞骨之间的纸面弯曲 |
| 中排 | **Rebound** | Paper Rebound | `−1–1`，手动设置关键帧表现回弹。Flex 与 Rebound 叠加后的数值会被限制在允许范围内 |
| 上排 | **Bearing** | Direction (deg) | `±360°`，控制世界空间中的风向。`0°` 指向 +X，`90°` 指向 +Y |
| 上排 | **Gust** | Gust | `−1–1`，在基础风力上叠加短暂的减弱或增强 |
| 上排 | **Swing** | Fringe Swing (deg) | `±20°`，直接控制伞沿流苏的摆角 |
| 上排 | **Charm** | Pendant Swing (deg) | `±35°`，直接控制伞柄下方挂坠的摆角 |
| 上排 | **Secondary** | Secondary Motion | `0–1`，调整程序风摆的幅度和纸面形变强度。手动指定的摆角仍然生效 |

**试着让伞撑开后轻轻回弹。** 假设第 24 帧完全撑开，可以在第 22、25、30 帧分别将 **Rebound** 设为 `0`、`0.18`、`0` 并添加关键帧。第 24 帧给 **Lag** 一个小偏角，几帧后让它回到零。从侧面观察伞沿，再根据镜头节奏调整这些示例关键帧。

![细节面板中的手动姿态、风力和程序化流苏设置](/assets/img/photos/Jiangnan_Pose.png)
_关闭 Use Board 后，可以在 00 Start Here、05 Pose、06 Wind 和 07 Tassels 中找到对应的控件。_

**Reset Motion** 会切回手动控制，重置握持偏移、旋转、倾斜、伞面运动、风力和流苏姿态，同时保留当前开合度。在 **09 Rig Utilities** 中，**Read Board** 会将控制板当前 15 个通道的数值读入 Actor，覆盖手动姿态。通过外部操作修改参数后，**Refresh Pose** 可重新应用当前款式和姿态。这两个按钮都不会记录关键帧。

### 5.5 从烘焙动画中还原控制通道

**Forward Solve（正向解算）** 根据控制通道的数值驱动伞架和折叠曲线。**Backward Solve（反向解算）** 可以从兼容的伞架动画中还原可编辑的控制通道。

1. 在副本上操作，保留原始序列。导出伞架动画时，启用 **Transforms（变换）**、**Morph Targets（变形目标）** 和 **Attribute Curves（属性曲线）**。
2. 在单独的测试序列中，放入与原伞骨数相符的独立伞架。可从 `Meshes/Skeletal/Frames` 中选择 `SK_Frame24`、`SK_Frame28` 或 `SK_Frame36`。将导出的动画添加到伞架的骨骼网格体绑定上。
3. 右键单击骨骼网格体绑定，选择 **Bake To Control Rig**，再选择 `CR_Parasol`。第一次烘焙时请关闭 **Reduce Keys（精简关键帧）**。
4. 精简关键帧之前，先与原动画对比开合度、整圈旋转和次级运动通道。导出和回烘过程中要保留以 `JN_` 和 `OPU_Bake_` 开头的曲线，包括 `OPU_BakeScale`。

仅靠骨骼变换无法还原完整的旋转圈数和次级运动设置。Actor 的附着关系、世界变换以及物理模拟结果也要另行保留。日常制作动画时，直接使用整伞 Actor 的 Board 轨道即可。

## 6. 风与流苏运动

### 6.1 控制风力和风向

可以先将 **Wind Strength（风力）** 设为 `0.35`，**Swing Limit（摆角上限）** 设为 `9°`，**Secondary Motion（次级运动）** 设为 `1`。用 **Direction** 指定风向，再为 **Gust** 设置关键帧。**Swing Limit (deg)** 的范围是 `0` 到 `16` 度，用于限制伞沿流苏的程序摆角。伞柄挂坠的摆动幅度会更小。

| 06 Wind 中的控件 | 使用场景 |
| --- | --- |
| **Wind Time (s)** = `-1` | 播放时根据实时风力、开合惯性和旋转拖曳效果计算摆动 |
| **Wind Time (s)** ≥ `0` | 以秒为单位控制风的相位。在 24 fps 下，将第 0 帧设为 `0`、第 24 帧设为 `1`，使用线性插值即可让风的时间前进一秒。保持数值不变即可固定风的相位 |
| **Phase (deg)** | 偏移当前这把伞的风摆周期。**Randomize Phase** 会随机选取新的相位偏移，保留原来的款式 |

如果需要让程序化风摆在多次播放时保持一致，可以给 Wind Time 打关键帧来精确控制相位，再用 **Lag**、**Swing** 和 **Charm** 补充局部动作。采用物理模拟时，即使设置了 Wind Time，跳帧也无法保证每次都得到相同的模拟结果。

### 6.2 对比 Procedural 和 Physics

![上排两把 28 骨伞同步转动，下排放大伞沿，左侧为 Procedural 程序风摆，右侧为 Physics 物理模拟](/assets/img/gifs/Jiangnan_Tassels.gif)
_两把伞的风力、倾斜和旋转输入相同。伞柄转向时，观察右下方的流苏。它们会沿原方向继续摆动一小段，再各自回摆，停下来的时间略有不同。_

**在第 3 展台试一试。** 打开 `L_Collections`，按 **Play**，单击游戏视口，再按数字键 **3**。两把伞均为 28 骨，各挂 14 条花形流苏和一枚玉佩。动图下排是同一帧的伞沿放大画面。[从 YouTube 视频的 00:48 开始看对比](https://youtu.be/cUtIBWb8ejA?t=48)。

**Procedural（程序风摆）** 适用于七大系列。正放、倒放或拖动时间轴时，流苏都会跟随当前开合度。需要反复调整节奏，或要求多次拍摄时动作一致，可以选这个模式。直接为控件打关键帧即可，无需开伞动画片段。

**Physics（物理模拟）** 在 Play 或 Simulate 时响应重力、风力和伞的运动。每条流苏的质量和阻尼略有差异，回摆节奏也会有所不同。可以复制一把伞，在副本上按以下步骤试用。

1. 单击 **Store Look**。在 **07 Tassels** 中单击 **Set Up 28-Rib Physics**，蓝图会选择 **28 Ribs**、**Alternate Ribs**、**Blossom** 和 **Physics**，并显示 **Jade** 玉佩。原有伞面、染色和姿态都会保留。
2. 先将 Actor 的缩放保持为 1，**Span Scale** 和 **Height Scale** 也都设为 `1`。选择 **Alternate Ribs** 可挂 14 条流苏，选择 **Every Rib** 可挂 28 条。需要模拟的流苏和挂坠请保持为 **Blossom** 和 **Jade**。
3. **关风测试惯性。** 完全撑开伞，将 **Physics Weight** 设为 `1`，**Wind Influence** 和 **Wind Strength** 都设为 `0`。在 Play 或 Simulate 中，以 24 fps 为例，用约 9 帧将整把伞横移 12 厘米，然后停住。伞柄停住后，穗尖应继续向前摆动，再向回摆。如果使用蓝图节点 **Set Actor Location**，连续移动时请关闭 **Teleport**。
4. **调整镜头效果。** 可以先把 **Wind Strength** 调回 `0.35`，将 **Wind Influence** 设为 `1`。**Wind Influence** 控制风对丝穗和玉佩的影响。**Physics Weight** 控制物理模拟的混合权重。想让动作柔和一些，可以降低权重，设为 `0` 时完全使用动画姿态。

![Physics 模式下的物理权重、风力影响和重置流苏按钮](/assets/img/photos/Jiangnan_Dynamic.png)
_选择 Physics 后会显示两项模拟参数。展台上的红伞采用 28 骨，随附的 Wedding 预设仍保留原有的 36 骨款式。_

**快速开合、跳帧与切镜。** 挂点实时跟随伞的开合度。收伞时，蓝图会随伞缘收拢减小摆幅。开合度或旋转突然变化时，蓝图会暂时降低模拟权重，清除残余惯性。伞完全撑开且姿态稳定后，可预留约四分之一秒让物理效果恢复。瞬移后调用 **Reset Silk**，录制前先预播一小段。正常移动时请保留惯性，避免每帧重置。

**减少穿插。** 装有镶边时，蓝图会自动调整上端挂绳的长度，给花饰留出空间。四级 LOD 都支持 `RimThread` 形态目标，无需手动打帧。请结合实际镜头检查伞沿、头发和袖口。角色服装的碰撞需要在角色侧设置。出现穿插时，可以缩短 **Fringe Length**、减小风力或降低 **Physics Weight**。

**迁移依赖。** 蓝图按需创建 `ABP_Tassels14` 或 `ABP_Tassels28`，以及 `ABP_JadeDrop` 的动画实例，并在不再需要时释放。迁移时请保留 `Meshes/Skeletal/Tassels` 下网格体对应的骨架和物理资产。模拟结果会受时间步长影响。需要精确到帧地调整节奏时，可切换到 **Procedural**，手动给摆角设置关键帧。

## 7. 选择细节层级与渲染镜头

### 7.1 设置 LOD

选中 `BP_SevenSeries`，打开 **10 Rendering → LOD Mode**。新放置的伞默认使用 **Force LOD0**。这个设置同时作用于伞架和已装配的配件。在运行时通过蓝图切换档位，请先设置 **LOD Mode**，再调用 **Refresh Pose**。

![基础款式、控制绑定工具和默认设为 Force LOD0 的 LOD 下拉菜单](/assets/img/photos/Jiangnan_Levels.png)
_在 Actor 的细节面板中可以设置整把伞的 LOD。网格体编辑器中的 LOD 选择器用于单独预览一个网格体。_

| 模式 | 建议用途 |
| --- | --- |
| **Force LOD0** | 主角打伞的镜头，或能看清伞下编线的镜头 |
| **Force LOD1** | 中景，适合在运镜过程中保持统一的细节层级 |
| **Force LOD2** | 同时出现多把伞的较远景别 |
| **Force LOD3** | 远处主要看轮廓的伞。注意检查简化后的流苏、珠饰和编线 |
| **Auto** | 移动镜头或人群场景。各网格体根据自身在屏幕上所占的大小独立选择细节层级 |

整套伞的 31 个骨骼网格体和 23 个静态配件都有四级 LOD。另有 9 个布景网格体只有 LOD0。主伞架的屏幕尺寸切换阈值约为 `0.36`、`0.135` 和 `0.055`。镜头焦距、观察角度、缩放和各部件的包围盒都会影响切换时机。

**在实际场景中比较各档效果。** 在展厅中按 **7**，镜头会以相同机位依次展示四个固定档位，每档停留 2.75 秒。随后切换到 Auto，镜头用 7 秒完成一次拉远和推近。按下再松开左、右方向键可以手动逐档切换。按 **7** 可重新播放。

![第 7 台展示江南烟雨款在 LOD1 下的 25,393 个三角面](/assets/img/photos/Jiangnan_LOD.jpg)
_四个固定档位的面数对应展台上挂有 14 条流苏的江南烟雨款。在 Auto 模式下，面板显示主伞架的预测 LOD，其他配件可能处于不同档位。_

### 7.2 比较整伞三角面数

下表统计各预设完全撑开时的可见配件和所有重复的流苏实例，假定整把伞的各个部件都使用同一档 LOD。例如，单独的 `SK_Frame28` 在 LOD0 下有 26,328 个三角面，组装完整的江南烟雨款则有 41,072 个。

| 系列 | LOD0 | LOD1 | LOD2 | LOD3 |
| --- | ---: | ---: | ---: | ---: |
| 江南烟雨（Jiangnan） | 41,072 | 25,393 | 14,148 | 4,097 |
| 宫廷华贵（Court） | 64,528 | 39,876 | 19,256 | 5,760 |
| 仙侠清梦（Dream） | 34,412 | 21,278 | 10,202 | 3,825 |
| 文人雅士（Scholar） | 29,360 | 18,180 | 8,756 | 3,270 |
| 民间市井（Market） | 30,776 | 19,057 | 9,134 | 3,436 |
| 喜庆婚嫁（Wedding） | 65,656 | 40,526 | 19,452 | 5,454 |
| 暗夜江湖（Night） | 37,536 | 23,209 | 11,275 | 4,149 |

更换配件后，整伞面数会随之改变。如果场景中有大量油纸伞，建议分别评估材质、蓝图更新和流苏模拟的性能开销。示例布景的地面设有简单碰撞。游戏所需的道具碰撞和交互逻辑需要在自己的工程中添加。

### 7.3 播放示例序列

打开 **L_Collections** 并退出 Play 模式。从 `Demo/Sequences` 中一次打开一个序列，将视口锁定到 **Camera Cuts（镜头切换）**，从第 0 帧开始播放。三个序列均使用 **24 fps**。修改关键帧前，建议先复制序列。

| 关卡序列 | 重点观察内容 | 帧数与时长 | 渲染预设 |
| --- | --- | ---: | --- |
| `LS_Umbrella` | 使用三色编线的开合演示 | 240 帧 · 10 秒 | `MRQ_Umbrella` |
| `LS_ArtDirection` | 使用控制板全部 15 个通道的动画示例 | 192 帧 · 8 秒 | `MRQ_ArtDirection` |
| `LS_SevenFilms` | 七大系列的展示镜头，每款 72 帧 | 504 帧 · 21 秒 | `MRQ_SevenFilms` |

想快速对比各款外观，可以在 `LS_SevenFilms` 中跳到每个展示镜头的中间帧。第 **36**、**108**、**180**、**252**、**324**、**396** 和 **468** 帧依次对应江南烟雨、宫廷华贵、仙侠清梦、文人雅士、民间市井、喜庆婚嫁和暗夜江湖。

### 7.4 使用 Movie Render Queue 渲染

1. 打开 **Movie Render Queue（影片渲染队列）**，添加要渲染的关卡序列。渲染示例镜头时，确认任务使用的关卡为 `L_Collections`。
2. 从 `Demo/RenderPresets` 加载对应的预设。设置输出文件夹，检查镜头切换和帧范围。
3. 随附的三个预设都为主角镜头启用了 **Game Overrides → Use LODZero**。如果要按 **Auto** 或手动指定的低细节档位输出，请先复制渲染预设，在副本中关闭 **Use LODZero**，再将该副本指定给渲染任务。
4. 先试渲染一小段，包含首帧和有明显动作的片段。使用物理流苏时，请为模拟预留预热时间，并检查每次切镜后的首个可见帧。

## 8. 常见问题排查

- **修改了 Collection，伞的外观却没变。** 请单击 **Apply Collection**。如果姿态或款式在 Play 时又变回去了，请停止展厅演示，在自己的关卡里编辑 `BP_SevenSeries`。
- **下拉菜单自动恢复，或基础伞面图案不显示。** 将 **Variation** 设为 `-1`。要显示 **Base Pattern**，请清除 **Paper Override**。三色编线始终使用 28 骨伞架。
- **设计器还在编辑上一把伞。** 选中新伞，再次单击 **Edit selected umbrella**，核对系列按钮上方的目标名称。
- **控制板在动，伞却不动。** 使用姿态快捷按钮后，请重新启用 **Use Board**。确认控制绑定轨道使用的是伞 Actor 自带的 Board 组件。移除同时控制开合度的 **Open Amount** 关键帧，并检查播放范围。
- **暂停时的预览与播放时不一致。** 检查 `EUB_ParasolPreview` 是否随核心文件夹一起迁移。重新打开编辑器，只打开要检查的序列，从第 0 帧开始拖动时间轴。可用 **Read Board** 读取当前姿态，或在脚本修改属性后调用 **Refresh Pose**。
- **流苏几乎不动。** 确认已选择 **28 Ribs**、**Blossom**、**Jade** 和 **Silk Mode → Physics**，并将流苏密度设为 **Alternate Ribs** 或 **Every Rib**。按第 6.2 节关风测试。如果穗尖和伞柄同时停住，请检查是否每帧都在瞬移或调用 **Reset Silk**。时间轴跳帧后，先连续播放一小段再观察摆幅。
- **烘焙后自转少了一整圈。** 检查导出的动画是否保留了属性曲线和烘焙缩放值。精简关键帧前，先与原始的连续 Spin 角度关键帧对比。
- **最终渲染始终使用最高细节。** 同时检查伞 Actor 上的 **LOD Mode** 和渲染任务中的 **Use LODZero** 覆盖选项。用该任务试渲染一帧，确认实际效果。
