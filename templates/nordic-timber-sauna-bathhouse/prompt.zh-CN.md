> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 北欧木构桑拿浴场

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND]（[FJORD_LOCATION]）打造一座静谧建筑感北欧桑拿与冷浸水疗浴场旗舰官网，以从 https://media.vibefather.ai/assets/7f020a41-9e65-4bbb-bfde-1c3b16a511ae/ 下载的 4 张 Nano Banana 原创实景感摄影作品作为视觉锚点。整体采用富有氛围感的热疗建筑色盘：峡湾玄武炭黑（#14181C）、湿润板岩灰（#1D242B）、温热红雪松木色（#C98A54）、薄雾北欧灰蓝（#8FA3B3）与原色燕麦亚麻白（#F3EFE8）。全站以沉静编排节奏铺陈六大区块：（1）极简透明渐变为板岩底色的吸顶导航栏，配备简洁桑拿木栅几何徽标 + [BRAND]、导航锚点（#architecture、#circuit-planner、#rituals、#sessions）、实时峡湾水温与桑拿炉温遥测胶囊（「88°C 红雪松 · 6°C 峡湾水」）以及「预约浴场」抽屉主按钮；（2）1440x900 首屏即完整呈现的全幅暮色峡湾首屏，采用 sauna-hero-fjord-pavilion.webp（右侧为伫立在湿润玄武岩栈桥上的暖光竖向红雪松格栅亭，左侧静谧雾蓝峡湾留白承载沉静典雅的 Cormorant Garamond 衬线主标题「[HERO_HEADLINE]」、简明海拔与水温注记、红雪松琥珀色主按钮「预约热疗时段」及幽灵链接「规划冷热交替循环」）；（3）建筑空间与热疗浴室（#architecture）：专著级双图跨页，并列展示 sauna-cedar-benches-interior.webp（全景白杨与红雪松热炉桑拿室，88°C）与 sauna-basalt-plunge-steam.webp（哑光玄武岩冷浸池与蒸汽池，6°C），配合可切换的浴室温度、湿度与木材树种标签页；（4）交互式冷热交替循环规划器（#circuit-planner）：访客可选择疗程强度（轻柔初体验 / 经典北欧三轮 / 深度运动恢复）及冷浸偏好（玄武岩冷池 8°C vs 开放峡湾木梯 5°C），动态生成 3 轮「热蒸 → 冷浸 → 静歇」精确分钟配比时间线、心率舒缓提示与动态 SVG 温差波形曲线；（5）草本蒸汽浇石与亚麻仪轨（#rituals）：搭配 sauna-linen-birch-ritual.webp 的编排图文，细述桦树枝轻拍、松针蒸汽浇石熏蒸与华夫格亚麻静谧歇息厅礼仪；（6）公共时段与私享木亭通票卡片（#sessions）：3 张结构化热疗通票（晨间峡湾冷浸、暮色 90 分钟冷热通票、8 人私享红雪松木亭），点击即唤起交互式预约抽屉弹窗（不含公历年份的日期窗口、时段选择器、人数选择、可选桦树枝加购项、持久化至 localStorage 的即时预约确认）+ 静谧极简页脚（[CONTACT_EMAIL]）。

- 受众：建筑美学浴场、北欧冷热交替水疗馆、精品生态度假木屋及当代康养旅宿品牌运营方。
- 目标：交付一座令人屏息、感官宁静的热疗旅宿旗舰官网，让暮色北欧建筑摄影自然过渡至实用的冷热交替规划器与预约流程。
- 调性：静谧、本源、触感丰沛、深具建筑诗意——蒸汽、清冽海水、原木红雪松与幽微北境暮光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/ibm-plex-mono (400, 500)。
  - 将全部 4 张浴场摄影图从 https://media.vibefather.ai/assets/7f020a41-9e65-4bbb-bfde-1c3b16a511ae/ 下载至 public/images/，并通过 ./images/*.webp 相对路径引用——严禁外部热链。
  - 将建筑浴室数据、冷热循环预设、草本蒸汽仪轨与通票方案集中管理于 src/content.ts；将当前预约记录持久化至 localStorage。

## 变量
- [BRAND] — 浴场名称（默认值：「森木凛汤」）。虚构的北欧桑拿浴场名称
- [FJORD_LOCATION] — 海岸坐标标签（默认值：「吕瑟峡湾栈桥 · 挪威」）。虚构的北欧水岸选址
- [HERO_HEADLINE] — 首屏编排主标题（默认值：「静谧北境水畔，温热红雪松木香。」）。沉静凝练的 10–14 字浴场主标题
- [CONTACT_EMAIL] — 礼宾预约邮箱（默认值：「bathhouse@kaldved.example」）。虚构的旅宿礼宾联系邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/nordic-timber-sauna-bathhouse 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/nordic-timber-sauna-bathhouse?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
