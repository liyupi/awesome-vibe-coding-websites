> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端触感竖向玻璃音量亮度滑块 HUD

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端触感竖向磨砂玻璃音量与亮度滑块 HUD 组件，居中陈列于氛围感柔和折射岩灰渐变舞台。内置两枚厚实磨砂玻璃竖向胶囊滑块，支持 0% 与 100% 边界体积守恒橡皮筋拉伸回弹、连续形变的自定义内联 SVG 太阳与扬声器图标、按刻度映射音高的本地 Web Audio API 轻触音效、随亮度联动的环境背光响应以及清晰等宽实时百分比读数。

- 目标受众：打造具备真实物理拖拽手感的触感玻璃控制原语的交互设计师、移动端 UI 工程师与设计系统团队。
- 核心目标：以舒展陈列比例呈现单一可复用的触感竖向磨砂玻璃 HUD 组件，兼具真实橡皮筋过拉物理、动态 SVG 图标形变、音高映射 Web Audio 刻度音与一键代码复制。
- 语气风格：触感细腻、光学通透、工业级精密、顺滑克制而富有表现力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/space-grotesk` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（品牌名、滑块标签、初始百分比档位、快捷场景预设与折射背景主题）集中维护在 `src/content.ts`。
  - 将纯 Web Audio API 音高映射刻度滴答与过拉触底低沉闷响合成逻辑独立封装在 `src/lib/sound.ts`，且仅在用户首次手势后解锁。
  - 在 `src/components/MorphingHudIcons.tsx` 中构建自定义动态 SVG 太阳与扬声器图标，在 `src/components/GlassVerticalSlider.tsx` 中构建竖向橡皮筋玻璃滑块原语，在 `src/components/TactileHudStage.tsx` 中构建双滑块 HUD 组合，在 `src/components/StageControls.tsx` 中构建悬浮 Controls/Code 胶囊。

## 变量
- [BRAND] — HUD 硬件控制系统名（默认：「声光舱」）。精炼展示于 HUD 微型顶栏的虚构声学/光学控制系统名称。
- [BRIGHTNESS_LABEL] — 左侧滑块标签（默认：「屏幕亮度」）。显示在竖向亮度玻璃滑块下方的简洁两词标签。
- [VOLUME_LABEL] — 右侧滑块标签（默认：「音频输出」）。显示在竖向音量玻璃滑块下方的简洁两词标签。
- [INITIAL_BRIGHTNESS] — 初始亮度百分比（默认：「76」）。页面加载时屏幕亮度玻璃滑块的初始整数档位（0-100）。
- [INITIAL_VOLUME] — 初始音量百分比（默认：「68」）。页面加载时音频输出玻璃滑块的初始整数档位（0-100）。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-tactile-volume-brightness-hud（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-tactile-volume-brightness-hud?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
