> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 产品商业视频工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个令人惊叹、照片级真实的 Three.js 3D 产品广告与硬件揭幕视频工作室，预载 '[PRODUCT_TITLE]'，在实时设备显示屏（'[CAMPAIGN_TAG]'）上展示 '[SCREEN_SITE_NAME]'。灵感来自温暖阳光照射的胡桃木桌面上的真实建筑产品摄影（`#111214` 电影调色外壳，环绕着一个明亮阳光照射的温暖胡桃木与亚麻 3D 桌面工作室！），它融合了四个深度集成的引擎：(1) **雕塑感铰接式 3D 旗舰硬件** —— 在 4 个程序化设备之间切换：**书本式折叠钛金属智能手机**（镜面抛光倒角钛金属机身、可见的精密桶形铰链脊、双半超薄 7.6" 无缝屏幕从 `35° → 180°` 平滑展开！）、**超薄机加工铝制笔记本电脑**（CNC 楔形机身、深色背光键盘面、铰接式上盖开启 `15° → 112°`）、置于悬浮磁性悬臂支架上的**阳极氧化工作室平板电脑**，以及**声学耳机与充电盒**；陈设在程序化径切胡桃木桌面上，旁边是哑光炻器浓缩咖啡杯、极简机械键盘一角，以及柔和阳光窗棂焦散 + PCFSoftShadowMap 接触阴影；(2) **实时动态屏幕内容与滚动引擎** —— 将锐利清晰的 `1024×1024` 程序化 CanvasTexture 网站/应用 UI 直接渲染到 3D 显示屏上（预载 4 个清晰模拟产品 UI —— 开发者学习门户、AI 分析仪表盘、编辑时尚商店、移动金融科技钱包 —— 用户可编辑品牌名称、标题、强调色、卡片标题，或通过文件选择器上传任意本地 PNG/JPG 截图！），并具备真实的**同步屏幕滚动动画**，在广告镜头期间沿网页向下滑动！；(3) **12 秒电影摄影机与关键帧导演时间线** —— 4 个精心编排的摄影机镜头（`0–3s Macro Unfold Push-In`、`3–6s Low-Angle Screen Scroll Reveal`、`6–9s Titanium Edge & Hinge Orbit`、`9–12s Sunlit Hero Pull-Back`），采用平滑三次 Catmull-Rom 样条摄影机插值、交互式关键帧拖动条、播放/暂停/循环、手动环绕 vs 导演摄影机锁定、4 种工作室灯光氛围（`Morning Window Sun`、`Golden Hour Walnut`、`Obsidian Rim Keylight`、`Nordic Gallery Daylight`），以及微妙的程序化 Web Audio 温暖电影感铺底音 + 轻柔机械展开提示音；以及 (4) **真正的离线商业导出** —— 真实 `MediaRecorder` **60fps `.webm` 视频录制**，捕获整个 12 秒 3D 摄影机编排 + 环境音频，外加 2x 高 DPI 商业关键帧 `.png`（可选干净标题叠加）和 JSON 卷轴配置保存/加载。

- 受众：在社交媒体上发布产品的 SaaS 创始人、硬件/DTC 品牌、独立应用开发者和动态设计师。
- 目标：交付一个照片级真实的 3D 硬件广告生成器，第一帧看起来就像 $30,000 的代理公司拍摄，并让任何创始人将自己的产品 UI 放到折叠钛金属设备上，在几秒内导出真实的 WebM 广告。
- 基调：电影产品摄影大师级水准：温暖阳光照射的胡桃木质感、镜面钛金属高光闪烁、宁静的导演级精准。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（studioTypes.ts、screenCanvas.ts 渲染锐利清晰的交互式 1024x1280 UI 网页 CanvasTextures，支持实时平滑滚动偏移 Y 与本地图片上传，materialsPbr.ts 程序化裂隙胡桃木纹理 + 凹凸/粗糙度贴图、拉丝钛金属光泽、炻器陶瓷及通过 RoomEnvironment/DataTexture 生成的细微合成 PMREM 影棚环境反射贴图，使金属边框呈现逼真光泽且零外部 HDRI 请求！，devices3d.ts 铰接式 Book-Fold 钛金属手机，具有真正的双翼铰链几何结构 + 零纹理拉伸/反转，超薄笔记本电脑、悬臂平板与声学保护壳，deskProps3d.ts 胡桃木书桌、带托盘的陶瓷浓缩咖啡杯、角落机械键盘与阳光窗框阴影遮光片，directorCamera.ts 12 秒样条关键帧编排，用于相机姿态、设备折叠角度、屏幕滚动与光照，ambientAudio.ts 细微 Web Audio 谐波铺底与机械咔嗒声，videoRecorder.ts 真实 MediaRecorder WebM 捕获），src/presets/（commercials.ts）、src/store/（reelStore.ts 含 50 步撤销/重做）、src/components/（TopBar.tsx、CinemaViewport3D.tsx、DirectorTimeline.tsx、DeviceScreenInspector.tsx、ExportModal.tsx）以及 src/exporters/（exportCommercial.ts）。
  - 打开时预擦洗至 t = 4.2s（戏剧性主角揭示时刻：Book-Fold 钛金属智能手机在温暖阳光照射的胡桃木书桌上以 165° 平滑展开，清晰明亮的 '[SCREEN_SITE_NAME]' 网页干净发光，柔和的浓缩咖啡杯与键盘角落构成画面框架，对角窗光反射在抛光钛金属边缘闪烁！）。
  - 仔细验证 UV 方向，确保折叠屏上渲染的网页纹理 100% 正立、锐利清晰、绝不镜像或反转！
  - 在 Playwright 中以 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下，跨全部 4 台设备、全部 4 种光照氛围、屏幕文本编辑、折叠角度擦洗、播放导演胶片及导出模态框进行彻底验证，确保零 WebGL/控制台错误。

## 变量
- [BRAND] — 商业工作室名称（默认："LensForge 3D"）。虚构的 3D 产品视频工作室名称
- [PRODUCT_TITLE] — 默认商业预设（默认："Folio Duo — Titanium Reveal"）。初始加载的 3D 商业作品集标题
- [SCREEN_SITE_NAME] — 3D 屏幕上显示的网站（默认："DevAtlas Learning Hub"）。在 3D 屏幕上实时显示的产品/网站名称
- [CAMPAIGN_TAG] — 作品集规格徽章（默认："12s · 60fps Commercial Reel"）。时长与帧率徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-product-commercial-video-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-product-commercial-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
