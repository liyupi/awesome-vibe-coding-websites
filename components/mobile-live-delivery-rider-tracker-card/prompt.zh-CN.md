> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端实时配送骑手追踪卡片组件

严格按照以下规范构建此页面。将其中的 [VARIABLES] 替换为你的目标值，其余结构、视觉与动效保持不变。

## 简介
一个纯净零多余装饰（Zero-Chrome）的独立 UI 组件展示舞台，在冷调日光浅灰（#F5F7FA）画布中央呈现 [BRAND] 移动端实时配送骑手追踪卡片组件。精雕的磨砂白卡片由上至下有机融合：带动画的建筑感 SVG 街道地图页头（包含浅色街区块面、发光翡翠绿 #10B981 已行驶轨迹弧线、沿路径顺滑移动并自动朝向的骑手标记，以及悬浮磨砂 ETA 脉冲药丸）、4 个可点击切换的履约里程碑节点（已确认、备餐中、配送中、已送达）、[COURIER_NAME] 骑手信息条（支持内联快捷留言回复与模拟隐私语音通话微交互），以及内置于卡片底部的实时进度拖曳条与模拟行驶开关。所有额外演示按钮、可复制 TSX 代码与可选署名链接均严格收纳在固定于右下角（fixed bottom-4 right-4）并带有 data-vf-stage-chrome 属性的紧凑药丸内。

- 受众：即时消费物流团队、移动端前端工程师与产品设计师，用于打造实时订单状态卡片、地图轨迹遥测标记与沉静克制的履约追踪界面。
- 目标：交付一个开箱即可交互的博物馆级实时配送骑手追踪卡片原语，涵盖顺滑 SVG 路径插值、实时 ETA 脉冲遥测、可点选四阶段履约里程碑、内联联系骑手微交互以及可复制的 React + Tailwind TSX 代码。
- 语气：清透日光磨砂质感、沉静工作台般的秩序精度、令人安心的翡翠绿物流遥测体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态 CDN 子路径部署干净可用且不含 source map。
  - 在 src/main.tsx 中本地引入 @fontsource-variable/plus-jakarta-sans 与 @fontsource/jetbrains-mono；在 Tailwind 中配置 fontFamily 的 sans 与 mono，并对 ETA 分钟数、剩余距离与进度百分比启用 font-variant-numeric: tabular-nums。
  - 将 [BRAND]、[MERCHANT_NAME]、[COURIER_NAME]、[ORDER_SUMMARY]、街道地图 SVG 几何坐标、4 个履约里程碑定义（已确认、备餐中、配送中、已送达）、快捷消息芯片、路线主题色预设以及可复制 TSX 代码模板集中维护在 src/content.ts 中。
  - 沿分段三次贝塞尔 SVG 路线曲线数学求解（或通过 SVGPathElement.getPointAtLength 配安全兜底）实时计算骑手标记的精确 (x, y) 坐标与切线航向角，确保手动拖曳与自动模拟行驶均在 60fps 下丝滑流畅且零布局抖动。
  - 在 src/lib/audio.ts 中实现轻量级 Web Audio 程序化音频合成器（在首次用户手势后延迟解锁 AudioContext），输出轻柔的节点切换滴答声、快捷消息发送气泡音、短暂隐私转接拨号提示音，以及进度抵达 100% 时的温和双音送达提示音。
  - 将页面 `<title>` 设为 '[BRAND] — 移动端实时配送骑手追踪卡片组件'，并在 index.html 中内置翡翠绿路线坐标点内联 SVG 站点图标。

## 变量
- [BRAND] — 虚构同城配送服务品牌名（默认：「瞬达快送」）。用于页面标题、无障碍 aria 标签与导出 TSX 代码的虚构同城骑手或生活服务品牌。
- [MERCHANT_NAME] — 虚构出餐商家或厨房名称（默认：「简素暖食坊」）。显示在实时状态标题下方及地图起点坐标提示中的虚构店铺名称。
- [COURIER_NAME] — 虚构骑手姓名（默认：「陆明远」）。展示在骑手信息条与内联消息/通话微交互反馈中的虚构配送员姓名。
- [ORDER_SUMMARY] — 精简订单商品摘要（默认：「共 3 件 · 暖心谷物碗套餐」）。紧邻卡片顶部 [MERCHANT_NAME] 显示的简短餐品说明。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-live-delivery-rider-tracker-card 的轻巧 "Template by VibeFather" 署名链接（默认：是；删除此行即可移除）。

下文「页面与区块」中的文案基于默认值编写。若你的变量取值不同，请按相同长度、语气与结构重写每一处标题、状态说明与快捷回复；布局、配色、字体与动效保持原规范不变。
将全部文案、坐标数据与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-live-delivery-rider-tracker-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
