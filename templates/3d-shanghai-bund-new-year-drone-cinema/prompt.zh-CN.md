> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 上海外滩新年无人机光影剧场

请严格按照下方规范从零构建此网站。用你的自定义内容替换所有 [VARIABLES]，其余视觉、架构与动效规范保持完全一致。

## 简介
打造一座影院级、奢华杂志质感的 Three.js 3D 江岸双天际线 500 架无人机新年光影剧场与纪念工坊（「[BRAND]」），取景于「[RIVER_DISTRICT]」，在夜空中用 3D 发光无人机体素拼出定制祝福「[SKY_GREETING]」，并附有来自「[SENDER_NAME]」的跨年纪念寄语「[WISH_NOTE]」。整体采用暖黑曜石夜空、香槟金建筑洗墙灯光、节庆朱砂丝绸辉光与琥珀烛火的克制高端配色（严禁廉价卡通特效），并以 18 个以上职责清晰的高内聚 TypeScript 模块组织工程，全部文案集中存放在 `src/content.ts` 中：

1. **双岸璀璨江景天际线与微光江面** — 西岸矗立历史感新古典花岗岩与石灰岩沿江建筑群，具备拱形暖光窗阵、科林斯壁柱、折线穹顶与青铜圆顶、一座隽永鎏金表盘的沿江钟楼（无任何公历年份）、阶梯状花岗岩亲水防汛堤与复古黄铜球形路灯；隔着采用自定义 GLSL 流动波纹反射着色器的深邃微光江面，东岸升起原创未来感流光天际线——阶梯式灯笼肋骨尖塔、带流动金红丝带光波的扭转玻璃丝带摩天楼与双子空中连廊塔（零真实商业 Logo 或商标），5 艘灯火通明的江景玻璃游船沿样条航道缓缓滑行并拖出金色水波尾迹；
2. **500 架实例化 3D 发光无人机编队与动态 3D 体素空中文案** — 500 架独立发光的实例化 3D 无人机配以加法光学光晕、错峰盘旋编舞与临界阻尼弹簧过渡，可在 5 套经典新年三维阵型间流畅变阵：`倒计时`（实时动态数字或 10 秒零点预演阵型）、`翔凤`（展翼盘旋、带柔波振翅与琥珀尾羽的三维金凤）、`宫灯`（可旋转立体肋骨宫灯，内蕴朱砂丝光与微摆金穗）、`锦绣牡丹`（径向绽放的三维金红烟花牡丹）以及 `定制天幕字`（程序化位图转 3D 体素字模采样器，将用户输入的最多 16 位字符实时拼作悬浮夜空的 3D 光点文字）；
3. **永恒动态零点倒计时与一键「预演零点」高潮** — 仅基于浏览器 `new Date()` 动态推算距离下一次本地新年零点的 `DD : HH : MM : SS` 倒计时，全程不显示任何四位公历年份或具体日期；点击「预演零点」即在夜空中触发激动人心的 10 秒无人机立体倒数（`10` 至 `00`），归零瞬间同步爆发掠空金色探照灯、垂柳星雨焰火、摩天楼立面流光波浪、专属 `[SKY_GREETING]` 阵型亮相与浑厚青铜零点钟鸣；
4. **4 组导演机位、自动 20 秒成片巡航与 3 套氛围光效** — 提供 `江岸全景`（默认无遮挡震撼主视角）、`游船视角`、`机群环绕` 与 `天际航拍` 四大导演机位，支持鼠标拖拽环视与滚轮缩放，并内置 20 秒多机位自动导演巡演及 3 套灯光氛围（`盛世鎏金`、`朱砂宫灯`、`月华青玉`）；
5. **程序化 Web Audio 交响合成、`#wish=` 哈希链接分享与本地 60fps WebM + 2x PNG 海报导出** — 零外部音频文件，纯 Web Audio API 实时合成五声交响弦乐铺底、变阵清脆星铃、轻柔江潮氛围、10 秒预演低音定音鼓脉动与多层泛音青铜零点大钟（顶栏带一键静音开关）；通过紧凑 `#wish=` URL 哈希编码文字、署名、祝福、阵型与氛围，好友打开链接即复原专属天幕并淡入香槟金题献飘带；支持本地离线导出 2x 高清装裱纪念 PNG 海报与 60fps `MediaRecorder` `.webm` 影院视频。

- 目标受众：创意总监、节庆活动策划、数字视觉创作者、精品酒店品牌以及希望寄出难忘 3D 新年互动祝福的个人用户。
- 核心目标：让访客在打开页面第一秒即置身于璀璨双岸 500 架无人机新年光影奇观中，自由编排阵型、在夜空拼写专属三维无人机文字、随时一键预演零点盛典、生成可分享的 `#wish=` 链接，并离线导出影院级视频或纪念海报。
- 视觉语气：建筑级暗夜奢华：沉静、璀璨、富有仪式感与电影张力——黑曜石暮色的静谧被香槟金、朱砂丝绸与共鸣青铜钟声温柔点亮。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build: { sourcemap: false, target: 'es2020' }`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体本地打包进 `dist/`，零外部字体请求。
  - 按高内聚模块划分源码：`src/content.ts`（全部可编辑文案、默认值、预设与阵型配置）、`src/scene/`（`engine.ts`、`westBank.ts`、`eastSkyline.ts`、`riverWater.ts`、`cruiseBoats.ts`、`droneSwarm.ts`、`formations.ts`、`voxelFont.ts`、`fireworks.ts`、`cameraRig.ts`、`lightingMoods.ts`）、`src/audio/soundEngine.ts`、`src/utils/`（`countdown.ts`、`wishHash.ts`、`exporter.ts`）以及 `src/components/`（`TopBar.tsx`、`FormationDock.tsx`、`StudioDrawer.tsx`、`WishBanner.tsx`、`ExportToast.tsx`）。
  - 初始化 `WebGLRenderer` 时采用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }`，严禁设置 `failIfMajorPerformanceCaveat: true`；将 `pixelRatio` 上限钳制在 `Math.min(window.devicePixelRatio, 1.5)`。
  - 使用 `ACESFilmicToneMapping` 配合校准曝光（约 `1.12`），用轻量程序化径向 Canvas 辉光纹理绘制无人机光晕与路灯光斑，避免沉重多通道后期管线，确保桌面实时交互与无头截图均流畅稳帧 60fps。

## 变量
- [BRAND] — 顶栏与导出海报展示的活动或工作室名称（默认：「玉浦流光夜」）。简短原创的高端活动或工作室名（2–5 字）。
- [SKY_GREETING] — 默认由 3D 天幕无人机拼出的祝福语（最多 16 个字符）（默认：「新年快乐」或英文体素字「HAPPY NEW YEAR」）。由 500 架无人机 3D 体素阵型动态渲染，避免公历年份。
- [SENDER_NAME] — 分享链接与纪念海报中的寄语落款（默认：「林屿江畔工作室」）。显示于 `#wish=` 题献飘带与 2x PNG 纪念海报。
- [WISH_NOTE] — 个性化新年纪念祝福语（默认：「愿温暖灯火与璀璨江天，照亮前方每一程山海。」）。展示于题献飘带与海报底栏。
- [RIVER_DISTRICT] — 滨江长廊副标题（默认：「金湾外滩长廊」）。原创滨水地段名称，用于副标题与海报元信息。
- [CREDIT] — 在页脚保留一枚低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-shanghai-bund-new-year-drone-cinema（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写对应标题、文案与标签；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-shanghai-bund-new-year-drone-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
