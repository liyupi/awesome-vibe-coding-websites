> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端语音聊天输入波形栏

请严格按照以下规范构建此页面。将所有 [VARIABLES] 替换为你自己的值，其余布局、配色、字体与动效规范保持不变。

## 简介
为 [BRAND] 构建一个独立、零装饰外框的「移动端语音聊天输入波形栏」交互 UI 组件，居中呈现在纯净的浅色摄影棚画布（`#F6F7F9`）之上。组件将精简的可播放语音气泡预览叠层置于可平滑形变的移动端输入胶囊上方，面向 [RECIPIENT_NAME] 的对话流，可在文本输入（配展开式「+」四宫格磨砂附件面板：图片、位置、文件、投票）与实时录音模式之间丝滑切换，内含 60fps 实时律动翡翠绿波形条、等宽录音计时器、指针跟手左滑取消珊瑚红垃圾桶锁、上滑免提锁定以及可拖拽进度播放的语音气泡预览。同时配备固定在 `fixed bottom-4 right-4` 并标记 `data-vf-stage-chrome` 的精简浮动 Controls 与 Code 胶囊。

- 目标受众：需要具备实时语音波形录制、附件面板形变与交互式音频气泡播放能力的移动端输入栏的前端工程师、移动 Web 产品团队及交互设计师。
- 核心目标：在纯净零装饰摄影棚舞台上，于首屏即呈现高辨识度的实时录音波形态与可播放语音气泡组合，支持按住说话左滑取消手势、附件发送、波形进度拖拽以及一键 TSX 源码导出。
- 视觉气质：磨砂日光精工——洁净瓷白表面、鲜明翡翠声学律动、高对比石墨灰文字与如丝般顺滑的胶囊形变。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/` 在任意静态子路径下正常运行。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中管理示例消息、预录波形振幅数组、附件面板配置以及变量绑定（[BRAND]、[RECIPIENT_NAME]、[SAMPLE_PROMPT]、[INPUT_PLACEHOLDER]）。
  - 在 `src/components/VoiceChatInputBar.tsx` 中实现独立可复用组件，使用 60fps `requestAnimationFrame` 程序化声学包络驱动实时波形条（绝不弹出浏览器麦克风权限弹窗），结合统一 Pointer Events 实现按住说话左滑取消与上滑免提锁定、弹簧胶囊形变以及点击定位播放的语音气泡。
  - 在 `src/audio.ts` 中通过 Web Audio API 纯代码合成柔和的录音起止提示音、垃圾桶取消棘轮声、发送气泡音与细腻的和声播放脉动（仅在首次用户手势后启动，可在 Controls 中开关）。
  - 在 `src/codeSnippet.ts` 中提供干净可一键复制的独立 `VoiceChatInputBar.tsx` 源码字符串，供右下角 Code 抽屉展示。

## 变量
- [BRAND] — 虚构工作台品牌名（默认：「青律声场」）。显示在 HTML `<title>` 及 Code 抽屉顶部注释中。
- [RECIPIENT_NAME] — 对话联系人姓名（默认：「林欧文」）。用于输入框占位文案与语音气泡轻量元信息。
- [SAMPLE_PROMPT] — 顶部收到的示例消息文案（默认：「试音前能把最终棚内混音备注发我一份吗？」）。展示在可播放语音气泡上方的自然对话消息。
- [INPUT_PLACEHOLDER] — 文本输入栏占位提示（默认：「发消息给林欧文...」）。在空闲文本输入状态下展示。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-voice-chat-input-waveform-bar 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你替换了变量值，请保持相同篇幅、语气与结构重写全部标题、段落、标签与示例对话；布局、配色、字体与动效规范保持不变。
请将所有文案、素材路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-voice-chat-input-waveform-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
