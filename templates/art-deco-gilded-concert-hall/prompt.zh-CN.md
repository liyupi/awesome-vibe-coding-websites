> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 装饰艺术鎏金音乐厅

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容值，其余设计、布局、色彩与交互规范保持不变。

## 简介
为 [BRAND] 打造的博物馆级装饰艺术（Art Deco）交响乐殿堂与大银幕剧场标杆示范网站：以深邃黑曜翡翠天鹅绒底色承托阶梯旭日香槟金边框、宽字距几何装饰艺术展示字体、定制 SVG 扇形与人字纹建筑雕饰、交互式多层观演厅席位与声学探索器、乐季演出曲目卡片，以及配明确静音开关的 Web Audio 竖琴与钢片琴微声悬停点缀。

- 受众：交响乐乐迷、建筑遗产鉴赏者、古典影院观众、盛典晚宴主办方，以及追求隽永 Art Deco 数字工艺的文化艺术机构。
- 目标：唤起旗舰级音乐殿堂的仪式感声场与鎏金对称美学，引导访客深入探索不同楼层席位的声学特性并预约乐季盛典席位。
- 语气：庄重、典雅、从容而璀璨——宛如一本装帧考究的鎏金音乐厅乐季特刊，字里行间浸透精确的声学与乐理修养。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、clsx (MIT)、@fontsource/cinzel (OFL-1.1)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/josefin-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境与工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建包可在任意相对子路径稳定运行且不暴露 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cinzel`（400/500/600/700）、`@fontsource/cormorant-garamond`（400/500/600/700）、`@fontsource/josefin-sans`（300/400/500/600）与 `@fontsource/jetbrains-mono`（400/500），彻底杜绝外部字体 CDN。
  - 在 `src/index.css` 与 `tailwind.config.ts` 中为黑曜翡翠绒、孔雀石沙龙、象牙大理石、旭日香槟金、抛光黄铜、古铜细线与绯红丝绒包厢定义完整 CSS 自定义属性与 Tailwind 主题色彩 Token。
  - 在 `src/lib/chimes.ts` 中实现程序化 Web Audio API 音效引擎，采用柔和的正弦波与三角波泛音包络（D 大调五声音阶竖琴拨弦与低增益黄铜钢片琴微响），默认静音，严格仅在用户点击顶栏「声学琴音」开关后启用。
  - 将全部场馆元数据、观演厅楼层数据、声学频响曲线、座位区块、乐季演出曲目、建筑声学规格与盛典预约信息统一收拢于 `src/content.ts`。
  - 编写整洁的 `@media print` 打印样式表，支持在浏览器中直接打印鎏金典藏席位通行证预览。

## 变量
- [BRAND] — 音乐厅与大银幕殿堂名称（默认值：「奥蕾莉亚鎏金大音乐厅」）。虚构的华美装饰艺术交响乐殿堂名称。
- [VENUE_DISTRICT] — 林荫大道地址与文化街区（默认值：「光辉林荫大道 42 号 · 大运河艺文区」）。虚构的殿堂级大道坐落地址。
- [RESIDENT_ENSEMBLE] — 驻厅爱乐乐团名称（默认值：「奥蕾莉亚爱乐与铜管乐团」）。演绎乐季演出的虚构驻厅交响乐团。
- [PRIMARY_CTA] — 顶栏与首屏主行动按钮文案（默认值：「探索厅堂与席位」）。用于平滑滚动或直达观演厅探索器的凝练按钮文字。
- [BOX_OFFICE_EMAIL] — 礼宾与票房联系邮箱（默认值：「boxoffice@palais-aurelia.example」）。虚构的音乐厅票房专用邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/art-deco-gilded-concert-hall（默认开启；删除此行可移除署名）

下方「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同字数篇幅、典雅语气与信息结构重写每一处标题、段落、标签与图示说明；整体布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一放入单一内容文件（如 `src/content.ts`）并按区块分组，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/art-deco-gilded-concert-hall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
