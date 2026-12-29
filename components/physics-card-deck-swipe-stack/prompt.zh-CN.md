> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹簧物理卡组滑动叠层

严格按照以下规范构建本组件应用。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一个纯零冗余边框（Zero-Chrome）的独立弹簧物理可拖拽投掷卡组滑动叠层 UI 组件，居中陈列在温暖的雪花石膏摄影棚画布（`#F5F2EC`）之上，配备定制几何建筑 SVG 卡面插画、真实指针速度甩出动量、动态倾角旋转、方向性收藏/跳过印章徽标、底层卡片连续景深缩放、键盘快捷键、即时撤销与洗牌、可选程序化 Web Audio 纸卡弹动音效，以及右下角折叠式参数与代码抽屉。

- 目标受众：打造触感卡片筛选、策展画册、引导流程或编辑发现类交互界面的交互设计师、前端工程师与产品构建者。
- 核心目标：在温暖的雪花石膏摄影棚舞台中央交付一副拿起来就能丝滑拖甩、博物馆级手感的实体物理卡片叠层，零外围页面冗余杂标。
- 整体调性：温暖人文编辑触感工艺：雪花石膏摄影棚画布（`#F5F2EC`）、典藏象牙卡纸（`#FFFDF9`）、锐利赤陶与森林绿油墨印章、丝滑 60fps 物理动量反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下正常运行且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），实现零 CDN 链接的自托管人文衬线、无衬线与等宽计数排版。
  - 使用 `motion/react`（来自 MIT 协议的 `motion` 包）结合共享 `MotionValue` `dragX`/`dragY` 变换，使拖拽顶层卡片时以 60fps 连续驱动倾斜旋转、方向性收藏/跳过印章透明度与缩放，以及底层叠层卡片景深插值，零 React 重渲染抖动。
  - 将全部 7 张建筑画册卡片、默认标签、印章文案与物理预设集中存放在 `src/content.ts`，修改模板变量即可同步更新卡组与生成的 TSX 代码片段。
  - 在 `src/engine/cardAudio.ts` 中通过 Web Audio API 纯代码合成纸卡轻弹、柔和挥风、弹簧回弹与撤销飞回音效，零外部音频文件，严格在用户首次交互后解锁并受声音开关控制。
  - 将右下角 `Controls` 与 `Code` 触发条及其折叠抽屉严格标注 `data-vf-stage-chrome` 属性，使纯净缩略图与悬停视频仅精准框选居中卡片叠层。

## 变量
- [BRAND] — 编辑策展印记（默认：「筑录画册」）。精致印制在卡面元数据中的简短虚构策展出版厂牌名。
- [TOP_CARD_TITLE] — 首张卡片标题（默认：「夏至浴堂」）。首屏加载即立即可见的顶层建筑静所卡片标题。
- [TOP_CARD_LOCATION] — 首张卡片地点（默认：「北境峡湾岸」）。显示在顶层卡片标题下方的简短虚构地理区域或副标题。
- [SAVE_LABEL] — 右滑收藏印章文案（默认：「收藏」）。向右拖拽或甩出卡片时浮现的简短大写印章文案。
- [SKIP_LABEL] — 左滑跳过印章文案（默认：「跳过」）。向左拖拽或甩出卡片时浮现的简短大写印章文案。
- [CREDIT] — 在页脚保留低调的「Template by VibeFather」链接并指向 https://vibefather.ai/t/physics-card-deck-swipe-stack（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写全部标题、文案与标签；布局、配色、字体与动效规范保持不变。
请将所有文案、素材路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，便于后续无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/physics-card-deck-swipe-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
