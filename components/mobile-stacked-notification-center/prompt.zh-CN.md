> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端堆叠毛玻璃通知中心组件

严格按照以下规范构建此页面。将其中的 [VARIABLES] 替换为你的目标值，其余结构、视觉与动效保持不变。

## 简介
一个纯净零多余装饰（Zero-Chrome）的独立 UI 组件展示舞台，在柔和的薄雾雪山日光渐变背景中央呈现 [BRAND] 移动端堆叠毛玻璃通知中心组件。首次加载直接展示标志性的 4 层景深压缩半透明毛玻璃推送卡片堆叠（呈现逐层递减缩放、垂直探出偏移、24px 背景模糊以及利落的 1px 纯白高光描边）。轻点卡片堆叠即可平滑扇形展开为可交互的垂直通知列表，单条通知支持水平指针滑走消除并联动其余卡片高度回流，「全部清除」以错落弹簧级联优雅清场，内联的「触发推送」演示药丸可从上方持续生成全新虚构推送横幅。所有额外演示控制、渐变背景预设、TSX 代码导出与可选署名链接均严格收纳于固定在右下角（fixed bottom-4 right-4）并带有 data-vf-stage-chrome 属性的紧凑药丸内。

- 受众：移动端 UI 工程师、空间界面设计师与设计系统团队，用于打造通透毛玻璃通知堆叠、左右滑除物理手感与分层弹簧列表过渡。
- 目标：交付一个开箱即可交互的博物馆级毛玻璃堆叠通知中心原语，涵盖透视景深压缩、点击扇形展开、水平滑动消除、弹簧级联清场、实时模拟推送生成以及可复制的 React + Tailwind TSX 代码。
- 语气：精致通透的磨砂光学玻璃、轻盈静谧的雪山薄雾氛围、利落清脆的弹簧物理反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态 CDN 子路径部署干净可用且不含 source map。
  - 在 src/main.tsx 中本地引入 @fontsource-variable/plus-jakarta-sans 与 @fontsource/jetbrains-mono；在 Tailwind 中配置 fontFamily 的 sans 与 mono，并对通知计数与相对抵达时间标签启用 tabular-nums。
  - 将 [BRAND]、[PRIMARY_SENDER]、[PUSH_BUTTON_LABEL]、[EMPTY_LABEL]、4 条默认毛玻璃通知数据、供「触发推送」循环生成的 6 条扩展虚构告警池、3 套薄雾雪山渐变预设（Alpine Dawn、Glacier Dusk、Lavender Cloud）与可复制 TSX 代码模板集中维护在 src/content.ts 中。
  - 为每条通知横幅实现基于指针捕获的顺滑水平滑除交互（同时支持鼠标拖拽与触摸滑动，具备实时 translateX 位移、微倾角、92px 阈值提示、甩出退场动画与剩余卡片平滑弹簧回流），且不干扰垂直滚动。
  - 在 src/lib/audio.ts 中实现轻量级 Web Audio 程序化音频合成器（在首次用户手势后延迟解锁 AudioContext），输出轻盈的毛玻璃展开轻点声、清脆上扬的新推送到达提示音、柔和滑除气流声，以及「全部清除」时的错落级联扫音。
  - 将页面 `<title>` 设为 '[BRAND] — 移动端堆叠毛玻璃通知中心组件'，并在 index.html 中内置磨砂堆叠卡片内联 SVG 站点图标。

## 变量
- [BRAND] — 虚构协作套件或系统品牌名（默认：「流光设计舱」）。展示在首条推送通知与页面标题中的虚构设计协作空间名称。
- [PRIMARY_SENDER] — 首条通知主标题（默认：「原型评审已就绪」）。显示在最前方毛玻璃通知卡片上的简短 2–6 字提醒标题。
- [PUSH_BUTTON_LABEL] — 实时推送演示药丸文案（默认：「触发推送」）。位于通知堆叠正上方、用于生成全新推送横幅的紧凑按钮文案。
- [EMPTY_LABEL] — 通知清空后的空态提示（默认：「全部已处理」）。滑除或一键清空全部通知后显示的静谧短语。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-stacked-notification-center 的轻巧 "Template by VibeFather" 署名链接（默认：是；删除此行即可移除）。

下文「页面与区块」中的文案基于默认值编写。若你的变量取值不同，请按相同长度、语气与结构重写每一条推送文案与发送者名称；布局、配色、字体与动效保持原规范不变。
将全部文案、推送告警池与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-stacked-notification-center?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
