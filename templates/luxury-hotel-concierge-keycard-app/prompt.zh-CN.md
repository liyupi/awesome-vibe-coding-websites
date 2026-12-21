> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 豪华酒店礼宾钥匙卡应用

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
构建一个宁静、极致触感的**精品高山酒店礼宾移动应用与 3D NFC 数字钥匙卡工作室**（'[HOTEL_NAME]'），迎接尊贵宾客 [GUEST_NAME] 入住 '[SUITE_NUMBER]'，礼宾留言为 '[WELCOME_NOTE]'。风格采用暖色洞石石灰岩、拉丝香槟黄铜与浓咖啡胡桃木（`#F3ECE1` 洞石画布、`#E8DEC9` 亚麻套房卡片、`#231A15` 深烘焙胡桃木墨色、`#C89B49` 拉丝缎面黄铜 NFC 钥匙卡、`#1D4234` 高山常青徽章、`#E58A3C` 炉火余烬辉光），架构 24+ 个模块化 TypeScript 文件：(1) **桌面奢华套房舞台 + 原生手感移动礼宾手持设备** —— 在 1440px 桌面端，左侧搭配一扇明亮的交互式**动画雪景高山套房窗户与可交互 3D 倾斜拉丝黄铜 NFC 钥匙卡**，右侧搭配一台纤薄、为拇指精心打造的**移动礼宾应用手持设备**（4 个清晰标签页：`Keycard`、`Suite`、`Concierge`、`Dining`）；在 390px 移动端，直接渲染为无缝的全屏移动应用！；(2) **指针响应式 3D 拉丝黄铜 NFC 钥匙卡与轻触解锁仪式** —— 精细拉丝的各向异性金属金色光泽随倾斜平滑流转，压印 `[HOTEL_NAME]` 徽章，镌刻 `[GUEST_NAME]` 与 `[SUITE_NUMBER]`，NFC 无线图标；按住/轻触 `Unlock Suite Door` 以发出同心金色 NFC 波纹 + 清脆的 **Web Audio 电子黄铜门闩解锁提示音**，状态从 `Ready to Tap` 切换为 `Suite Unlocked`；(3) **实时同步套房画布控件** —— 拖动 `Linen Curtains` 滑块可平滑拉开/合拢高挑薄纱窗帘，露出窗外雪顶山峰与轻柔飘雪；调节 `Warmth / Kelvin` 可将房间光晕从 2200K 烛光切换至清冽的 4200K 高山晨光；切换 `Fireplace` 可点燃闪烁的动画余烬与舒适的柴火噼啪声；`Concierge` 标签页可预订 Private Thermal Spa、Gondola Ski Pass 与 Airport Transfer，并附即时触感确认卡片；以及 (4) **个性化 VIP 宾客欢迎通行证（`#gift=`）、2x 收藏级黄铜钥匙卡 PNG 与应用演示 `.webm` 导出**！

- 受众：移动应用设计师、酒店品牌、旅行爱好者，以及想要展示五星级奢华移动 UI 的创作者。
- 目标：传递手持厚重黄铜酒店钥匙卡时那种毋庸置疑的触感精致，以及从口袋应用轻松掌控雪山高山套房的体验。
- 基调：静谧的五星高山奢华：暖色洞石、拉丝香槟黄铜、柔和炉火辉光，以及清冽宁静的字体排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/hotel/（conciergeData.ts 水疗/滑雪/餐饮 offerings 与高山天气遥测、SuiteWindowCanvas.tsx 60fps Canvas2D 全景高山窗户，带滑动亚麻窗帘、降雪、Kelvin 房间色调与噼啪作响的壁炉火焰、BrassKeycard3D.tsx 指针响应式各向异性拉丝黄铜 NFC 卡，带点击解锁涟漪环与雕刻）、src/audio/（hotelAudio.ts Web Audio NFC 解锁提示音、黄铜门闩咔嗒声、柔和壁炉噼啪声与宁静高山竖琴 + MediaStreamDestination）、src/store/（hotelStore.ts 带 #gift= VIP 通行码编解码器）、src/exporters/（exportHotelCard.ts 2x 黄铜钥匙卡与欢迎对开页 PNG + 应用演示 WebM）和 src/components/（HotelHeader.tsx、MobileConciergeApp.tsx、KeycardTab.tsx、SuiteControlTab.tsx、ConciergeServicesTab.tsx、DiningTab.tsx、GuestDrawer.tsx、ExportModal.tsx）中架构 24+ 个模块化 TypeScript 文件。
  - 立即在阳光照射的洞石奢华风格中打开，展示为 `[GUEST_NAME]`（`[SUITE_NUMBER]`）闪耀的雕刻黄铜钥匙卡、带闪烁壁炉的雪山窗户，以及活跃的移动礼宾手持设备。
  - 确保预订上零日历年份或日期（使用永恒不变的 'THIS EVENING · 19:30' / 'TOMORROW · 08:30'）、零控制台错误，以及零 <a href='./'> 链接。

## 变量
- [HOTEL_NAME] — 精品酒店名称（默认："Chalet Belvedere"）。虚构的豪华阿尔卑斯大酒店
- [GUEST_NAME] — 套房客人姓名（默认："Elena"）。刻在黄铜数字房卡上
- [SUITE_NUMBER] — 套房编号（默认："Suite 408"）。显示在房卡和房间控制面板上的套房编号
- [WELCOME_NOTE] — 礼宾问候语（默认："Fresh powder on the summit. Your hearth and tea are ready."）。显示在 VIP 通行证上的欢迎留言
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/luxury-hotel-concierge-keycard-app（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/luxury-hotel-concierge-keycard-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
