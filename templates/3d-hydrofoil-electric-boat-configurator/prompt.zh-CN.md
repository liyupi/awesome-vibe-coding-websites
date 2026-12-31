> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 水翼电动游艇配置器

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与结构保持不变。

## 简介
为 [BRAND] 打造一座博物馆级交互式 Three.js 3D 碳纤维电动水翼日间巡航艇配置器与实时水翼起飞高度模拟器，主打船型为 [MODEL_NAME]。核心舞台是一个铺满首屏的程序化 3D 海洋视口：雕塑感碳纤维船体漂浮于阳光闪烁的动态涌浪之上，用户拖动 0–32 节（kn）船用节流阀，即可亲眼见证船体在超过 16 节后依托水下碳纤维 T 型水翼平稳抬升离水、船尾尾流大幅消散，并联动实时水动力阻力与每海里耗电量（kWh/nm）能效曲线；同时支持船体胶衣、柚木甲板、伸缩遮阳棚与双电池组实时定制，以及离线 2x PNG 渲染图下载与适合打印/保存 PDF 的分项造船配置单导出。

- 目标受众：潜在电动游艇船东、船舶工程与水动力设计师、工业设计师，以及关注水翼能效与定制船体涂装的高端出行藏家。
- 核心目标：让访客在实时 3D 视口中直观体验从排水航行跃升至静谧水翼飞行的水动力突变，实时预览每一项材质与电池选装的价格及续航变化，并一键导出工作室级分项定制建造单。
- 语气与气质：建筑感、精密航海工程、沉静的地中海奢华——克制扎实的工程表达，零浮夸套话，零硬编码公历年份与日期。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态部署兼容任意子路径且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）；在 `tailwind.config.js` 中配置 `fontFamily.display`、`fontFamily.sans` 与 `fontFamily.mono`。
  - 将所有品牌信息、船型文案、材质色板选项、电池参数、水动力物理查表曲线、镜头预设标签、工程规格表与定制建造单文案集中存放在单一模块 `src/content.ts` 中。
  - 创建独立的纯 Three.js 场景类 `src/scene/HydrofoilScene.ts`（`WebGLRenderer` 开启 `antialias: true`、`preserveDrawingBuffer: true`、`ACESFilmicToneMapping`、`exposure: 1.08`、`SRGBColorSpace`，DPR 上限锁定为 2），保证画布截图导出与窗口缩放完全确定。
  - 关键无头 WebGL 稳定性规则：严禁使用 `PMREMGenerator`、`HalfFloatType`/`FloatType` 渲染目标、`EffectComposer` 后处理通道或外部 HDRI/GLTF 文件。完全依靠多光源海岸布光系统（带 `2048x2048` `PCFSoftShadowMap` 的金色日照方向光、深海半球光 `HemisphereLight`、海面反射天蓝补光 `DirectionalLight` 与轮廓边缘光）、带柔和日光晕的程序化渐变天空穹顶，以及高分辨率 `CanvasTexture` PBR 漫反射/粗糙度/凹凸贴图（编织碳纤维、带黑色嵌缝线的缅甸金/银灰/深焙柚木甲板、缝线船用真皮软垫、拉丝钛金属）实现逼真的海洋光学质感。
  - 在 `src/audio/MarineAudio.ts` 中纯用 Web Audio API 合成可选的柔和航海声景（随功率 kW 顺滑变化的轻柔电驱吊舱谐波低鸣，以及超过 16 节离水后由拍浪声渐变为轻盈气流耳语的滤波水声），仅在用户主动点击声音开关后初始化。
  - 在 `src/index.css` 中编写专用 `@media print` 样式表，将分项造船配置单格式化为白底深字、建筑图纸质感的 A4/US Letter PDF 导出页，内嵌配置船体快照并隐藏交互控件。

## 变量
- [BRAND] — 电动船厂品牌名（默认：「帆翼海工」）。虚构的电动水翼游艇制造商名称
- [MODEL_NAME] — 船型代号与名称（默认：「VF-28 视界号」）。简短的字母数字船型标识
- [TAGLINE] — 首屏定位副标题（默认：「零尾流碳翼巡航，掠过晴日海涌」）。简洁的 8–16 字高端航海标语
- [SHIPYARD_LOCATION] — 定制船厂码头地址（默认：「蔚蓝港湾 14 号泊位 · 安提布工坊」）。虚构的沿海交付码头
- [BASE_PRICE] — 标准版船型起售价（默认：「$348,000」）。选装定制配置前的基础报价
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」指向 https://vibefather.ai/t/3d-hydrofoil-electric-boat-configurator（默认保留；删除此行可移除）

以下「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步重写所有标题、段落、标签与图示说明，保持同等篇幅、语气与结构；布局、配色、字体与动效保持不变。
将全部文案、素材路径与链接集中保存在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-hydrofoil-electric-boat-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
