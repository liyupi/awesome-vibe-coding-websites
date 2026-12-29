> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 装饰艺术鎏金 VIP 会员卡

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深邃黑曜祖母绿画布（#0B1211）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚典藏级装饰艺术（Art Deco）鎏金数字会员卡：采用阶梯双层香槟金边框（#D8B25C）、原创几何日光放射 SVG 纹章、真实指针响应 3D 倾斜与各向异性拉丝黄铜流光、交互式会员等级切换器（「Patron」「Founder」「Luminary」），以及丝滑的 180° 3D 透视翻转——背面优雅呈现对应等级专属会员礼遇与一枚锐利定制矢量 QR 纹章，并伴随轻柔手势解锁的 Web Audio 竖琴轻拨音效。音频静音开关、Controls 参数弹层（指针倾斜开关、环境金辉开关、翻转卡片、重置为 Founder）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造典藏级数字会员通行证的高奢酒店品牌、私享俱乐部、文化艺术机构与设计工程师。
- 核心目标：在纯粹的 `#0B1211` 黑曜祖母绿舞台中央呈现一枚辨识度拉满的装饰艺术香槟金 VIP 会员卡，让访客一眼感受阶梯鎏金几何边框与日光放射纹章，体验指针牵引的各向异性黄铜光泽，在 Patron、Founder、Luminary 三档等级间优雅切换，并 3D 翻转检视礼遇清单与矢量 QR 纹章。
- 整体调性：建筑感装饰艺术奢华、香槟金金属精致工艺、漆面祖母绿深邃质感与仪式感触感克制。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/cinzel (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cinzel`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/pass.ts`、`src/lib/harpAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SunburstCrestSvg.tsx`、`src/components/DecoFrameSvg.tsx`、`src/components/VectorQrEmblem.tsx`、`src/components/ArtDecoPassCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#0B1211`，严禁出现覆盖视口边缘的大面积径向渐变、触边装饰艺术重复底纹或暗角边界！将所有阶梯几何纹样、烫金光泽与各向异性流光集中收敛在居中会员卡总成内部。
  - 在 `src/content.ts` 中精确定义 3 档会员等级（全程严禁任何公历年份或有效期日期！）：(1)「Patron」（复古古铜金 `#C9A452` 烫箔、深祖母绿漆面 `#0F1D1A`、等级代号 `TIER I`、编号前缀 `PAT-0219`，3 项礼遇：「画廊夜间私密预展」「宾客尊享礼遇通行」「沙龙优先席位预留」）、(2)「Founder」（默认激活——经典香槟金 `#D8B25C` 烫箔、深黑曜祖母绿 `#0E1917` 漆面、等级代号 `TIER II`、编号 `[PASS_SERIAL]`，3 项礼遇：「全时段私享馆藏金库」「工坊高定作品优先排期」「一对一专属礼宾席」）、(3)「Luminary」（月光铂金 `#EAD396` 烫箔、天鹅绒黑曜 `#12171B` 漆面、等级代号 `TIER III`、编号 `LUM-0012`，3 项礼遇：「私人套房与沙龙专席预订」「首版典藏策展优先认藏」「全球合作会所互惠礼遇」）。
  - 将 `DecoFrameSvg.tsx` 绘制为正反双面精密矢量叠层：阶梯双层香槟金边框（外层 1.5px 细线 + 内缩 1px 平行内框，配地道装饰艺术阶梯形神庙角切与极细人字纹点缀），并使用 `vector-effect='non-scaling-stroke'` 保证任意分辨率下线条锐利均匀。
  - 将 `SunburstCrestSvg.tsx` 绘制为 100% 原创装饰艺术日光放射 SVG 纹章（16 道精密渐细金射线自多层同心圆徽后放射而出，中心嵌切面菱形徽记并配水平装饰艺术速度线），优雅居中于卡面正面。
  - 打造真实指针跟随 3D 倾斜（±8° 阻尼 `rotateX`/`rotateY`）与多层各向异性拉丝黄铜镜面流光：指针滑过卡面时，斜向香槟金各向异性高光带与细腻水平拉丝箔光泽顺滑掠过漆面与阶梯金框（并支持在 `prefers-reduced-motion` 下干净暂停的微弱环境流光）。
  - 实现硬件加速真实 3D 透视翻转（`perspective: 1400px`、`transform-style: preserve-3d`、`backface-visibility: hidden`，680ms `cubic-bezier(0.22, 1, 0.36, 1)` `rotateY(180deg)`），点击卡面本身或卡片下方紧凑的「翻转卡片」/「查看正面」触感胶囊（以及键盘 Enter/Space）即可流畅翻面。
  - 以同等典藏级工艺雕琢背面：阶梯双层香槟金边框、顶部等级徽标栏（「会员礼遇 · FOUNDER」）、左侧列出当前等级的 3 条凝练专属礼遇（配鎏金菱形标点）与核验编号（零公历日期），右侧呈现 `VectorQrEmblem.tsx`——一枚锐利确定性的原创矢量 QR 纹章，含三枚鎏金定位眼、高对比金黑数据点阵与中央菱形单字母徽记。
  - 在 `src/lib/harpAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：以阻尼正弦+三角泛音合成温润音乐会竖琴轻拨声——切换等级奏响渐高金色和弦（Patron D5、Founder F#5、Luminary A5），3D 翻卡伴随丝滑拂面微声与共鸣泛音，控制切换配轻柔金属微响。
  - 确保 `ArtDecoPassCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构高奢会所或艺术典藏馆名称（默认：「奥瑞利亚艺术馆」）。镌刻于会员卡顶部的虚构私享文化机构或奢华品牌名。
- [MEMBER_NAME] — 持卡人姓名（默认：「沈砚舟」）。镌刻于卡面左下角的虚构尊贵会员姓名。
- [CLUB_SUBTITLE] — 卡面镌刻副标题（默认：「PRIVATE PATRONAGE PASS」）。位于品牌纹章下方的简洁字距大写眉标（严禁公历年份）。
- [PASS_SERIAL] — 等宽会员典藏编号（默认：「NO. 0418 · TIER II」）。不含任何公历年份或到期日期的典藏序列号。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/art-deco-vip-membership-pass（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/art-deco-vip-membership-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
