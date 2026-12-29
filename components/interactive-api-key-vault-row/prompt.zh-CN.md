> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式 API 密钥保险库行

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深邃终端炭黑画布（#080B10）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚精密开发者 API 密钥凭据卡片：采用清晰等宽掩码密钥（`[KEY_PREFIX]••••••••••••8f2a`）、顺滑加密字符乱码显隐切换（Reveal/Hide）、一键复制并平滑变身为动态翡翠绿确认胶囊、可交互权限范围芯片（「Read」「Deploy」「Webhooks」），以及利落的两步式「Rotate Key」内联确认流——确认后在浏览器中通过密码学随机数生成全新密钥并播放克制的手势解锁 Web Audio 终端蜂鸣音。音频静音开关、Controls 参数弹层（环境前缀预设、显隐时长、重置密钥）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 构建高信赖 API 凭据行与密钥管理面板的开发者工具团队、云基础设施创业公司与前端工程师。
- 核心目标：在纯粹的 `#080B10` 终端炭黑舞台中央呈现一枚凌厉利落的 API 密钥保险库卡片，让开发者可乱码解密查看掩码密钥、一键复制弹出翡翠绿确认胶囊、切换权限芯片，并通过安全的两步确认流完成密钥轮换并收获干脆的终端音频反馈。
- 整体调性：精密终端工艺、克制暗色安全极简主义、触感等宽清晰度与零视觉杂讯。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/vault.ts`、`src/lib/terminalAudio.ts`、`src/lib/keyGenerator.ts`、`src/lib/exportTsx.ts`、`src/hooks/useScrambleText.ts`、`src/hooks/useReducedMotion.ts`、`src/components/ApiKeyVaultRow.tsx`、`src/components/ScopeChipBar.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#080B10`，严禁出现覆盖视口边缘的大面积径向渐变、扫描线纹理、触边点阵网格或暗角边界。
  - 在 `src/content.ts` 中将默认 API 密钥初始化为 `[KEY_PREFIX]9k4m2x7p1q8r8f2a`，使其默认掩码形态严格显示为 `[KEY_PREFIX]••••••••••••8f2a`（当 `[KEY_PREFIX]` 为默认值 `vf_live_` 时以清晰等宽 JetBrains Mono 字面呈现 `vf_live_••••••••••••8f2a`）。严禁显示任何公历年份或绝对日历日期——仅使用相对遥测信息（如「2 分钟前使用 · 14,820 次请求 / 24h」与「Key v1」）。
  - 在 `src/hooks/useScrambleText.ts` 中实现丝滑加密字符乱码显隐切换：点击 Reveal 时将中间 12 位掩码字符在 360ms 内从左至右以等宽字符集（`0123456789abcdefxkmqp`）逐位解码锁定为真实明文密钥（点击 Hide 时反向乱码回掩码圆点），并在 `prefers-reduced-motion` 下干净即时切换。
  - 实现一键复制与动态翡翠绿确认胶囊：点击 Copy 后通过 `navigator.clipboard`（含安全兜底）复制完整有效密钥，按钮在 200ms 内平滑变形为泛着微光的翡翠绿确认胶囊（`#10B981` 边框与底色、Check 图标与「已复制」文案，持续 2.2s），同步响起利落的双音终端确认提示音。
  - 在密钥槽下方清晰排布 3 枚可交互权限范围芯片（「Read」「Deploy」「Webhooks」），默认激活 Read 与 Deploy、Webhooks 待切换，激活态点亮翡翠绿微光 LED 圆点，未激活态为柔和石墨描边，同步更新紧凑实时统计（「2 / 3 项权限已启用」），完整支持键盘焦点与 `aria-pressed` 语义。
  - 实现干脆的两步式「[ROTATE_CTA]」（「轮换密钥」）内联确认流：点击「[ROTATE_CTA]」在卡片底部平滑展开琥珀色边框内联确认条（「确认生成新密钥？旧密钥将立即失效」配「确认轮换」与「取消」按钮——严禁使用浏览器原生 alert/confirm 弹窗）。点击「确认轮换」调用 `src/lib/keyGenerator.ts` 中的 `crypto.getRandomValues` 生成全新 16 位随机后缀，触发 420ms 字符乱码刷新到新密钥、递增版本号（「Key v2」）、闪现克制的翡翠绿「刚刚轮换」状态胶囊，并播放 Web Audio 合成终端确认蜂鸣。
  - 在 `src/lib/terminalAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：打造克制的硬件终端微声效——显隐切换为轻柔 880Hz 滴答声、复制成功为 1046Hz->1318Hz 翡翠绿双音哔声、权限芯片切换为 720Hz 段落微响、点击轮换待确认时为 520Hz 琥珀提醒音、确认轮换成功为干脆的 660Hz->990Hz->1320Hz 三音终端确认蜂鸣。
  - 确保 `ApiKeyVaultRow.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构开发者基础设施品牌（默认：「密铸云」）。展示在卡片头部眉标与导出 TSX 文件头的虚构开发者平台名称。
- [KEY_NAME] — API 密钥展示名称（默认：「生产边缘部署密钥」）。该 API 密钥行的人类可读名称。
- [KEY_PREFIX] — 等宽密钥前缀（默认：「vf_live_」）。位于掩码圆点之前的简短下划线格式前缀。
- [ENVIRONMENT_LABEL] — 运行环境标签（默认：「LIVE · 主节点」）。状态 LED 旁的紧凑大写环境角标（严禁日期或年份）。
- [ROTATE_CTA] — 密钥轮换触发按钮文案（默认：「轮换密钥」）。启动两步轮换确认流的简洁按钮文案。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/interactive-api-key-vault-row（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/interactive-api-key-vault-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
