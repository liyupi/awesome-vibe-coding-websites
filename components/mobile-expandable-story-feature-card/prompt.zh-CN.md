> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端可展开专题故事推荐卡片组件

严格按照以下规范构建此页面。将其中的 [VARIABLES] 替换为你的目标值，其余结构、视觉与动效保持不变。

## 简介
一个纯净零多余装饰（Zero-Chrome）的独立 UI 组件展示舞台，在清透日光浅灰（#F5F7FA）画布中央呈现 [BRAND] 移动端可展开专题故事推荐卡片组件。在其标志性的收起态竖版卡片中，精雕的 rounded-[30px] 杂志感推荐卡融合了原创多层几何矢量主视觉艺术、宽字距 [STORY_KICKER] 眉标、醒目展示大标题 [STORY_HEADLINE]，以及底部磨砂玻璃应用聚焦条——呈现 [BRAND]（[APP_CATEGORY]）的原创几何徽标与可从「获取（GET）」变形为环形进度条再切换为「打开（OPEN）」的交互药丸按钮。轻点卡片即可借助共享元素弹簧几何平滑展开为完整的可滚动专题故事弹层，内置利落的关闭按钮、垂直橡皮筋下拉手势关闭物理、三栏评分与规格条、精选专题亮点卡片以及可交互分享药丸。所有额外演示开关、可复制 TSX 代码与可选署名链接均严格收纳于固定在右下角（fixed bottom-4 right-4）并带有 data-vf-stage-chrome 属性的紧凑浮动药丸内。

- 受众：移动端前端工程师、编辑型产品设计师与设计系统构建者，用于打造共享元素卡片至详情页过渡动效与磨砂玻璃消费级精选卡片。
- 目标：交付一个开箱即可交互的博物馆级可展开专题故事卡片原语，具备共享元素弹簧展开、交互式下拉关闭、可变形 GET 行动药丸、原创几何矢量主视觉与可复制的 React + Tailwind TSX 代码。
- 语气：清透日光下的杂志编辑克制感、浓郁几何光学玻璃层次、顺滑细腻的消费级触感工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态 CDN 子路径部署干净可用且不含 source map。
  - 在 src/main.tsx 中本地引入 @fontsource-variable/plus-jakarta-sans、@fontsource/instrument-serif（400 常规与斜体）以及 @fontsource/jetbrains-mono；在 Tailwind 中配置 fontFamily 的 sans、editorial（Instrument Serif）与 mono。
  - 将 [BRAND]、[STORY_KICKER]、[STORY_HEADLINE]、[APP_CATEGORY]、主视觉配色预设（Cobalt Dawn、Amber Dusk、Emerald Mist）、专题正文段落、三栏评分指标、交互亮点卡片与可复制 TSX 代码片段集中维护在 src/content.ts 中。
  - 在展开的专题弹层上实现基于指针驱动的平滑下拉关闭手势：当滚动条位于顶部（scrollTop <= 0）时，向下拖拽触发阻尼位移、渐进缩放（1 -> 0.88）与圆角收紧；下拉超过 96px 松手即弹回至收起态竖版卡片。
  - 在 src/lib/audio.ts 中实现轻量级 Web Audio 程序化音频合成器（在首次手势后延迟解锁 AudioContext），输出柔和按压触感轻点声、轻盈弹簧展开气流音、温和收起滴答声，以及 GET 药丸变为 OPEN 时的上扬完成提示音。
  - 将页面 `<title>` 设为 '[BRAND] — 移动端可展开专题故事推荐卡片组件'，并在 index.html 中内置钴蓝光学棱镜内联 SVG 站点图标。

## 变量
- [BRAND] — 虚构精选应用名称（默认：「声域旷野」）。展示在磨砂聚焦条与专题故事弹层中的虚构创意或专注类应用名。
- [STORY_KICKER] — 简短编辑眉标（默认：「编辑精选」）。显示在主标题上方的 2–4 字推荐眉标。
- [STORY_HEADLINE] — 精选专题主标题（默认：「用空间声场雕琢静谧专注」）。叠印在几何矢量主视觉之上的精炼编辑标题。
- [APP_CATEGORY] — 简短应用品类副标（默认：「环境声景工坊」）。位于磨砂应用条中 [BRAND] 下方的短分类描述。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-expandable-story-feature-card 的轻巧 "Template by VibeFather" 署名链接（默认：是；删除此行即可移除）。

下文「页面与区块」中的文案基于默认值编写。若你的变量取值不同，请按相同长度、语气与结构重写每一处标题、段落、评分指标与高亮卡片；布局、配色、字体与动效保持原规范不变。
将全部文案、配色预设与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-expandable-story-feature-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
