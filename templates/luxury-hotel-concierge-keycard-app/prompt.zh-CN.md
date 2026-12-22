> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华酒店礼宾房卡 App

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款静谧且极具触感的 **高山精品酒店礼宾移动 App 与 3D NFC 数字房卡工作室**（「[HOTEL_NAME]」），迎接尊贵宾客 [GUEST_NAME] 下榻「[SUITE_NUMBER]」，并呈上礼宾致意「[WELCOME_NOTE]」。以温润洞石石灰岩、拉丝香槟黄铜与深焙胡桃木为核心色调（`#F3ECE1` 洞石日光画布、`#E8DEC9` 亚麻套房卡片、`#231A15` 深焙胡桃木墨字、`#C89B49` 缎面拉丝黄铜 NFC 房卡、`#1D4234` 高山常青松绿徽章、`#E58A3C` 壁炉余烬暖光），采用 24+ 个模块化 TypeScript 文件架构：(1) **桌面端奢华套房舞台 + 原生手感移动礼宾手持端** —— 在 1440px 桌面端，左侧呈现光影流转的交互式 **动态雪山套房全景窗与可 3D 倾斜拉丝黄铜 NFC 房卡**，右侧配以专为单手拇指打磨的 **移动礼宾 App 手持端**（4 个利落标签页：「房卡」、「套房」、「礼宾」、「餐饮」）；在 390px 移动端则直接无缝全屏呈现原生移动 App；(2) **指针响应 3D 拉丝黄铜 NFC 房卡与轻触开锁仪式感** —— 细腻的各向异性拉丝金属光泽随指针倾斜顺滑游移，卡面浮雕压印 `[HOTEL_NAME]` 徽章、镌刻 `[GUEST_NAME]` 与 `[SUITE_NUMBER]` 及 NFC 无线感应图标；按住/轻点「开启套房门锁」即刻荡出金色同心 NFC 波纹，并触发清脆的 **Web Audio 电子黄铜门栓开锁提示音**，状态由「准备感应」切换为「套房已解锁」；(3) **实时联动套房画布控制** —— 拖动「亚麻窗帘」滑块平滑拉开/合拢高挑轻纱窗帘，展现窗外雪峰与轻盈飘雪；调节「色温 / Kelvin」令室内光晕在 2200K 烛光暖调与 4200K 阿尔卑斯晨光间流转；开启「壁炉」即刻点亮跳动余烬与舒缓木柴噼啪声；「礼宾」标签页支持一键预约私人温泉水疗、缆车滑雪通行证与机场专车接送并即时生成质感确认卡；以及 (4) **个性化 VIP 宾客欢迎礼卡（`#gift=`）、2x 典藏黄铜房卡 PNG 与 App 演示 `.webm` 导出**！

- 目标受众：移动应用设计师、高端酒店品牌、奢华旅行爱好者，以及希望呈现五星级奢华移动 UI 展示作品的创作者。
- 核心目标：传递手握沉甸甸黄铜酒店房卡、于掌间从容掌控雪山套房的独特触感优雅。
- 视觉调性：静谧五星级高山奢华：温润洞石质感、拉丝香槟黄铜、柔和壁炉暖光与沉静利落的排版美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入纯拉丁字符集 @fontsource/cormorant-garamond (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将 24+ 个模块化 TypeScript 文件清晰组织于 src/hotel/（conciergeData.ts 水疗/滑雪/餐饮项目与高山气象遥测；SuiteWindowCanvas.tsx 60fps Canvas2D 全景雪山窗，支持滑动亚麻窗帘、飘雪、色温氛围染色与噼啪壁炉火光；BrassKeycard3D.tsx 指针响应各向异性拉丝黄铜 NFC 卡，含轻触解锁涟漪环与金属镌刻效果）、src/audio/（hotelAudio.ts Web Audio NFC 开锁提示音、黄铜锁舌轻响、轻柔壁炉柴火声与静谧高山竖琴 + MediaStreamDestination）、src/store/（hotelStore.ts 含 #gift= VIP 礼卡编解码）、src/exporters/（exportHotelCard.ts 2x 黄铜房卡与欢迎折页 PNG + App 演示 WebM），以及 src/components/（HotelHeader.tsx、MobileConciergeApp.tsx、KeycardTab.tsx、SuiteControlTab.tsx、ConciergeServicesTab.tsx、DiningTab.tsx、GuestDrawer.tsx、ExportModal.tsx）。
  - 页面开启即步入沐浴阳光的洞石奢华场景，同时展现镌刻 `[GUEST_NAME]`（`[SUITE_NUMBER]`）的熠熠黄铜房卡、炉火轻曳的雪山全景窗以及处于活跃状态的移动礼宾手持端。
  - 确保预订信息中零日历年份或具体日期（使用恒久表达「今晚 · 19:30」/「明早 · 08:30」），零控制台报错且零 `<a href='./'>` 链接。

## 变量
- [HOTEL_NAME] — 精品酒店名称（默认值：「望岳木屋酒店」）。虚构的高山奢华大酒店名称
- [GUEST_NAME] — 套房宾客姓名（默认值：「埃琳娜」）。镌刻于黄铜数字房卡上的宾客姓名
- [SUITE_NUMBER] — 套房房号（默认值：「408 号套房」）。显示于房卡与客房控制界面的套房编号
- [WELCOME_NOTE] — 礼宾欢迎语（默认值：「山巅已降新粉雪，壁炉暖火与热茶已为您备好。」）。印于 VIP 欢迎礼卡上的致意文案
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/luxury-hotel-concierge-keycard-app 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luxury-hotel-concierge-keycard-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
