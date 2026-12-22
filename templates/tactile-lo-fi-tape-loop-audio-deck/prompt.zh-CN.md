> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感 Lo-Fi 磁带循环音频台

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一款富有触感、可直接演奏的复古四轨磁带 Lo-Fi 音频机，品牌名为 [BRAND]（[CHASSIS_SPEC]，默认装入位于 [TAPE_STOCK] 上的 [DEFAULT_TAPE]）。完全通过浏览器 Web Audio API 实时合成 4 轨温暖的程序化 Lo-Fi 音乐分轨（零 .mp3/.wav 音频文件），让用户转动带动画效果的精细 SVG 磁带卷轴，调节磁带转速（Tape Speed）、抖晃率（Wow/Flutter）与温暖饱和度（Warmth）旋钮，通过 4 个开槽通道推子配合静音/独奏按钮自由混音，实时观赏双表头暖光模拟 VU 指针摆动，并将自定义磁带混音保存至 localStorage。

- 目标受众：Lo-Fi 音乐爱好者、节拍制作人、创意程序员、写作者以及工业设计硬件发烧友。
- 目标：在浏览器中即刻呈现一台令人放松、触感深厚的模拟磁带调音台，提供地道程序化 Lo-Fi 音色且无需任何音频下载。
- 调性：温暖模拟怀旧感——拉丝香槟铝面板、深色胡桃木侧板、琥珀色背光 VU 表玻璃、清晰丝印刻度标识。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/tapeAudio.ts 中实现防崩溃的纯 Web Audio API 四分轨 Lo-Fi 生成式循环音序器（第 1 轨：温暖微失谐的 Rhodes 风格电钢琴七/九和弦进行；第 2 轨：三角波低音贝斯线；第 3 轨：滤波粉红噪声雨声 + 柔和黑胶爆豆声；第 4 轨：轻柔刷鼓底鼓/边击律动），各轨经独立 GainNodes 汇入主通道 Biquad 低通磁带温暖滤波器 + 细腻 LFO 音高抖晃（Wow/Flutter）+ 驱动实时模拟 VU 指针表的 AnalyserNode——严格在首次用户交互手势时初始化，零外部音频素材
  - 在 src/content.ts 中存储 4 盘可切换的情绪磁带卡带（「午夜听雨」、「京都自习」、「晴光门廊」、「模拟漫游」）、和弦配置与机身丝印铭文，并关联 [BRAND]、[CHASSIS_SPEC]、[DEFAULT_TAPE]、[TAPE_STOCK] 与 [STUDIO_NOTE]，同时将推子混音状态与当前激活磁带持久化至 localStorage

## 变量
- [BRAND] — 磁带机品牌名称（默认：「磁环四轨-4」）。虚构的复古四轨磁带机品牌
- [CHASSIS_SPEC] — 丝印面板型号序列（默认：「MODEL PL-44 · 四轨磁带合成台」）。香槟铝边框上的微型铭文
- [DEFAULT_TAPE] — 默认装入的磁带卡带（默认：「午夜听雨 · 74 BPM」）。印在磁带外壳上的标签
- [TAPE_STOCK] — 磁带配方规格标签（默认：「二类铬带 · C-90」）。印在磁带角落的规格标记
- [STUDIO_NOTE] — 品牌下方副标题（默认：「四分轨程序化 Lo-Fi 磁带乐器」）。精炼的乐器定位语
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/tactile-lo-fi-tape-loop-audio-deck（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写每一处标题、段落、标签与画面内容——保持相同的篇幅、语气与结构。布局、色彩、字体与动效则保持与说明一致。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-lo-fi-tape-loop-audio-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
