> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 深红天鹅绒私人爵士沙龙官网

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [SALON_ADDRESS] 的虚构暗酒红私密黑胶听音沙龙与会员雅集客厅 [BRAND] 打造的奢华质感官网。全站浸润于深赤霞珠天鹅绒（`#140A0E`）与绒感深梅紫表面（`#231118`），点缀做旧玫瑰黄铜（`#D6A77A`）、暖丝象牙墨白（`#F6EFEA`）、揉绒酒红柔光（`#3A1B27`）与幽暗香槟细线（`#4A2833`），打造随指针轻柔游移的天鹅绒绒毛径向光晕、高对比优雅展示衬线字体（Playfair Display 与 Cormorant Garamond）、首屏旋转黑胶唱盘展柜、核心交互式夜间黑胶曲单与沙龙座次预订展厅（试听 4 张夜间黑胶压片伴温润 Web Audio 爵士和弦、在定制内联 SVG 沙龙平面图上遴选 6 处声学天鹅绒卡座并完成 `localStorage` 本地预订持久化）、四间私密沙龙雅室与策展档案、附可复制色票的天鹅绒奢华设计语法指南，以及显眼且需用户手势触发的沙龙音频静音/开启开关。

- 目标受众：私人黑胶听音俱乐部、精品鸡尾酒与爵士客厅、奢华酒店会所、空间艺术指导以及探索暗调天鹅绒触感奢华界面的前端匠人。
- 目标：100% 纯代码零外部照片或 CDN，将深酒红天鹅绒听音沙龙的静谧吸声氛围、各向异性绒面光泽与克制玫瑰黄铜工艺转化为博物馆级交互体验。
- 语气：静谧、丰腴、富有绒面触感且从容不迫——立足模拟黑胶温润声底、天鹅绒声学吸音、玫瑰黄铜工艺与烛光待客之道，严禁出现任何公历年份或带日期的活动排期。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/playfair-display`（400, 500, 600, 700, 400-italic, 600-italic）、`@fontsource/cormorant-garamond`（400, 500, 600, 400-italic）与 `@fontsource/plus-jakarta-sans`（400, 500, 600），确保所有字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中定义触感天鹅绒绒毛微颗粒 SVG Data-URI 表面纹理（`.velvet-nap-grain`）、基于 CSS 自定义变量的指针追踪径向柔光（`.velvet-sheen-surface`，通过柔和 `requestAnimationFrame` 线性插值更新 `--sheen-x` / `--sheen-y`，融合揉绒酒红 `#3A1B27` 与淡玫瑰黄铜余韵衰减）、双层玫瑰黄铜折角花丝边框与柔和缎面内嵌高光。
  - 在 `src/components/VelvetTurntableSvg.tsx` 中绘制一座嵌于绒感深梅紫（`#231118`）展柜内的博物馆级定制内联 SVG 模拟黑胶唱盘：同心细纹唱片带旋转玫瑰黄铜反光、试听曲目时平缓摆入音槽的雕塑感黄铜平衡唱臂、温暖真空管琥珀灯丝微光以及实时跃动的谐波 VU 电平柱（在 `prefers-reduced-motion` 下静谧停驻）。
  - 在 `src/components/SalonFloorplanSvg.tsx` 中绘制 [BRAND] 的交互式建筑内联 SVG 沙龙平面图，精细呈现双胡桃木号角扬声器、垂坠吸声天鹅绒帷幔、中置黑胶控台与 6 处可点击软包卡座/包厢，配柔光声学皇帝位扩散环、悬停黄铜轮廓与选中预订光晕。
  - 在 `src/lib/salonAudio.ts` 中使用 Web Audio API 合成醇厚绒感的电钢/沙龙爵士和弦（饱满 maj9 / min9 和声经 1200 Hz 温暖低通滤波，叠加柔和正弦/三角泛音、微妙合唱微失谐与绵长天鹅绒余韵，分别贴合 4 张夜间黑胶压片），严格仅在用户手势后初始化，并由顶栏显眼的沙龙音频开/关静音切换键控制。
  - 将沙龙文案、4 张夜间黑胶压片档案（含压片手记、转速、时长、声学暖度曲线与 Web Audio 和弦配音）、6 处沙龙座次信息（坐标、容客数、正轴声学得分、烛光视角）、4 间私密雅室与天鹅绒设计语法集中存放在 `src/content.ts`，并将所选黑胶与已确认卡座预订持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构暗调天鹅绒私人听音沙龙或会员客厅名称（默认值：「绒韵私享听音沙龙」）。虚构的夜间听音沙龙或私人奢华会所名称。
- [TAGLINE] — 首屏编排沙龙邀约宣言（默认值：「静谧赤霞珠天鹅绒声场、珍藏夜间黑胶压片与烛光玫瑰黄铜雅室，专为从容聆听而留席。」）。置于高对比衬线主标题下方的典雅单句邀约。
- [SALON_ADDRESS] — 虚构会员沙龙街道地址（默认值：「夜影廊 19 号 · 玛黑与静安里」）。虚构的私密沙龙门牌地址。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「预订夜场沙龙」）。平滑滚动至交互式夜间黑胶曲单与沙龙座次展厅。
- [CONTACT_EMAIL] — 虚构沙龙礼宾垂询邮箱（默认值：「salon@maison-velours.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/velvet-luxury-private-club-site（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/velvet-luxury-private-club-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
