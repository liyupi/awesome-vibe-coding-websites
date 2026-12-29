> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 奢华双体帆船甲板探索与包船官网

请严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、交互与架构细节保持不变。

## 简介
一个充满日光磨砂玻璃与高定时装画册质感的奢华游艇包船旗舰网站，首屏由程序化 Three.js 3D 奢华双体帆船交互舞台坐镇：双体游艇漂浮在自定义 GLSL 地中海湛蓝海浪之上，支持地中海正午与黄金日落双光照模式切换、4 个可点击的 3D 甲板热点与阻尼镜头巡航（飞桥甲板、主卧套房、船尾客厅、接驳艇舱）、三层交互式 SVG 建筑甲板平面蓝图、7 晚地中海航线海图、船上餐饮与船员艺廊，以及纯前端运行的周包船定制配置器。

- 目标受众：奢华游艇包船机构、私人航海礼宾团队、定制旅行工作室以及需要在线呈现旗舰多体船的船舶建筑设计事务所。
- 核心目标：以零外部素材交付极具辨识度的博物馆级 3D 航海包船体验，首屏 WebGL 画面明澈立体、甲板热点探索直觉顺畅、画册级衬线排版克制高级，在 1440x900 桌面端与 390x844 移动端均流畅易用且零控制台报错。
- 视觉调性：阳光里维埃拉编辑克制美学——清澈瓷白空气感、澄澈爱琴海蔚蓝水面、温润柚木与香槟黄铜点缀、高定衬线排版与从容笃定的私人礼宾待客之道。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径稳定解析且不输出任何 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（字重 400、500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 将全部船型文案、船舶建筑参数、4 个热点相机坐标与档案、3 层甲板蓝图房间数据、3 条地中海 7 晚航线（Day 01–Day 07，严禁公历日期）、船员与餐饮艺廊资料以及周包船阶梯价格集中保存在单一的 `src/content.ts` 文件中。
  - 在 `src/scene/YachtScene.ts` 中构建模块化程序化 Three.js 场景：配置 `OrbitControls`（默认关闭 `enableZoom: false` 并配显式缩放 +/- 按钮，绝不劫持页面纵向滚动）、程序化 `PMREM` 天海环境反射贴图以呈现通透玻璃与镀铬光泽、程序化 `CanvasTexture` 深缝柚木甲板纹理与前甲板编织蹦床网、自定义 GLSL 动态蔚蓝海浪着色器与日光镜面波光、自定义 GLSL 天穹、900ms 正午/日落光照平滑插值、阻尼热点镜头飞掠、动态风帆鼓动、船尾液压接驳艇跳板升降动画，以及 WebGL 不可用时的优雅 SVG 降级视图。
  - 在 `src/utils/oceanAudio.ts` 中纯粹通过 Web Audio API 滤波噪声与慢速波浪 LFO 合成轻柔地中海海风与拍舷水声，默认静音，仅在用户主动切换时解锁播放。

## 变量
- [BRAND] — 游艇包船品牌名（默认值："蔚索游艇会"）。虚构奢华游艇包船机构或定制航海艺廊名称（严禁使用任何真实船厂或经纪品牌名）。
- [VESSEL_NAME] — 旗舰双体帆船型号名（默认值："VELASOL 78"）。贯穿 3D 首屏、甲板蓝图与包船账单的虚构旗舰双体帆船名称。
- [HERO_TAGLINE] — 首屏编辑副标题（默认值："雕琢双体建筑美学，专为从容无忧的地中海巡航而生。"）。概括游艇格调与巡航哲学的一句凝练编辑文案。
- [HOME_PORT] — 地中海母港码头（默认值："巴利阿里群岛 · 安德拉特港"）。显示在顶部遥测条与页脚的登船母港名称。
- [WEEKLY_BASE_RATE] — 周包船基准价（欧元）（默认值："58000"）。用于配置器实时计算总价的 7 晚平季包船欧元整数基准价。
- [CREDIT] — 在页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer（默认保留；删除此行可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写所有标题、标签与说明文字；布局、配色、字体与动效保持原规范。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-luxury-yacht-charter-deck-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
