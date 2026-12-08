> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 北欧木结构桑拿浴室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[FJORD_LOCATION]）打造一个宁静的建筑风格北欧桑拿与冷水浴疗愈旗舰网站，以 4 张原创 Nano Banana 摄影作品为核心，图片下载自 https://media.vibefather.ai/assets/7f020a41-9e65-4bbb-bfde-1c3b16a511ae/。氛围感热疗建筑配色：峡湾玄武岩炭黑（#14181C）、湿板岩表面（#1D242B）、温暖发光的红雪松（#C98A54）、雾感北境板岩（#8FA3B3）、原色燕麦亚麻（#F3EFE8）。各区块以宁静的编辑式节奏展开：(1) 极简透明到板岩色的粘性页头，配干净的桑拿板条几何徽标 + [BRAND]、链接（#architecture、#circuit-planner、#rituals、#sessions）、实时 Fjord Water & Stove Temp 遥测胶囊（'88°C Cedar · 6°C Fjord'）以及 'Reserve Bath' 抽屉式 CTA；(2) 首屏全出血暮色峡湾主视觉，尺寸 1440x900，使用 sauna-hero-fjord-pavilion.webp（右侧是矗立在湿玄武岩码头上的发光竖向板条雪松亭，左侧是平静雾感峡湾留白，承载宁静的 Cormorant Garamond 衬线标题 '[HERO_HEADLINE]'、简洁的海拔/水温说明、'Reserve a Thermal Session' 琥珀雪松 CTA 以及 'Plan Your Contrast Circuit' 幽灵链接）；(3) 建筑空间与热疗室（#architecture）：专著式双图跨页，将 sauna-cedar-benches-interior.webp（Panoramic Aspen & Cedar Stove Room，88°C）与 sauna-basalt-plunge-steam.webp（Honed Basalt Cold Plunge & Steam Basin，6°C）配对呈现，配交互式热疗室温度/湿度/木材种类标签页；(4) 交互式冷热交替疗法冷热循环规划器（#circuit-planner）：允许宾客选择强度（Gentle Introduction / Classic Nordic 3-Round / Deep Athletic Recovery）以及可选的冷水浴偏好（Basalt Pool 8°C vs Open Fjord Steps 5°C），动态渲染 3 轮 热 -> 冷 -> 休息 时间线，包含精确的分钟拆分、心率平静提示，以及动画 SVG 热波曲线；(5) Aufguss 植物蒸汽与亚麻仪式（#rituals）：编辑式配对 sauna-linen-birch-ritual.webp，详述桦叶拍打、松针蒸汽 infusion 以及华夫格亚麻安静休息室礼仪；(6) 公共场次与私享亭通行卡（#sessions）：3 种结构化热疗通行证（Morning Fjord Dip、Twilight 90-Min Contrast Pass、Private 8-Guest Cedar Pavilion），点击后打开交互式预订抽屉弹窗（不含日历年份的日期窗口、时段选择器、宾客人数、可选桦木拍打附加项、即时预订确认并持久化到 localStorage）+ 宁静极简页脚（[CONTACT_EMAIL]）。

- 受众：建筑浴场、北欧冷热交替疗法水疗中心、精品生态旅舍以及当代康养酒店运营者。
- 目标：交付一个令人屏息、感官宁静的热疗酒店旗舰网站，让暮色北欧摄影无缝衔接到实用的冷热循环规划器与预订流程。
- 语调：静谧、元素感、触感、深度建筑感——蒸汽、冰冷海水、未处理雪松，以及安静的北境暮色。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/7f020a41-9e65-4bbb-bfde-1c3b16a511ae/ 下载全部 4 张澡堂照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链接。
  - 将建筑厅室、对比回路预设、植物蒸汽仪式和通行证等级集中到 src/content.ts 中；将活动预订持久化到 localStorage。

## 变量
- [BRAND] — 浴场名称（默认：“Kald & Ved”）。虚构的北欧桑拿浴场名称
- [FJORD_LOCATION] — 海岸位置标签（默认：“Lysefjord Pier · Norway”）。虚构的北欧海滨场景
- [HERO_HEADLINE] — 主视觉编辑式标题（默认：“Warm cedar heat beside still northern water.”）。宁静的 6-8 词浴场标题
- [CONTACT_EMAIL] — 礼宾预订邮箱（默认：“bathhouse@kaldved.example”）。虚构的酒店业联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/nordic-timber-sauna-bathhouse（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/nordic-timber-sauna-bathhouse?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
