> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 海岸牡蛎养殖场展亭品牌手册

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的实景照片再生型海岸牡蛎养殖场与建筑品鉴亭投资者演示文稿，面向 [BRAND]（'[ROUND_BADGE]'、'[MERROIR_NOTE]'、'[HERO_METRIC]'）。将 4 张富有氛围感的大西洋海水养殖图版与一个交互式 4-Bay Salinity Merroir Flavor Explorer SVG 以及实时 Harvest + Tasting Room EBITDA Simulator 搭配呈现。

- 受众：蓝色经济再生基金、特色酒店业投资者、高端餐饮集团合作伙伴，以及海岸房地产家族办公室。
- 目标：将富有诗意的冷水海岸酒店体验与高毛利、零投喂的贝类水产养殖经济模型融合——展示农场内品鉴亭如何实现每只牡蛎收入比大宗批发高 4.5×。
- 基调：北欧—大西洋海岸专著风格——清冽的盐洗白垩日光、深潮汐石板般的沉稳，以及诚实可信的再生海水养殖承销逻辑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/8164ed54-a00c-4470-8577-a72a5cf85ace/ 下载全部 4 张托管的真实海岸摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 打印全部 10 张幻灯片。

## 变量
- [BRAND] — 牡蛎养殖场与品鉴馆名称（默认：“Tidehaven Shellfish”）。虚构的沿海牡蛎养殖场与品鉴馆
- [BRAND_SLUG] — 小写域名标识（默认：“tidehaven”）。用于投资者联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series A · $8.4M Mariculture & Tasting House”）。机密演示徽章
- [MERROIR_NOTE] — 盐度与潮汐租约证明（默认：“32 ppt Deep Cold-Water Tides · 100% Filter-Fed”）。主视觉工艺副标题
- [HERO_METRIC] — 主要收成与品鉴馆 EBITDA 指标（默认：“2.8M Harvest Capacity · 38% Tasting Room EBITDA”）。主视觉财务证明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/coastal-oyster-farm-pavilion-brand-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/coastal-oyster-farm-pavilion-brand-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
