> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感长按确认动作按钮组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于通体一致的哑光深炭黑纯色画布（#0D0F13）之上，不带任何常驻顶栏、导航栏、营销文案、侧边栏或页脚。组件呈现一组精密数控质感的长按确认操作集群，包含：（1）三档分段式操作预设切换条（「清除缓存」「金库划转」「发布版本」），实时展示逼真目标资源遥测信息（[PURGE_TARGET]、[VAULT_TARGET]、[RELEASE_TARGET]）；（2）精密加工感长按确认胶囊按钮，支持指针/触控长按与空格键（Spacebar）长按（默认时长 [HOLD_SECONDS]s），同步驱动内联 SVG 环形进度圈与内部定向光带填充进度，在 65% 至 100% 区间渐进触发克制的微震张力曲线，抵达 100% 时利落变形为确认锁定态（「已确认 · 快照已清除」「已确认 · 金库已划转」「已确认 · 版本已发布」）并附带一键「撤销」重置按钮，中途松手则顺滑阻尼回弹归零；（3）仅在用户直接手势触发下合成的纯 Web Audio 声音反馈，长按过程伴随柔和递增的谐波张力嗡鸣，锁定瞬间触发清脆双段机械锁扣声。静音切换、Controls 参数浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳在右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：为开发者控制台、云基础设施面板与金融科技应用构建高风险操作确认流程的设计工程师、前端开发者与产品设计师。
- 核心目标：在均一哑光深炭黑摄影棚画布上，以真实可复用的 UI 尺寸聚焦呈现一款博物馆级触感长按确认组件集群，吸引访客即刻体验长按确认、切换预设并复制干净的 TSX 代码。
- 视觉调性：精密数控暗黑工业美学——触感扎实、克制利落、高对比度且富有机械确认快感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/action.ts、src/lib/tactileAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/HoldConfirmCluster.tsx、src/components/HoldPillButton.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 严格使用 requestAnimationFrame 配合 performance.now() 循环驱动长按进度（严禁采用无法在中途顺滑回退的纯 CSS 过渡）：通过指针/触控或空格键按住时在所选时长（默认 [HOLD_SECONDS]s = 1200ms）内将进度从 0 平滑推进至 1；提前松手则在约 260ms ease-out 内平滑阻尼回退归零，使取消操作具自然物理回弹感。
  - 在精密长按胶囊内部同步联动双路视觉进度指示：（a）左侧操作图标外围 36px 锐利 SVG 环形进度圈（strokeDashoffset 0..100%）；（b）沿胶囊内部从左至右平滑推进的半透明定向光带填充，前沿配 1.5px 亮光细边线。
  - 在 65% 至 100% 长按进度区间施加克制而真实的微震张力曲线：计算平滑高频正弦 x/y 位移，从 65% 处的 0px 渐进放大至 99% 处的水平 +/-1.6px 与垂直 +/-0.7px，抵达 100% 瞬间干脆归零并触发短暂缩放机械顿挫（0.985 -> 1.015 -> 1.0）与翠绿/主题色确认环脉冲闪光；完整遵循 prefers-reduced-motion 与 Controls 中的张力微震开关。
  - 在 src/lib/tactileAudio.ts 中以纯 Web Audio API 合成过程式触觉音效（零外部音频文件，严格仅在用户直接指针/键盘手势内初始化）：按下瞬间轻柔低频机械开关闷响、随实时进度平滑攀升的双振荡器滤波谐波张力嗡鸣（约 135Hz 柔和滑升至 340Hz，中途松手快速淡出）、100% 锁定时的清脆双段机械锁扣滴答加温暖协和确认和弦，以及切换预设或点击撤销时的细微刻度轻响，全面服从静音开关。
  - 保持 src/components/HoldConfirmCluster.tsx、HoldPillButton.tsx 与 tactileAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可输出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（HoldToConfirmButton.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 页面标题与导出 TSX 注释中的虚构平台名（默认值：「隼云控制台」）。简短虚构开发者基础设施名称（不渲染为顶部导航栏）。
- [PURGE_TARGET] — 「清除缓存」预设的目标资源标识（默认值：「edge-prod-eu · 4.8 GB」）。显示在紧凑遥测栏中的简短等宽目标标识。
- [VAULT_TARGET] — 「金库划转」预设的目标资源标识（默认值：「escrow-key-09 · 14,200 CR」）。选中「金库划转」时展示的紧凑等宽金库目标。
- [RELEASE_TARGET] — 「发布版本」预设的目标资源标识（默认值：「v4.8.0-rc3 · 12 区域」）。选中「发布版本」时展示的紧凑等宽发布目标。
- [HOLD_SECONDS] — 默认长按确认持续时长（秒）（默认值：「1.2」）。介于 0.8 至 1.8 之间的十进制秒数。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/tactile-hold-to-confirm-action-button 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、预设配置与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 配色方案
- 哑光摄影棚炭黑 `#0D0F13` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或纹样干扰
- 阳极氧化机壳板岩灰 `#151820` — 紧凑精密操作确认集群外壳底面，配细微顶部镜面高光边
- 凹槽轨道曜石黑 `#0B0D11` — 分段式预设切换器凹槽底轨与内嵌按键提示徽章底色
- 数控胶囊石墨灰 `#1C2029` — 静止态长按确认胶囊按钮主底面与精密倒角边框
- 钛金细线描边 `#2A303C` — 集群外壳、胶囊外缘与右下角舞台控件条的 1px 结构描边
- 钨白高对比主字 `#F4F6FA` — 高对比度按钮主文案、当前激活预设文字与确认态状态文本
- 精钢次级灰 `#8B93A6` — 目标资源遥测元数据、未选中预设标签与键盘提示微文案
- 警戒朱砂橙 `#F97316` — 「清除缓存」预设的环形进度圈、定向光带前沿与高危状态灯主色
- 金库遥测青蓝 `#38BDF8` — 「金库划转」预设的环形进度圈、定向扫描填充与活跃状态点主色
- 锁止确认翠绿 `#10B981` — 确认变形锁定态外环、对勾徽标、「发布版本」主色与锁止验证辉光

### 字体排版
- 长按主按钮操作标签与确认锁定态文案：Space Grotesk (OFL)，字重 500/600/700
- 预设切换标签、撤销按钮与 Controls 浮层选项：Inter (OFL)，字重 400/500/600
- 目标资源标识、实时长按百分比、键盘键帽徽章与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距与比例：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #0D0F13 上将单一精密触感操作确认集群严格置于视觉正中，四边保留充裕的哑光炭黑画廊留白。在 1440x900 桌面端，居中集群保持真实可复用的 UI 尺寸：宽 432px（max-w-[432px]）、内边距 20px，自上而下依次排布 40px 高三档分段预设栏、28px 单行目标遥测栏以及 64px 高通栏精密长按确认胶囊按钮（集群总高约 206px），为卡片缩略图与实时交互留出干净利落的画幅。在 390x844 移动端，集群在 calc(100vw - 24px) 内自适应缩放，预设项、长按胶囊与撤销按钮均保持 >=44px 触控目标且 0px 横向溢出。右下角舞台控件严格距边 16px（bottom-4 right-4）。
- 圆角规范：精密倒角集群外壳 24px 圆角，分段式预设切换轨道与滑动指示胶囊 9999px 全圆角，精密长按确认胶囊按钮与行内撤销按钮 9999px 全圆角，内嵌 SPACE 键帽徽章 6px 圆角，右下角舞台控件胶囊 9999px 全圆角，Controls 浮层 16px 圆角，Code 抽屉左侧 14px 圆角。
- 动效：滑动分段预设指示胶囊：在「清除缓存」「金库划转」与「发布版本」间切换时，数控质感高亮滑块在 220ms cubic-bezier(0.22, 1, 0.36, 1) 下顺滑平移，并柔和交叉淡变目标元数据与主题色系。
- 动效：双通道 60fps 长按进度推进：通过指针或空格键按住胶囊时，内部半透明光带配 1.5px 亮光前沿从 0% 平滑扫至 100%，与左侧图标外围 36px SVG 环形进度圈严格同步。
- 动效：微震张力曲线：在 65% 至 100% 长按进度区间，克制的高频微震动逐步积蓄触觉张力（水平振幅渐增至 +/-1.6px），抵达 100% 时干脆锁止并呈现细腻的 0.985 -> 1.015 -> 1.0 机械顿挫。
- 动效：阻尼弹性回退：未满 100% 提前松手时，环形进度圈与内部定向光带在约 260ms ease-out 内丝滑回缩归零，取消体验从容可控。
- 动效：确认态变形与撤销重置：到达 100% 后左侧图标平滑变形为动态绘制的 SVG 对勾，迸发清晰环形脉冲光环，胶囊切换至锁定确认态（「已确认 · 快照已清除」）并显现行内「撤销」重置按钮。
- 动效：手势门控 Web Audio 张力与锁止音效：柔和递增的谐波嗡鸣实时跟随长按百分比，在 100% 瞬间落定为清脆双段机械锁扣声与轻盈和弦，遵循静音开关与 prefers-reduced-motion。
- 视觉资产：100% 代码精密渲染的数控硬件级 UI 几何、锐利自定义内联 SVG 环形进度圈与动态确认对勾、精细顶部镜面高光阴影以及 Lucide 矢量图标（零照片、零第三方商标、零外部网络资源）。

## 页面与区块
### [BRAND] — 触感长按确认动作按钮组件（`index.html`）
1. **哑光炭黑纯色摄影棚舞台** — 全视口均一纯色哑光深炭黑画布（#0D0F13），零顶部导航栏、零页面标题或营销宣传语、零侧边栏、零页脚。将单一精密数控质感长按确认操作集群严格居中于视口视觉核心。
   布局：min-h-[100dvh] w-full bg-[#0D0F13] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative。
   动效：静止均一纯色 #0D0F13 背景画布，无干扰性的环境光斑或背景动画。
2. **分段式动作预设切换条与目标遥测栏** — 紧凑嵌于阳极氧化深炭黑集群外壳顶部（#151820 机身、1px #2A303C 细描边、细腻顶部镜面内高光）。内置凹槽三档胶囊轨道（#0B0D11），支持一键切换三项真实高风险动作：（1）「清除缓存」（默认激活，警戒朱砂橙 #F97316 主色，目标「[PURGE_TARGET]」，风险标签「不可逆」，确认文案「已确认 · 快照已清除」）；（2）「金库划转」（金库青蓝 #38BDF8 主色，目标「[VAULT_TARGET]」，风险标签「需签名」，确认文案「已确认 · 金库已划转」）；（3）「发布版本」（确认翠绿 #10B981 主色，目标「[RELEASE_TARGET]」，风险标签「生产环境」，确认文案「已确认 · 版本已发布」）。预设轨道正下方为精炼单行等宽遥测条，展示微光状态 LED 圆点、当前目标资源串以及实时等宽长按读数（静止时显示「长按 1.2s」、按住时跳动显示「0%–100%」、完成后显示「已锁定」）。
   布局：集群外壳采用 w-full max-w-[432px] rounded-[24px] border border-[#2A303C] bg-[#151820] p-5 shadow-[0_24px_60px_-20px_rgba(0,0,0,0.75),inset_0_1px_0_rgba(255,255,255,0.06)]。预设轨道采用 relative grid grid-cols-3 rounded-full bg-[#0B0D11] p-1 border border-[#222733]。遥测条采用 mt-4 mb-3 flex items-center justify-between gap-2 px-1 text-[11px] font-mono。
   动效：220ms 丝滑滑动高亮指示胶囊，联动主题色渐变过渡与轻柔机械切换刻度音。
3. **精密数控长按确认胶囊按钮** — 标志性触感确认主控件（高 64px、全圆角胶囊、数控石墨灰 #1C2029 机身配精密内高光与细线倒角边），同时支持指针/触控长按与空格键长按（桌面端右侧配精致内嵌「SPACE」键帽提示）。左侧内置 36px SVG 环形进度圈包裹当前预设图标，内部叠合同步推进的全胶囊定向扫描填充与 1.5px 亮光前沿，居中呈现清晰锐利的 Space Grotesk 主标签（静止态「长按清除缓存」-> 按住中「继续按住…」-> 满 100% 变形为「已确认 · 快照已清除」）。抵达 100% 后按钮锁入翠绿描边确认态并播放动态 SVG 对勾，同时在确认文案旁显现利落的行内「撤销」按钮，一键即可重置回待触发态（点击撤销或切换预设均即时恢复）。按钮正下方配一行极致凝练的微提示：「长按按钮或空格键 · 1.2s」（按住时变为「提前松手可取消」，锁定后变为「操作已锁定 · 点击撤销重置」）。
   布局：Relative w-full h-[64px] rounded-full border border-[#2F3644] bg-[#1C2029] px-3.5 flex items-center justify-between gap-3 select-none touch-none overflow-hidden shadow-[0_10px_28px_-10px_rgba(0,0,0,0.65),inset_0_1px_0_rgba(255,255,255,0.08)]。
   动效：60fps requestAnimationFrame 驱动的双通道环形与扫描进度填充、65%–100% 克制微震张力曲线、满格锁止机械顿挫加环形脉冲光闪、260ms 阻尼松手回弹以及手势门控上升谐波 Web Audio 嗡鸣与机械锁扣声。
4. **右下角舞台悬浮胶囊条（data-vf-stage-chrome）** — 严格固定于视口右下角，外层固定包装容器必须携带精确的 HTML 属性 data-vf-stage-chrome。仅渲染一条极简烟熏炭黑胶囊条（高 38px，1px #2A303C 描边，bg-[#151820]/95 backdrop-blur-md），内含三个由 1px 细线分隔的触发器：（1）声音静音/开启图标按钮（Volume2/VolumeX 同步控制 Web Audio）；（2）「Controls」控制浮层按钮（SlidersHorizontal 图标）；（3）「Code」代码抽屉按钮（Code2 图标）。首屏默认折叠，并在卡片缩略图与悬停预览视频中通过 data-vf-stage-chrome 自动隐藏。
   布局：外层包装容器携带 data-vf-stage-chrome 并固定定位在 fixed bottom-4 right-4 z-30。
   动效：140ms 利落悬停高光与按压微缩反馈。
5. **悬浮控制面板与可复制 TSX 代码抽屉** — 两个面板均归属 data-vf-stage-chrome 包装容器内且初始折叠隐藏。点击「Controls」在角落胶囊条正上方弹出精致深色浮层，提供：（1）长按时长分段切换（「0.8s」「1.2s」「1.8s」）；（2）张力微震模式（「细微」「清脆」「关闭」）；（3）舞台底色切换（「炭黑 #0D0F13」「曜石 #07090C」「石墨 #131720」）；（4）快捷动作（「模拟长按」自动平滑演示 1.2s 完整长按确认过程，「重置」恢复静止待命态）。点击「Code」从右侧滑出深色代码抽屉，展示干净解耦、自包含、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（HoldToConfirmButton.tsx，同步反映当前时长与预设配置），配有一键「复制 TSX」按钮与即时「已复制 TSX」反馈。
   布局：Controls 浮层采用 fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#2A303C] bg-[#151820] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.8)]。Code 抽屉采用 fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#252A36] bg-[#0B0D12] text-[#F4F6FA]；两者均支持按 Escape 键或点击外部区域关闭。
   动效：Controls 浮层 180ms 淡入微缩放；Code 抽屉 240ms 从右侧平滑滑出。

## 素材
- icon：在 HoldPillButton.tsx 中手绘锐利内联 SVG 环形进度圈与动态锁定对勾，外加通过 npm 本地安装的 lucide-react（ISC 协议）提供操作徽标与舞台控件图标（Flame、ShieldAlert、KeyRound、Rocket、Check、RotateCcw、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Play、X）。
- font：在 src/main.tsx 中通过 @fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1) 与 @fontsource/jetbrains-mono (OFL-1.1) 本地自托管加载，零外部 CDN 链接。

## 禁忌事项
- 严禁在右下角外层固定悬浮控件容器（固定于 bottom-4 right-4、距边 16px）上遗漏精确的 HTML 属性 data-vf-stage-chrome。
- 严禁在摄影棚舞台上渲染任何常驻顶部导航栏、页面大标题、营销段落、侧边栏、常驻工具栏或页脚。
- 严禁在默认 #0D0F13 哑光炭黑摄影棚画布底面铺设背景渐变、聚光灯、网格或环境径向辉光，外层画布必须保持严格均一的纯色 #0D0F13。
- 严禁在实时演示界面中渲染任何「VibeFather」或「Template by VibeFather」署名文本、徽章或外链——此纯净舞台独立组件直接省略 [CREDIT] 渲染。
- 严禁在文案、图标或预设中使用任何真实品牌商标、Logo 或高辨识度商用硬件外观轮廓。
- 严禁在可见界面文案中显示任何公历年份或日期。
- 严禁在 HTML、CSS、JS 或 Code 抽屉导出的 TSX 代码字符串中包含任何外部 CDN 网址、Google Fonts 链接、第三方脚本链接或外部音频文件。
- 严禁在用户首次直接点击或键盘手势之前初始化或播放 Web Audio 音效。
- 严禁在输入框或抽屉控件聚焦时误触空格键长按，且窗口失焦或指针取消时必须干净释放长按状态。
- 严禁在 390x844 移动端或 1440x900 桌面端出现横向溢出，严禁通过滚动或 IntersectionObserver opacity-0 门控首屏可见性。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/tactile-hold-to-confirm-action-button · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权） · 侵权下架申诉：https://vibefather.ai/takedown
