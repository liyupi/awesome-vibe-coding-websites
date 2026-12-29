> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 高级机械腕表定制工作室

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局与交互保持不变。

## 简介
一套为 [BRAND] 打造的暗黑编辑风与精密工业质感 Three.js 3D 机械腕表定制器与独立制表工坊官网，核心呈现全程序化 PBR 实时 3D 机械时计（[MODEL_NAME]，自产机芯 [CALIBER]），具备 4Hz 高频扫秒针、可实时切换的表壳合金、程序化表盘纹理、表圈结构与表带材质、实时 3D 透底蓝宝石表背镌刻预览、纯代码合成的 Web Audio 机械擒纵滴答声开关、可交互机芯爆炸蓝图，以及支持本地持久化的高定预约抽屉。

- 目标受众：独立制表品牌、高定硬件工坊、高端电商品牌与探索实时 3D 产品定制体验的藏家及设计团队。
- 核心目标：将博物馆级 3D 机械材质真实感与沉静优雅的高级制表编辑叙事融合，让访客完全离线即可自由定制、内外检视并生成个人专属机械腕表高定档案。
- 视觉基调：天鹅绒黑曜石奢华质感与精密工业工程美学交融——克制、富有触感、富有编辑杂志韵律且机械细节考究。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下无误解析且不包含 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource-variable/inter` 与 `@fontsource/jetbrains-mono`。
  - 在 `src/scene/watchScene.ts` 中纯代码程序化构建整枚 3D 腕表，采用 Three.js `WebGLRenderer`（开启 `ACESFilmicToneMapping`、抗锯齿，dpr 上限 2）、`OrbitControls` 以及经由 `PMREMGenerator` 生成的 `RoomEnvironment`——零外部 GLTF、HDRI 或贴图网络请求。
  - 在 `src/scene/watchTextures.ts` 中离线生成高分辨率程序化 `CanvasTexture` 贴图，涵盖放射纹午夜蓝、巴黎钉纹暖象牙白（菱形微浮雕质感）、烟熏森林绿表盘、拉丝金属粗糙度贴图、测速表圈刻度以及实时响应输入的表背金属外圈激光镌刻贴图。
  - 在 `src/audio/escapement.ts` 中仅使用 Web Audio API 合成可选的轻柔 4Hz（28,800 次/小时）机械擒纵滴答声；默认保持静音，仅在用户明确点击音效开关后启动 `AudioContext`。
  - 将全部配置项、报价体系、机芯 [CALIBER] 参数表、爆炸图标注点、冶金工艺说明与制表流程集中存于 `src/content.ts`，并将已保存的定制方案持久化至 `localStorage`。

## 变量
- [BRAND] — 独立制表工坊名称（默认：「瓦伦纳工坊 Atelier Varenne」）。印制在表盘、页眉与高定档案中的虚构独立制表工坊名称。
- [MODEL_NAME] — 旗舰时计型号（默认：「精密时计 04 号」）。可定制旗舰机械腕表的虚构型号名称。
- [CALIBER] — 自产机械机芯编号（默认：「AV-09」）。展示在技术蓝图与参数表中的简短字母数字机芯代号。
- [ATELIER_CITY] — 虚构工坊所在地（默认：「瓦尔德布里」）。印在表盘底部与页脚联系栏中的虚构高山制表谷地名称。
- [DEFAULT_ENGRAVING] — 默认表背镌刻文字（默认：「POUR L'ÉTERNITÉ · NO. 04」）。初始激光镌刻在 3D 蓝宝石透底表背外圈上的定制铭文。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-custom-mechanical-watch-studio（默认：是；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效规范保持不变。
请将所有文案、路径与链接集中在单个内容文件（如 `src/content.ts`）中按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-custom-mechanical-watch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
