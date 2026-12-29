> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 全息虹彩收藏卡

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深邃黑曜石画布（#07080F）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚博物馆级 3D 指针倾斜全息衍射收藏通行卡（`[EDITION_HEADER]`，默认 `PRISMATICA · EDITION 01 · #0042`），配备跟随指针实时响应的 3D 透视倾斜、多层七彩棱镜焦散流光、菲涅尔边缘高光、原创多面体几何 SVG 棱镜徽章、卡片正下方四枚交互烫箔材质切换胶囊（「棱镜 Prism」「欧泊 Opal」「液态铬 Liquid Chrome」「极光 Aurora」），以及丝滑点击 180 度 3D 翻转——背面揭示深钛金属雕刻几何序列印章与光学防伪彩带。细腻的手势解锁晶体闪烁 Web Audio 音效伴随烫箔切换、卡片翻转与高光峰值。静音开关、Controls 参数弹层（倾斜灵敏度、自动微光巡航开关、全息高光强度、角度归零）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造高转化全息收藏卡与 3D 光学烫箔凭证的设计工程师、创意开发者、数字产品团队与会员平台建设者。
- 核心目标：在纯粹的 `#07080F` 黑曜石画廊舞台中央呈现一枚令人屏息的 3D 全息衍射收藏通行卡，让随视角流转的虹彩焦散、四种独特光学烫箔工艺、丝滑 180 度背面雕刻序列印章翻转与细腻晶体闪烁声效具备无可替代的实体珍藏质感。
- 整体调性：光学全息精密感、深黑曜石影棚克制美学、棱镜金属流光与藏品级触感尊贵度。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/foil.ts`、`src/lib/shimmerAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/PrismCrestSvg.tsx`、`src/components/SerialSealSvg.tsx`、`src/components/HolographicFoilCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 `#07080F`！所有棱镜折射辉光、镜面光晕与烫箔衍射层必须严格裁切在圆角收藏卡外壳内部（`overflow-hidden`），绝不可向视口边缘外溢环境光。
  - 在 `src/components/HolographicFoilCard.tsx` 中构建真实多层光学全息烫箔渲染管线：通过 `requestAnimationFrame` 插值平滑更新 CSS 自定义属性（`--rx`、`--ry`、`--gx`、`--gy`、`--angle`；最大 14 度倾斜、移出弹性回正，并预设静息掠射高光 `--gx: 34%`、`--gy: 28%` 以保证初始静态首帧即璀璨闪耀）。层级堆叠包括：（1）深阳极氧化黑曜石金属基底（`#0D101B` 至 `#141827`）；（2）微雕几何衍射网格 SVG 底纹（`opacity-30`）；（3）随指针角度平移的七彩棱镜焦散线性/锥形渐变层（`mix-blend-color-dodge`，`background-size: 240% 240%`）；（4）次级对角镜面烫箔高光带；（5）1px 棱镜菲涅尔边缘倒角。
  - 在卡片正下方居中组件栈内通过触感胶囊实现 4 种视觉辨识度极高的交互烫箔材质：「棱镜 Prism」（默认激活：全光谱青 `#38E8FF` -> 兰紫 `#E879F9` -> 香槟金 `#FDE68A` -> 靛蓝 `#818CF8` 对角衍射光束）、「欧泊 Opal」（珠光母贝薰衣草 `#C4B5FD`、蔷薇石英 `#FDA4AF`、薄荷绿 `#6EE7B7` 乳光虹彩）、「液态铬 Liquid Chrome」（高对比水银亮银 `#F8FAFC` / `#94A3B8` 镜面丝带配极细棱镜边晕）、「极光 Aurora」（深翡翠 `#10B981` -> 冰川青 `#22D3EE` -> 紫外 `#A855F7` 极地焦散光幕）。紧邻烫箔胶囊设置清晰的「翻转验真」按钮（并支持直接点击卡面平滑翻转 180 度）。
  - 采用真正 CSS 3D `preserve-3d` 沿 Y 轴 180 度翻转（`transition: transform 680ms cubic-bezier(0.22, 1, 0.36, 1)`），正反两面均严格启用 `backface-visibility: hidden` 确保文字永不镜像或闪烁。正面展示 `[EDITION_HEADER]` 眉标、带全息金属描边的多面体几何 SVG 棱镜徽章、`[CARD_TITLE]`、持卡人 `[HOLDER_NAME]`、光学光栅参数（`DIFFRACTION · 640 LINES/MM`）及微型全息认证角标；背面为凹嵌深钛金属雕刻底板，中央呈现原创圆形几何序列印章 SVG（`SerialSealSvg.tsx`）、通栏虹彩防伪光带、浮雕等宽编号 `[SERIAL_CODE]`、校验和与版本工艺信息（`EDITION 01 · ARCHIVAL FOIL · VERIFIED`）。
  - 在 `src/lib/shimmerAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由首次指针/点击手势解锁）：切换烫箔材质时奏响细腻晶体玻璃琴泛音（高 Q 谐振正弦/三角波 1318Hz、1760Hz、2349Hz，轻盈 160ms 衰减），180 度翻卡时触发轻柔扫频晶体和声，倾斜滑过镜面高光峰值时触发克制微晶轻响（节流 >=260ms，绝不喧闹），静音时彻底闭音。
  - 确保 `HolographicFoilCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构发行工作室名（默认：「棱镜纪元社」）。用于页面标题、背面溯源印记与导出 TSX 文件头的虚构藏品发行品牌名。
- [EDITION_HEADER] — 顶部版本编号眉标（默认：「PRISMATICA · EDITION 01 · #0042」）。印制于卡片顶部的等宽收藏版次编号（严禁公历年份）。
- [CARD_TITLE] — 收藏通行卡名称（默认：「棱镜金库通行证」）。镌刻于全息卡正面下方的主展示标题。
- [HOLDER_NAME] — 虚构持卡人姓名（默认：「林屿舟」）。镌刻于卡片底部收藏元数据栏的虚构持卡人名。
- [SERIAL_CODE] — 背面印章序列码（默认：「PRSM-01-0042-X7」）。压印于背面雕刻几何印章下方的数字字母典藏序列号。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/holographic-foil-collector-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/holographic-foil-collector-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
