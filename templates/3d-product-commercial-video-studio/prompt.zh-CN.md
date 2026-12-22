> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 产品广告视频工作室

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 构建一座令人惊艳的照片级 Three.js 3D 产品广告与硬件亮相视频工作室，默认载入「[PRODUCT_TITLE]」，并在实时设备屏幕上展示「[SCREEN_SITE_NAME]」（规格标识：「[CAMPAIGN_TAG]」）。灵感源自沐浴在阳光中的胡桃木书桌建筑感产品摄影（`#111214` 电影级调色控制台外壳，环绕着充满阳光暖意的胡桃木与亚麻质感 3D 桌面摄影棚！），将四大深度整合的引擎融为一体：(1) **精雕可动 3D 旗舰硬件** —— 自由切换 4 款程序化设备：**书本式钛金属折叠屏手机**（镜面抛光倒角钛金属机身、清晰可见的精密筒状转轴脊线、双半超薄 7.6 英寸无缝屏幕从 `35° → 180°` 顺滑展开！）、**超薄 CNC 精雕铝合金笔记本电脑**（楔形一体机身、深色背光键盘面板、可动顶盖 `15° → 112°` 开合）、悬浮磁吸悬臂支架上的**阳极氧化工作室平板电脑**，以及**声学无线耳机与充电盒**；陈设于程序化径切胡桃木书桌之上，旁置哑光粗陶浓缩咖啡杯、极简机械键盘一角，并铺洒柔和百叶窗日光焦散与 PCFSoftShadowMap 接触阴影；(2) **实时动态屏幕内容与滚动引擎** —— 将锐利清晰的 `1024×1024` 程序化 CanvasTexture 网站/应用界面直接渲染至 3D 屏幕（预置 4 套精致产品界面模板：开发者学习门户、AI 数据分析仪表盘、杂志风时尚电商、移动端金融科技钱包，支持用户直接编辑品牌名、主标题、强调色、卡片标题，或通过文件选择器上传任意本地 PNG/JPG 截图！），并具备在广告镜头中沿网页顺滑下滚的真实**同步屏幕滚动动画**！；(3) **12 秒电影机位与关键帧导演时间轴** —— 4 组精心编排的广告分镜（`0–3s 微距展开推镜`、`3–6s 低角度屏幕滚动亮相`、`6–9s 钛金属倒角与转轴环绕`、`9–12s 阳光桌面全景拉远`），采用顺滑三次 Catmull-Rom 样条镜头插值、交互式关键帧拖拽进度条、播放/暂停/循环、自由环绕与导演机位锁定切换、4 种棚拍灯光氛围（`晨窗日光`、`金色胡桃木黄昏`、`黑曜石轮廓主光`、`北欧画廊漫射光`），以及克制的程序化 Web Audio 温暖电影氛围铺底音色 + 轻柔机械展开提示音；以及 (4) **真正的离线广告影片导出** —— 基于真实 `MediaRecorder` 的 **60fps `.webm` 视频录制**，完整捕获 12 秒 3D 运镜编舞与环境音轨，并支持导出 2 倍高 DPI 商业静帧 `.png`（可选叠加简洁主标题）以及 JSON 影片配置导入/导出。

- 受众：在社交媒体发布新品的 SaaS 创始人、硬件/DTC 品牌、独立应用开发者及动态图形设计师。
- 目标：交付一款照片级 3D 硬件广告生成器，第 1 帧即呈现出堪比三万美元广告公司实拍的质感，让任何创始人都能在几秒内将自己的产品界面投射到钛金属折叠设备上并导出真实的 WebM 广告大片。
- 调性：电影级产品摄影大师质感：阳光下的温润胡桃木材质、镜面钛金属锐利高光、从容笃定的导演掌控感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/cormorant-garamond (500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14 个以上模块化 TypeScript 文件，覆盖 src/engine/（studioTypes.ts；screenCanvas.ts 渲染支持平滑 Y 轴滚动与本地图片上传的锐利交互式 1024x1280 网页 UI CanvasTextures；materialsPbr.ts 程序化径切胡桃木纹理与凹凸/粗糙度贴图、拉丝钛金属光泽、粗陶质感，以及基于 RoomEnvironment/DataTexture 合成的棚拍环境反射贴图，让金属边框呈现逼真高光且零外部 HDRI 请求！；devices3d.ts 真正双翼铰链几何结构且零贴图拉伸/倒置的书本式钛金属折叠屏手机、超薄笔记本、悬臂平板与声学耳机盒；deskProps3d.ts 胡桃木桌面、带碟陶瓷浓缩咖啡杯、角落机械键盘与阳光窗框投影遮罩；directorCamera.ts 统筹机位姿态、设备折叠角度、屏幕滚动与灯光的 12 秒样条关键帧编舞；ambientAudio.ts 细腻 Web Audio 泛音铺底与机械咔嗒声；videoRecorder.ts 真实 MediaRecorder WebM 录制）、src/presets/（commercials.ts）、src/store/（含 50 步撤销/重做的 reelStore.ts）、src/components/（TopBar.tsx、CinemaViewport3D.tsx、DirectorTimeline.tsx、DeviceScreenInspector.tsx、ExportModal.tsx）以及 src/exporters/（exportCommercial.ts）。
  - 打开即预定位在 t = 4.2s（最具张力的主角亮相瞬间：书本式钛金属折叠手机在温暖阳光胡桃木桌面上顺滑展开至 165°，明亮锐利的「[SCREEN_SITE_NAME]」网页在屏幕上清晰泛光，柔焦浓缩咖啡杯与机械键盘角落烘托构图，斜射窗光在抛光钛金属倒角上折射出细腻高光！）。
  - 严格校验 UV 映射方向，确保折叠屏上渲染的网页纹理 100% 正向直立、锐利清晰，绝无镜像或倒置！
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验收全部 4 款设备、4 种灯光氛围、屏幕文案编辑、折叠角度拖拽、播放导演样片与导出弹窗，确保零 WebGL/控制台报错。

## 变量
- [BRAND] — 商业影像工作室名称（默认：「光铸 3D 影棚」）。虚构的 3D 产品视频工作室名称
- [PRODUCT_TITLE] — 默认商业广告预设（默认：「折影双屏 — 钛金亮相」）。初始载入的 3D 商业样片标题
- [SCREEN_SITE_NAME] — 3D 屏幕展示的网站名（默认：「云图开发者学院」）。实时呈现在 3D 屏幕上的产品/网站名称
- [CAMPAIGN_TAG] — 样片规格徽章（默认：「12 秒 · 60fps 商业样片」）。时长与帧率规格标识
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-product-commercial-video-studio（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-product-commercial-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
