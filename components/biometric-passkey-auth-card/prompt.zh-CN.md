> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 生物识别通行密钥认证卡片组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于均一纯色深邃午夜曜石画布（#060912）之上，不带任何常驻顶栏、导航栏、营销宣传文案、侧边栏或页脚。组件展示一张高质感暗色折射玻璃无密码通行密钥（Passkey）认证卡片，包含：（1）斜切暗色半透明玻璃卡片表层（#0D1322，带顶部镜面高光细边与柔和内部极光微光——所有极光光晕严格通过 overflow-hidden 裁切于卡片内部，确保外层 #060912 摄影棚画布保持 100% 均一纯色）；（2）居中发光同心矢量 SVG 指纹与旋转光学准星验证环，实时呼应各认证阶段（切换至「Hardware Key」硬件密钥模式时平滑变形为几何无接触 FIDO 密钥徽标）；（3）利落的账户身份信息条，清晰呈现 [BRAND]、用户邮箱（[USER_EMAIL]）、本地安全隔区标签（[DEVICE_LABEL]）以及加密曲线徽章（[KEY_ALGO]）；（4）主交互触发按钮「Verify with Passkey」，点击后丝滑演进完整确定性多阶段认证编排：Scanning（发光天青色生物识别扫描光束自上而下掠过逐条点亮的指纹纹路）-> Cryptographic Handshake（浮现发光密钥握手徽章「Challenge Signed · 0x9A4F…C2E1」与 ECDSA 验签脉动）-> Emerald Verified Lock-Unlock Burst（翠绿解锁盾徽变形、双圈扩散光环、「Verified · Session Unlocked」状态与一键重放按钮）；（5）卡片内置快捷切换按钮：「Hardware Key」模式与「Simulate Retry」（触发逼真的水平阻尼抖动回弹与玫瑰红重试提示条，支持一键重验）；（6）柔和且仅由用户手势触发的 Web Audio 晶莹验证和弦音效，并将声音静音、Controls 控制浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一折叠收纳于右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：打造高信任感无密码通行密钥与 WebAuthn 登录体验的安全工程师、SaaS 产品设计师、金融科技构建者与前端开发者。
- 核心目标：在均一深邃午夜曜石摄影棚舞台上，以真实可复用的弹窗尺寸聚焦呈现一张标志性暗色折射玻璃生物识别 Passkey 认证卡片，让访客完整体验扫描 -> 密钥握手 -> 翠绿解锁的流畅编排，切换硬件密钥与重试状态并一键复制干净 TSX 代码。
- 视觉调性：通透克制的暗色光学安全美学——深邃午夜基调、严格收敛于玻璃内部的极光折射、精细触感反馈与令人安心的翠绿验证解锁。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/auth.ts、src/lib/passkeyAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/BiometricPasskeyCard.tsx、src/components/OpticFingerprintRing.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 严格保持外层视口为 100% 均一纯色 #060912，卡片外部严禁出现任何背景渐变或径向光晕！所有折射极光柔光层（柔和天青蓝 #38BDF8 与鸢尾紫 #818CF8 / 翠绿 #10B981 径向光晕）必须通过 overflow-hidden 严格限制在居中玻璃卡片内部，既保证智能镜头边缘识别到纯净 #060912 背景，又让玻璃卡片本体呈现丰润通透的光影折射。
  - 将 OpticFingerprintRing.tsx 精雕为 164x164 内联 SVG 视觉核心：包含同心发光光学准星弧与微刻度线、在扫描期间通过 stroke-dashoffset 逐段点亮的原创几何矢量指纹脊线、扫描态平滑上下掠过的激光扫描光带、切换至「Hardware Key」模式时的几何 FIDO 硬件令牌与无接触波纹徽标，以及进入「verified」态时的翠绿扩散光环与解锁盾徽爆发。
  - 在 BiometricPasskeyCard.tsx 中实现定时器清理完备的确定性状态机，支持「ready | scanning | handshake | verified | retry」五种状态与「passkey | hardware」两种方式：点击「Verify with Passkey」（硬件模式下为「Tap Hardware Key」）按序流转：ready -> scanning（1050ms 生物扫描波与指纹脊线逐段点亮）-> handshake（800ms 密钥握手徽章展示「Challenge Signed · 0x9A4F…C2E1」及 ECDSA 验签脉冲）-> verified（翠绿解锁爆发、「Session Unlocked」状态胶囊，主按钮变为「Verified — Verify Again」随时一键重放）。点击「Simulate Retry」先运行 480ms 短扫描，随即触发平滑水平阻尼抖动进入「retry」态（「Verification timed out — try again」配玫瑰红光晕）并支持即时点击重试。
  - 在 src/lib/passkeyAudio.ts 中以纯 Web Audio API 合成柔润晶莹音效（零外部音频文件，严格在用户直接指针/键盘手势内创建 AudioContext）：扫描开始时的轻盈上扬光学微响、密钥握手时的清脆加密滴答、验证解锁时的和谐翠绿三和弦晶莹提示音，以及模拟重试时的柔和低沉双拍轻闷音，遵循 data-vf-stage-chrome 静音开关与 prefers-reduced-motion。
  - 保持 src/components/BiometricPasskeyCard.tsx、OpticFingerprintRing.tsx 与 passkeyAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可导出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（BiometricPasskeyCard.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 卡片顶部身份区显示的虚构安全空间或金库品牌名（默认值：「子午密钥库」）。简短虚构安全/SaaS 品牌名，绝不使用真实认证厂商商标。
- [USER_EMAIL] — 通行密钥身份胶囊中展示的虚构用户账户邮箱（默认值：「maya.lin@meridian.dev」）。归属虚构空间的演示邮箱。
- [DEVICE_LABEL] — 账户下方展示的本地认证器安全隔区描述（默认值：「本地安全隔区」）。通用安全隔区名称，不含操作系统或硬件厂商商标。
- [KEY_ALGO] — 认证过程中展示的加密签名曲线徽章（默认值：「ECDSA P-256」）。不含日期的标准密码学算法标识。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/biometric-passkey-auth-card 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、认证阶段说明与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
