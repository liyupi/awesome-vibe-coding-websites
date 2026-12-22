> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 圣诞商业视频制作器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
为“[BRAND_NAME]”打造一款旗舰级商业水准的 **6 幕 60fps 圣诞促销宣传片与动态假日广告工作室**，涵盖动态开场金句“[HERO_HOOK]”、礼券口令“[OFFER_CODE]”与压轴祝福“[CLOSING_WISH]”。整体界面酷似精致的 Apple Pro-App / DaVinci 假日动效剪辑工作站（`#080A10` 广电炭黑桌面、`#121622` NLE 检查器与时间轴轨道、`#E11D48` 丝绒绯红假日冲击色、`#F5C451` 24K 动态烫金、`#10B981` 祖母绿金点缀、`#93C5FD` 北欧冰晶光泽、`#F8FAFC` 锐利广电展示白），架构拆分至 24+ 个模块化 TypeScript 文件：（1）**确定性 60fps 多幕 Canvas2D 广电动效引擎** — 全部 6 个编排幕景的每一像素均在实时 `<canvas>` 中按 `t ∈ [0, 20.0s]` 逐帧精准渲染（支持在 `16:9 电影 1920x1080` 与 `9:16 社交竖屏 1080x1920` 之间一键瞬切！）：第 1 幕（`0.0–3.2s`）金色粒子旋涡与品牌徽章亮相（`[BRAND_NAME]`）；第 2 幕（`3.2–6.8s`）Apple 风格快切动态文字踩点（`[HERO_HOOK]` 随音乐重拍干脆弹入，配细腻色差辉光与景深飘雪！）；第 3 幕（`6.8–10.8s`）3 张悬浮磨砂玻璃假日礼遇/卖点卡片以 2.5D 透视翻转并流转镜面扫光；第 4 幕（`10.8–14.2s`）流光丝带扫屏与假日数据/感恩亮点展示；第 5 幕（`14.2–17.2s`）撕开式烫金礼券揭晓（`[OFFER_CODE]`）；第 6 幕（`17.2–20.0s`）品牌标志定版与温暖散景终幕（`[CLOSING_WISH]`）；（2）**交互式专业 NLE 时间轴拖动条** — 利落的底部多轨时间轴呈现全部 6 个分色幕景块、音乐节拍刻度、可实时拖拽的播放头（`00:00.00 / 00:20.00`）、播放/暂停、循环、逐帧步进及一键跳转幕景按钮；（3）**实时文案、礼遇与奢华配色工作室** — 左侧检查器支持零延迟实时编辑 `[BRAND_NAME]`、`[HERO_HOOK]`、全部 3 张卖点/好礼卡片、`[OFFER_CODE]`、`[CLOSING_WISH]`、`4 套奢华商业配色`（`丝绒绯红`、`香槟曜石`、`北欧冰蓝`、`祖母绿金`）、`雪花与星芒密度` 以及 `画幅比例（16:9 / 9:16）`；（4）**节拍同步程序化假日电子管弦配乐** — 紧贴 20 秒时间轴播放头的清脆 Web Audio 律动雪橇铃脉冲、晶莹钢片琴琶音、温暖模拟铜管铺底、饱满强劲重拍落点及电影感转场呼啸/铃音！；以及（5）**一键音画同步 60fps `.webm` 商业视频渲染器、2x 高清封面缩略图 PNG 与 `#gift=` 项目分享链接**！

- 受众：创始人、SaaS 市场团队、电商店主、创意代理商及需要即时产出广告公司级圣诞宣传片的内容创作者。
- 目标：用画布上丝滑流畅的 Apple 发布会级动态排印震撼访客——只需改写自己的品牌名，数秒内即可渲染出真实的 20 秒 60fps 假日商业宣传片。
- 调性：高能奢华广电工艺：凌厉精准的动态排印、温暖金粉粒子扫屏、爽快踩点的节拍剪辑以及清爽专业的桌面级操控。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/fraunces (600, 700)、@fontsource/plus-jakarta-sans (500, 600, 700, 800) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中架构 24+ 个模块化 TypeScript 文件：src/engine/（easingAndMath.ts 三次贝塞尔、弹簧、smoothstep 与节拍脉冲辅助函数；palettes.ts 4 套奢华商业主题；particleLayer.ts 以时间 t 为种子的确定性雪花、金色散景与爆发尾迹，确保前后拖拽时间轴 100% 顺滑；scenes1to3.ts 第 1 幕品牌星火开场、第 2 幕快切动态踩点文字与第 3 幕环绕 2.5D 礼遇卡片；scenes4to6.ts 第 4 幕丝带亮点、第 5 幕烫金口令撕揭与第 6 幕品牌终幕；compositor.ts 统一的 16:9 / 9:16 高 DPI Canvas2D 合成器，含电影叠化与细腻胶片颗粒）、src/audio/（commercialScoreAudio.ts 时间轴同步程序化 Web Audio 假日电子管弦配乐 + 转场呼啸/铃音 + MediaStreamDestination）、src/store/（videoStore.ts 含 #gift= 项目分享编解码）、src/exporters/（renderCommercial.ts 实时 60fps MediaRecorder 音画同步 WebM 导出器 + 2x 封面缩略图 PNG）及 src/components/（NleHeader.tsx、StagePreviewCanvas.tsx、ScriptInspectorRail.tsx、MultiTrackTimeline.tsx、RenderExportModal.tsx）。
  - 首次打开即在“丝绒绯红”16:9 影院模式下丝滑自动播放（或在 6 个动态幕景间优雅循环），呈现华丽发光的动态排印、漂浮散景，以及在 6 个幕景块上平稳滑行的利落 NLE 时间轴播放头。
  - 优雅遵循 prefers-reduced-motion（自动暂停于极具表现力的幕中定格画面），确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下进行全面验证：通过时间轴跳转全部 6 幕、切换 16:9 与 9:16 竖屏画幅、切换全部 4 套商业配色、编辑品牌名与优惠码并验证画布实时刷新，同时测试渲染导出弹窗。

## 变量
- [BRAND_NAME] — 主角品牌名称（默认值：「光屿」）。贯穿全部 6 幕广告的核心品牌
- [HERO_HOOK] — 动态主标题金句（默认值：「礼赞纯粹冬日奇境」）。高冲击力 3–5 词快切踩点主标题
- [OFFER_CODE] — 假日礼券口令（默认值：「HOLIDAY30」）。在第 5 幕烫金撕揭卡片中展现的优惠码
- [CLOSING_WISH] — 终幕祝福语（默认值：「光屿工作室致以最温暖的冬日佳节祝愿」）。呈现于第 6 幕品牌定版落款
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/christmas-commercial-video-maker 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/christmas-commercial-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
