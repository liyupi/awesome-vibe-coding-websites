> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 极简空间智能家居应用

请严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你的自定义内容，其余视觉、架构与交互细节保持不变。

## 简介
为「[APP_BRAND]」构建一座瑞士工业极简主义风格的 **3D 空间智能家居移动端应用展示站**，用于为住户「[RESIDENT_NAME]」掌控住宅「[HOME_NAME]」（初始目标室温 `[TARGET_TEMP]°C`）。整体配色承袭博朗（Braun）与瑞士建筑纯粹美学（`#ECEAE4` 哑光石材摄影棚展台底色、`#FAF9F6` 哑光陶瓷应用表面、`#141517` 利落曜石黑主墨色、`#E85D04` 国际安全橙旋钮指针与制热激活色、`#0EA5E9` 冷气流与高色温日昼蓝、`#16A34A` 实时光伏盈余绿）。工程拆分为 22+ 个模块化 TypeScript 文件：（1）**桌面端拟真手机展台 + 移动端原生无边框全屏**——在 1440x900 桌面端，将精致的拉丝钛金属交互式智能手机（`390x800`）居中陈列于温润雪花石建筑展台之上，左右两侧分列两块克制利落的伴随控制面板（「全屋快捷场景」+「实时 3D 热力/光照遥测」及「浅色/深色应用皮肤」切换）；在 390x844 移动端，彻底去除多余外框浪费，以无边框（edge-to-edge）原生形态全屏渲染应用；（2）**内嵌式实时 3D 建筑户型图（Three.js + Canvas2D 降级方案）**——「空间」标签页上半区呈现一座锐利清晰、支持自由旋转的等轴测 3D 公寓建筑模型，内含 5 个可点选房间（「挑高客厅」「工作室」「主卧」「厨房」「露台」）；轻点任意房间即可开关其真实的 3D 暖色点光源照明并联动亮度滑块，或切换「热力视图」按温度区间为各房间着色；（3）**4 个完整可交互移动端标签页**——「空间」（3D 户型图 + 房间灯光/窗帘快捷胶囊）、「气候」（支持指针拖拽的精密**阻尼旋钮温控盘**，提供实时 `°C` 读数、湿度与空气质量 AQI，搭配**昼夜节律色温轮盘 `2200K–6500K`**）、「能源」（动态实时「光伏 → 储能电池 → 家庭负载」kW 功率流向示意图 + 分时能耗柱状图）以及「场景」（4 套触感利落的一键全屋自动化方案：「晨间清朗」「专注办公」「暖光影院」「离家节能」——点击任一场景即可同步改变 3D 户型灯光、目标室温与色温！）；（4）**拟真 Web Audio 机械触感微响**——旋转温控拨盘时同步触发纯正的瑞士机械棘轮刻度微响，切换房间照明时发出清脆利落的继电器吸合声！

- 受众：移动端产品设计师、智能家居硬件创业团队、IoT 创始人以及追求极致克制与触感工艺的开发者。
- 目标：呈现一款辨识度极高的瑞士极简智能家居移动端应用，让内嵌 3D 户型模型与旋钮温控器都具备真实可触的精密工业质感。
- 语气风格：瑞士建筑级精密美学：哑光陶瓷般通透的视觉层次、国际安全橙色旋钮精度、拟真机械棘轮触感与零冗余的克制界面。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 配置 `vite.config.ts`，设置 `base: './'` 与 `build: { sourcemap: false }`，并将 `three` 拆分为独立的 vendor chunk。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/space-grotesk`（500、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将 22+ 个模块化文件有序组织至以下目录：`src/store/`（`homeStore.ts` 管理 5 个房间的电源/亮度/色温/温度状态、4 套全屋场景、能源遥测数据及浅色/深色应用皮肤）、`src/spatial/`（`Floorplan3D.tsx` 可旋转 Three.js 五室极简公寓模型，支持分房间动态色温灯光、热力图 Shader 模式、光线投射房间拾取及 Canvas2D 降级渲染）、`src/audio/`（`tactileHomeAudio.ts` 旋钮棘轮刻度滴答声与灯光继电器清脆吸合声）以及 `src/components/`（`PhoneFrameShowcase.tsx`、`SpacesTab.tsx`、`ClimateRotaryDial.tsx`、`KelvinWheel.tsx`、`EnergyFlowTab.tsx`、`ScenesTab.tsx`、`CompanionTelemetryPanels.tsx`）。
  - 页面加载后默认停留在「空间」标签页，手机机身内立即呈现发光且可自由旋转的 3D 建筑户型图（默认点亮 3 个房间的温暖灯光），下方排列房间控制卡片，桌面端左右两侧同步展示实时场景与遥测伴随面板。
  - 确保零控制台报错、零公历年份、零真实智能家居品牌商标、零 `<a href='./'>` 链接。

## 变量
- [APP_BRAND] — 智能家居应用品牌（默认：「澄境智家」）。虚构的瑞士极简主义智能家居中控品牌
- [HOME_NAME] — 住宅空间名称（默认：「苏黎世 04 号阁楼」）。显示在应用顶栏的公寓住宅名称
- [RESIDENT_NAME] — 住户称呼（默认：「林叙」）。虚构的屋主姓名
- [TARGET_TEMP] — 初始目标温度（默认：「21.0」）。旋钮温控器默认的摄氏度设定值
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/minimalist-spatial-smart-home-app（默认：开启；如需移除请删除此行）

「页面与区块」中的示例文案均按上述默认值编写。如果你替换了自定义变量值，请按相同的篇幅、语气与结构重写每一处标题、段落、标签与画面文字；布局、色彩、字体与动效保持原规范不变。
请将所有文案、素材路径与链接统一集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
