> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 播客与音频播放器 App

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [LISTENER_NAME] 打造一款午夜深梅紫调性的移动优先响应式播客与音频收听 PWA（[BRAND]），主打节目「[FEATURED_SHOW]」，内置真实 Web Audio 合成演示音频播放引擎。移动端（<768px）采用 4 标签底部导航栏（现在收听、资料库、发现、待播队列）+ 常驻底部迷你播放器 + 可上拉展开的全屏「正在播放」抽屉；桌面端则自适应展开为左侧导航边栏 + 中央收听内容画布 + 常驻右侧「接下来播放」队列面板。严禁套用虚假手机外壳边框。

- 受众：播客听众、声音叙事创作者，以及希望推出跨手机与桌面端网页收听伴侣的独立媒体团队。
- 目标：零外部音频文件、零后端依赖，即可提供真实可交互的音频播放、章节跳转、队列拖拽排序与节目探索体验。
- 调性：温润、夜色感、触感细腻、录音室匠造的编排音频美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将全部 6 张风格统一的播客封面 WebP 艺术图下载至 public/images/，并通过 ./images/... 相对路径引用。
  - 在 src/audio/synthEngine.ts 中实现纯净的 Web Audio API 合成器引擎，生成柔和氛围和弦与律动录音室脉冲包络，实时响应播放/暂停、进度拖拽、倍速调节（0.75x–2.0x）与音量变化，并在用户点击时优雅唤醒 AudioContext。
  - 将节目订阅状态、单集书签收藏、待播队列顺序、播放倍速与睡眠定时偏好持久化至 localStorage。

## 变量
- [BRAND] — 播客应用名称（默认值：「织声电台」）。虚构的播客 PWA 名称
- [LISTENER_NAME] — 听众昵称（默认值：「林知秋」）。虚构听众个人资料问候名
- [FEATURED_SHOW] — 精选主打播客（默认值：「信号与手艺」）。「现在收听」中重点呈现的旗舰节目
- [DEFAULT_SPEED] — 默认播放倍速（默认值：「1.0x」）。初始播放倍速标签
- [QUEUE_TAGLINE] — 应用副标语（默认值：「聚焦设计、城市与声音的独立之声」）。顶栏简短编排副标题
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/podcast-audio-player-app 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/podcast-audio-player-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
