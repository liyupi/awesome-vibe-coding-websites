> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 灵动岛实时活动变形胶囊

严格按照以下规范构建本组件应用。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一个纯零冗余边框（Zero-Chrome）的独立交互式实时活动变形胶囊 UI 组件，居中陈列在纯净的 `#F6F7F9` 浅色摄影棚画布之上，通过真实弹簧物理在五种实时业务态（紧凑待机、音乐播放器、实时上传进度环、配送倒计时追踪与语音通话波形）之间丝滑变形，并配备程序化 Web Audio 触觉微震音效与右下角折叠式参数和代码抽屉。

- 目标受众：寻找开箱即用弹簧物理状态变形胶囊组件的前端工程师、交互设计师与设计系统团队。
- 核心目标：在纯净的磨砂日光画布中央展示一枚极具辨识度、手感饱满的独立变形胶囊，零外围页面杂标，加载即默认展开于最具表现力的音乐播放器激活态。
- 整体调性：极简磨砂日光触感摄影棚：纯净 `#F6F7F9` 浅色画布、带极细高光描边的哑光曜石黑 `#0A0B0E` 胶囊、轻盈弹性物理反馈、零视觉噪点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态构建产物的相对资源路径在任意子目录下正确解析且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），实现零 CDN 链接的自托管无衬线与等宽数字排版。
  - 使用 `motion/react`（来自 MIT 协议的 `motion` 包）驱动胶囊宽高与圆角（`borderRadius`）弹簧插值、共享 `layoutId` 模式指示条以及 `AnimatePresence` 柔和模糊缩放内容淡换。
  - 将全部默认品牌标识、曲目列表、上传文件名、配送商户详情、来电人信息与弹簧物理预设集中存放在 `src/content.ts`，修改变量即可同步更新实时组件与生成的 TSX 代码。
  - 在 `src/engine/hapticAudio.ts` 中纯代码通过 Web Audio API 合成触觉微嗒音、弹簧轻弹音与上传完成提示和弦，零外部音频文件，严格在用户首次指针或键盘交互后解锁并遵循静音状态。
  - 将右下角 `Controls` 与 `Code` 触发胶囊及其折叠抽屉严格标注 `data-vf-stage-chrome` 属性，使舞台纯净截帧与录屏自动隐藏角落浮标并精准聚焦居中组件。

## 变量
- [BRAND] — 待机状态标识（默认：「节律」）。紧凑待机胶囊中显示的简短虚构系统或工作室名称。
- [TRACK_TITLE] — 默认曲目名称（默认：「玻璃子午线」）。首次加载时音乐播放器状态中展示的虚构歌曲标题。
- [ARTIST_NAME] — 默认音乐人名称（默认：「林屿白」）。与默认曲目配对的虚构音乐人姓名。
- [UPLOAD_FILE] — 上传文件名（默认：「studio-reel-master.mov」）。实时上传进度状态中展示的虚构素材文件名。
- [MERCHANT_NAME] — 配送商户名称（默认：「晴空烘焙」）。配送倒计时状态中展示的虚构本地商户名。
- [CALLER_NAME] — 语音来电人姓名（默认：「陈若宁」）。语音通话实时波形状态中展示的虚构联系人姓名。
- [CREDIT] — 在页脚保留低调的「Template by VibeFather」链接并指向 https://vibefather.ai/t/dynamic-island-live-activity-pill（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写全部标题、文案与标签；布局、配色、字体与动效规范保持不变。
请将所有文案、素材路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，便于后续无需修改组件代码即可快速替换内容。

## 设计规范
### 色彩系统
- 摄影棚浅灰白 `#F6F7F9` — 纯净均匀的零冗余边框摄影棚画布底色
- 曜石哑光胶囊 `#0A0B0E` — 主变形胶囊主体色，配 1px `rgba(255,255,255,0.09)` 顶部内高光描边
- 磨砂日光玻璃 `#FFFFFF` — 78% 透明度磨砂玻璃模式切换坞与角落控件底色，配背景虚化与 1px `rgba(15,23,42,0.08)` 细边框
- 墨黑主文字 `#0F172A` — 浅色磨砂玻璃表面上的高对比度图标与标签文字
- 胶囊纯白 `#F8FAFC` — 深色胶囊内部的主标题文字、播放图标与激活态标签
- 胶囊柔和灰 `#94A3B8` — 深色胶囊内部的歌手副标题、传输速率与计时次要信息
- 脉冲祖母绿 `#34D399` — 立体声 EQ 频谱高光、待机呼吸点、上传完成光环与实时通话声波主色
- 信号天蓝 `#38BDF8` — 上传中圆形进度环描边与次级音频频谱渐变色
- 路线琥珀橙 `#F59E0B` — 配送预计送达时间徽章与路线进度条柔光色
- 挂断珊瑚红 `#F43F5E` — 语音通话挂断圆钮与麦克风静音状态提示色

### 字体排版
- 界面主标签、曲目标题、商户与联系人名称：Inter（OFL），字重 400/500/600/700
- 等宽时间戳、上传百分比、传输速率、送达倒计时与 TSX 代码预览：JetBrains Mono（OFL），字重 400/500/600

### 布局与动效
- 间距体系：全视口弹性居中布局（`min-h-dvh w-screen bg-[#F6F7F9] flex items-center justify-center p-4`）。变形胶囊与下方紧凑的磨砂玻璃模式切换坞以 `20px` 垂直间距成组居中陈列。胶囊内边距随各形态自然舒展：待机态 `10px 18px`、音乐态 `18px 20px`、上传态 `16px 20px`、配送态 `16px 20px`、通话态 `16px 18px`。角落浮标严格固定在 `fixed bottom-4 right-4`（距边缘 `16px`）。
- 圆角体系：随形态连续插值的有机胶囊几何：紧凑待机 `22px`、音乐播放器 `36px`、实时上传 `30px`、配送倒计时 `34px`、语音通话 `32px`；磨砂玻璃模式切换坞、圆形媒体/通话按钮以及角落 `Controls`/`Code` 胶囊采用 `9999px` 全圆角。
- 动效规范：胶囊外壳通过弹簧物理（默认 `stiffness: 380`、`damping: 30`、`mass: 0.9`）同步插值 `width`、`height` 与 `borderRadius`，呈现流畅有机的舒展与收束，绝无生硬跳变。
- 动效规范：内部视图采用 `AnimatePresence mode='popLayout'` 配合 170ms 轻柔模糊缩放淡换（`opacity 0 -> 1`、`scale 0.96 -> 1`、`filter blur 6px -> 0px`），使文字与图标在胶囊缩放过程中丝滑过渡。
- 动效规范：音乐播放器激活态以错峰纵向缩放驱动 6 根立体声 EQ 柱律动，同时缓慢旋转程序化黑胶几何封面；点击暂停后 EQ 柱即刻平滑收束为静止圆点。
- 动效规范：上传态实时驱动 SVG `strokeDashoffset` 圆环自 64% 平滑推进至 100% 并伴随等宽数字跳动，抵达 100% 时触发祖母绿对勾弹性弹跳与轻柔 Web Audio 提示和弦。
- 动效规范：配送态沿发光路线进度条平滑移动定制 SVG 骑手定位标，同步实时更新 ETA 倒计时并支持交互推进配送节点。
- 动效规范：语音通话态由多层正弦谐波驱动 14 根对称 SVG 声波条实时起伏，点击麦克风静音后平滑收敛为安静的水平细线。
- 动效规范：五态磨砂玻璃坞站采用共享 `motion layoutId` 深色药丸高亮块，在 Idle、Music、Upload、Delivery、Call 间弹性滑移并伴随 `0.97` 按压微阻尼。
- 动效规范：完整遵守 `prefers-reduced-motion`：切换为干净的 120ms 透明度过渡并暂停装饰性频谱/声波持续跳动，同时保留所有交互形态完整可用。
- 视觉呈现：100% 矢量 SVG 与 CSS 精工绘制——零外部照片、零手机边框、零刘海硬件轮廓。包含 3 套程序化几何黑胶/棱镜专辑封面、SVG 圆形上传进度环、带滑移骑手图标的配送进度轨、几何联系人字母徽章以及锐利 Lucide 微图标。

## 页面与区块
### [BRAND] — 灵动岛实时活动变形胶囊（`index.html`）
1. **零边框摄影棚舞台与实时活动变形胶囊** — 纯净无干扰的 `#F6F7F9` 浅色摄影棚全视口画布，零页面页眉、零顶部导航栏、零营销标题、零介绍文案、零页脚。视口正中央以真实可复用的 UI 比例居中陈列独立变形胶囊组件组（在 390px 移动端自适应收缩且零横向溢出）。组件组由两个紧密配合的部分组成：(A) 深色曜石哑光胶囊（`#0A0B0E`，带顶部极细内高光与柔和多层影棚投影，亦可在 Controls 中切换磨砂石墨或日光玻璃表面），首屏默认直接展开于高辨识度的音乐播放器激活态（`416px x 156px`）：包含 [TRACK_TITLE]（演唱：[ARTIST_NAME]）的程序化 SVG 几何封面、6 根实时祖母绿/天蓝立体声 EQ 频谱柱、可交互播放/暂停按钮、可在 3 首原创虚构曲目间切换的上一首/下一首按钮（Glass Meridian / Kora Vale、Static Harbor / Lumen Drift、Velvet Signal / Sable Mono），以及可点击拖拽的进度条与 JetBrains Mono 等宽时间读数（`1:24 / 3:42`）。(B) 胶囊正下方 `20px` 处紧贴一枚磨砂日光玻璃五态切换胶囊坞（Idle、Music、Upload、Delivery、Call），配备共享弹簧 `layoutId` 选中滑块并支持键盘数字键 `1`–`5` 快捷切换。五种形态内部全部可真实交互：Idle（`184px x 44px` 紧凑胶囊，带呼吸绿点、[BRAND] 标识与就绪状态，点击可展开回活动卡片）；Music（`416px x 156px` 完整迷你播放器并支持收起至紧凑音乐态）；Upload（`384px x 96px` 圆形 SVG 进度环实时向 100% 推进，展示 [UPLOAD_FILE] 与 `42.8 MB/s` 速率，支持暂停/继续与完成后重播）；Delivery（`404px x 124px` 展示 [MERCHANT_NAME] 订单路线进度条、滑移 SVG 骑手标记、实时倒计时徽章 `4 min` 及交互推进配送阶段按钮，循环备餐中 → 配送中 → 即将送达 → 已送达）；Voice Call（`392px x 114px` 展示 [CALLER_NAME] 几何头像、实时通话计时 `00:42`、14 根对称响应式 SVG 语音波形、可展平声波的静音按钮与珊瑚红挂断/重拨切换钮）。首次交互解锁 Web Audio 后，每次形态切换与按钮按压均触发轻盈悦耳的微触音效。
   布局：全视口居中画布（`min-h-dvh w-screen bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-hidden`）。为变形胶囊预留固定居中高度槽（`min-h-[168px] flex items-center justify-center`），确保胶囊纵向与横向呼吸伸缩时，正下方的磨砂玻璃五态切换坞稳如磐石不发生抖动。
   动效：真实弹簧物理插值（`stiffness: 380`、`damping: 30`）同步驱动胶囊宽高与圆角，配合轻柔模糊淡换、实时 EQ 与通话声波律动以及共享 `layoutId` 坞站滑块。
2. **角落悬浮参数与代码控制浮标** — 低调收拢于视口最外侧右下角，并严格包裹在标注 `data-vf-stage-chrome` 属性的容器中，使自动缩略图与视频录制精准隐藏角落浮标，同时在实时预览中保持 100% 交互可用。包含两枚极简磨砂玻璃微胶囊：`Controls` 与 `Code`。点击 `Controls` 展开轻盈悬浮气泡面板（默认收起，同样标注 `data-vf-stage-chrome`），提供弹簧刚度（`260–540`）与弹簧阻尼（`20–42`）实时滑块、表面材质分段切换（Obsidian Matte、Frosted Graphite、Daylight Glass）、Web Audio 触觉音效开关（On/Off）、自动轮播演示开关（开启后每 3.2s 顺序演示五态变形）及恢复默认按钮。点击 `Code` 展开悬浮代码抽屉（默认收起，标注 `data-vf-stage-chrome`），展示与当前弹簧刚度、阻尼和表面材质实时同步的语法高亮 React + Motion + Tailwind TSX 代码，并附一键复制 TSX 按钮与已复制确认反馈。
   布局：角落触发条固定于 `fixed bottom-4 right-4 z-30 flex items-center gap-1.5` 并标注 `data-vf-stage-chrome`。参数气泡锚定于触发条正上方（`fixed bottom-16 right-4 w-[316px] max-w-[calc(100vw-2rem)] z-40 rounded-2xl bg-white/88 backdrop-blur-xl border border-slate-900/10 shadow-2xl p-4`）。代码弹窗居中或靠右悬浮（`max-w-xl w-[calc(100vw-2rem)] max-h-[76dvh]`）。
   动效：以右下角为原点的 180ms 清脆弹簧缩放展开，对居中主舞台零布局位移。

## 素材
- image：100% 内联程序化 SVG 图形：3 套不同几何黑胶/棱镜专辑封面、动态圆形上传进度环、带滑移骑手图标的配送进度轨、几何联系人字母徽章以及 14 根响应式语音波形。零位图文件、零外部 URL。
- icon：`lucide-react`（ISC）提供 `16px–20px` 锐利微图标，用于媒体控制、上传、配送、通话、模式标签与角落浮标。
- font：通过 npm Fontsource 包自托管：`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1），零 CDN 字体链接。

## 禁忌事项
- 严禁在组件外围添加任何页面页眉、顶部导航栏、营销大标题、介绍段落、特性卡片、品牌徽标或页脚——只呈现纯粹零边框的 `#F6F7F9` 摄影棚舞台。
- 严禁绘制假手机边框、设备外壳、屏幕刘海、系统状态栏或商用硬件轮廓——仅渲染纯净悬浮 UI 胶囊与其紧凑模式切换器。
- 严禁在标题、文案、曲目、预设或代码中出现任何真实硬件、操作系统、流媒体、外卖或软件品牌名称。
- 严禁在界面或模拟活动数据中出现公历日期、月份或年份——仅保留相对时长（`1:24`、`00:42`、`4 min`）。
- 务必将角落 `Controls` 与 `Code` 浮标及其悬浮抽屉放在固定于 `fixed bottom-4 right-4` 且标注 `data-vf-stage-chrome` 的容器内，并确保两者在初始加载时默认收起。
- 严禁在首屏加载时停留在极小的紧凑待机态——务必直接展开于高辨识度的音乐播放器态以第一时间展现组件质感。
- 严禁发起任何外部网络请求、CDN 脚本/字体、外部音频文件（`.mp3`/`.wav`）、统计脚本或后端调用。
- 生产构建严禁输出 source map（`build.sourcemap: false`），并始终配置 Vite `base: './'`。
- 严禁在用户首次交互前启动 Web Audio 或在无头浏览器中抛出 `AudioContext` 异常。
- 确保在 1440x900 桌面端与 390x844 移动端均具备零横向溢出响应式表现且控制台零报错。

---
— 提示词由 VibeFather 原创提供 · https://vibefather.ai/t/dynamic-island-live-activity-pill · CC BY-NC 4.0（非商业使用；商用需持有 VibeFather Pro 授权） · 申诉下架：https://vibefather.ai/takedown
