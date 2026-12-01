---
name: ppt-motion-recipes
description: 制作、拆解或复用可编辑的 PowerPoint 进阶动效。适用于根据教学视频或现有 PPT 还原镂空、划光、轮播、卷轴、折扇、翻书、目录展开等单页动画和跨页转场。包含感觉鹿PPT教程的时间点、原生实现步骤和可编辑样例。
---

# PowerPoint 进阶动效

## 默认播放方式

**页内动画默认自动播放。** 在新演示稿里，将每组的第一个动作设为「与上一动画同时」，让它随页面进入而启动。组内的同步、延迟、先后次序和循环次数按配方保留。新建讲演稿默认由演示者单击翻页，跨页转场随翻页开始。用户指定点击启动或定时换页时，按其要求设置。

本技能的 23 个独立样例保留自动换页计时，便于在桌面 PowerPoint 里从头看完一组。按《潮汐档案》的演示页码查找效果，可打开[动效与页码对照表](README.md#动效与页码对照)。

先确定画面中哪些对象固定、哪些在动、运动在哪个时刻结束。把页内对象动画、目标页的转场时长、每页停留时间分别记录。修改用户的演示稿时，先定位目标页及它的前后页，保留相关对象名、既有动画顺序和用户指定的换片方式。给已有动画的对象追加效果时，用功能区的「添加动画」，并对照动画窗格核对追加前后的顺序和触发。

## 单页动画

| 画面行为 | PowerPoint 实现 | 可编辑样例 |
| --- | --- | --- |
| 窗口固定，窗内景物缓慢放大 | 剪除蒙版覆盖底图，给底层对象添加放大/缩小 | [三角窗内缩放](assets/triangle-window.pptx) |
| 窗口和边框固定，内部画面横向滑动 | 联合出四叶形，剪除开窗，给底层对象添加直线动作路径 | [四叶窗内平移](assets/quatrefoil-pan.pptx) |
| 多张照片持续经过固定框，最后停在末图 | 等高等缝排成一条带，整组走一次向左的直线路径 | [横移照片带](assets/curved-photo-strip.pptx) |
| 章节数字和半透明色板一起移入，底图固定 | 将数字与矩形拆分，保留字形和色板，带文案整组飞入 | [数字拆分飞入](assets/chapter-number-fly-in.pptx) |
| 章节数字透出底图，色板的一侧渐隐 | 从矩形剪掉字形，对剩余色板设同色渐变，带文案整组飞入 | [渐变数字剪孔](assets/gradient-chapter-fly-in.pptx) |
| 上下黑边合成宽银幕，片尾标题渐显 | 对向飞入的矩形配合延迟淡入文字 | [电影黑边与标题淡入](assets/cinematic-letterbox-fade.pptx) |
| 大字跨过曲线，一半实色、一半透出移动底图 | 曲面与大字用合并形状的「组合」，底图缩放 | [曲边反相字窗](assets/inverse-letter-window.pptx) |
| 一道光划过斜缝，暗色遮罩延后分开 | 光线和两块遮罩用三条错时直线路径 | [斜向划光揭幕](assets/diagonal-light-split.pptx) |
| 镂空窗旋转、迅速放大退出，标题随后升起 | 叠加陀螺旋、放大/缩小、退出淡化和文字浮入 | [旋转窗扩张揭幕](assets/spin-aperture-opening.pptx) |
| 上下两排照片往相反方向经过窗口 | 两条胶片组同步走反向的直线路径 | [双排胶片反向横移](assets/dual-direction-film-strips.pptx) |
| 照片带连续通过窗口，回到起点也没有跳变 | 复制等距序列，按一整周期匀速移动并重复 | [照片带无缝循环](assets/periodic-photo-strip.pptx) |
| 多张卡片从同一中心向各自的放射位置接力 | 分别设置基本缩放的起点和错开的重复计时 | [径向照片错时循环](assets/radial-zoom-cards.pptx) |

[镂空窗口](references/recipes.md) · [横移照片带](references/gallery-and-reveals.md) · [章节数字](references/chapter-entrances.md) · [片尾、反相字窗与划光](references/cinematic-animations.md) · [旋转窗](references/ring-gallery-and-opening.md) · [双排和循环图片](references/synchronized-loops.md)

## 转场

| 画面行为 | PowerPoint 实现 | 可编辑样例 |
| --- | --- | --- |
| 上下半字从两侧拼成标题，随后两块蒙版退场 | 两块独立文字蒙版，复制三页，目标页使用按对象平滑 | [双片文字蒙版开场](assets/split-title-reveal.pptx) |
| 曲线接缝打开，主体跨出一边并被另一边挡住 | 两片互补自由形状夹住主体，复制两页，用平滑分开 | [波浪开缝](assets/wave-edge-reveal.pptx) |
| 黑白背景不动，彩色斜片与文字从两侧到位 | 同图灰彩两层，彩色层相交裁切，复制两页做平滑 | [黑白底上的彩色斜片](assets/color-slice-reveal.pptx) |
| 左右轴合拢，随后带着纸面向两侧展开 | 纸面横向伸展与两根轴分别做按对象平滑 | [卷轴展开](assets/scroll-unroll.pptx) |
| 扇瓣从同一根轴上逐片分开 | 复制两页，对应扇瓣同轴异角，用按对象平滑 | [同轴折扇展开](assets/fan-unfold.pptx) |
| 跨页画册像实体书一样翻页 | 固定版心和书缝，目标页用原生「页面卷曲」 | [仿书页面卷曲](assets/book-page-curl.pptx) |
| 有切缝的同心圆环旋转、放大，再排成目录 | 圆环用幻灯片背景填充，复制状态并按对象平滑 | [分段圆环封面转目录](assets/segmented-rings-morph.pptx) |
| 边栏缩略图依次放大成主画面 | 用同一图形对象从缩略图平滑成满版，其余缩略图递补 | [缩略图升格](assets/thumbnail-to-hero-morph.pptx) |
| 封面同心菱框变为一排有编号的章节入口 | 四框独立匹配，平滑插值位置、宽高和角度 | [同心菱框展开成目录](assets/diamond-cover-to-contents.pptx) |
| 同色窄片从一侧铺出分层透明的文字区 | 实色板与多档透明色片从幕外按对象平滑至各处 | [分层透明色片铺展](assets/stepped-gradient-spread.pptx) |
| 一幅照片缩回章栏，下一幅从相邻章栏横向打开 | 图与章栏分别匹配，多页平滑插值宽度和位置 | [手风琴栏目拉伸](assets/accordion-photo-panels.pptx) |

[文字蒙版开场](references/recipes.md) · [波浪开缝和彩色斜片](references/gallery-and-reveals.md) · [卷轴、折扇和翻书](references/paper-transitions.md) · [圆环和缩略图](references/ring-gallery-and-opening.md) · [菱框、色片和手风琴栏](references/layout-transitions.md)

可直接复制样例页，或按步骤在目标稿里搭建。跨页样例应整段复制，再同步替换各页的对应素材。需要保留可改字标题时，保存一份原始文本供重做字孔。给用户已有稿件新增平滑切换时，核对幕外对象进入、遮挡层级和周边页原有转场。

遇到新教程时，先核对可见的操作界面、字幕与成品运动。在窗口边缘、动画窗格、切换选项和关键帧处回看。把视频展示的操作、从画面推断的做法、自己验证过的参数分别写明。视频可以按时间定位，下载受限时也可用常规播放器逐段查看或用用户提供的录屏。只把有复做步骤和验收结果的技法当成已经验证的配方。

保存后用桌面 PowerPoint 重开，确认目标对象、动画窗格或目标页的「平滑」切换。实际放映核对首帧、中间帧、停稳帧和与下页的衔接。优先检查窗边漏底、边框误动、蒙版接缝及跨页误配。自动播放时可用保存计时导出短片核对动态画面，交付保留原生对象和时间轴的 `.pptx`。若只能做结构检查，在交付中标明放映验证仍待完成。
