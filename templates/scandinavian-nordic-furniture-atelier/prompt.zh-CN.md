> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 北欧斯堪的纳维亚家具工坊

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [ATELIER_ADDRESS] 的虚构哥本哈根建筑家具与实木工艺画廊 [BRAND] 打造的静谧北欧风格标本网站。全站建立在浅白桦纸白（`#F7F5F0`）、暖燕麦亚麻（`#EAE5DC`）、静谧峡湾石板蓝（`#4A5D6A`）与深云杉炭黑（`#1D211F`）之上，遵循充裕的画廊留白与纯粹人文无衬线排版。核心展台为交互式定制木材与织物配置器，通过精密内联 SVG 建筑立面图呈现原创北欧休闲椅、餐桌与长凳，可在白橡木、烟熏白蜡木与油润胡桃木纹理以及四款编织 Boucle 圈圈绒色卡之间实时切换，即时更新毫米级尺寸、木源规格与透明报价，并支持 `localStorage` 持久化规格清单抽屉。

- 目标受众：寻求宁静日光暖意、建筑立面制图质感与克制极简美学的家具工坊、定制木作工作室、室内建筑师、北欧生活方式品牌与 UI 设计师。
- 目标：以沉静博物馆式的清晰度呈现建筑实木家具，提供富有触感的木材与圈圈绒实时定制体验、毫米级精确参数与零视觉噪音的定制方案整理。
- 语气：宁静、克制、诚实且富有材质触感——精确的毫米公差、北欧实木纹理说明、未漂白羊毛克重与从容不迫的建筑手作精神，杜绝浮夸营销与公历年份。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/manrope (OFL-1.1), @fontsource/source-sans-3 (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/manrope`（300, 400, 500, 600）、`@fontsource/source-sans-3`（400, 500, 600）与 `@fontsource/ibm-plex-mono`（400, 500），确保所有字体本地打包至 `dist/`，零外部 CDN 网络请求。
  - 在 `src/index.css` 中定义沉静北欧表面令牌、1px 极细建筑分割线（`#D9D2C5`）以及微弱的内联 SVG 白桦纸纤维质感（透明度 2%，`pointer-events: none`）。
  - 在 `src/components/FurnitureElevationSvg.tsx` 中编写可复用的参数化内联 SVG 家具立面组件，内建精致的 SVG `linearGradient` 与细腻木纹笔触图案，支持白橡木（`#D6BE9B`）、烟熏白蜡木（`#8E7F70`）与油润胡桃木（`#5C4332`），搭配微点阵编织 SVG Boucle 织物图案及锐利 `#4A5D6A` 峡湾石板蓝毫米标注线。
  - 将全部家具轮廓参数、木种元数据、Boucle 面料规格、尺寸档位、计价规则、系列展品与展厅开放时间集中存放在 `src/content.ts`，并将用户的定制规格清单持久化至 `localStorage`。

## 变量
- [BRAND] — 北欧家具工坊与画廊名称（默认值：「森林木作工坊」）。虚构的哥本哈根建筑家具工作室名称。
- [TAGLINE] — 沉静画廊导语短句（默认值：「以克制北欧比例与温润编织羊毛塑形的建筑感实木座椅与餐桌。」）。置于主标题下方的克制具象工坊宣言。
- [ATELIER_ADDRESS] — 虚构哥本哈根展厅街道与街区（默认值：「哥本哈根 · 布雷德街 18 号庭院」）。显示在眉标与页脚中的虚构北欧街道地址。
- [PRIMARY_CTA] — 顶栏与首屏主行动按钮（默认值：「定制木料与织物」）。平滑滚动至交互式定制木材与织物配置器。
- [ATELIER_EMAIL] — 虚构工坊咨询邮箱（默认值：「showroom@soren-lind.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/scandinavian-nordic-furniture-atelier（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/scandinavian-nordic-furniture-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
