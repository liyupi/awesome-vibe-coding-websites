> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 复古胶片相机与光学镜头工坊

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND] 构建一座零后端、博物馆级质感的交互式 3D 复古旁轴胶片相机与爆炸式光学镜头工坊网站，核心呈现 [CAMERA_MODEL] 机身与 [LENS_LINE] 定焦镜头系列。页面核心是一座完全由程序化 Three.js 打造的 3D 相机工作台：包含精密车削黄铜顶盖、硫化硬胶荔枝纹蒙皮机身、可旋转快门速度与 ISO 拨盘、可更换定焦镜头筒（28mm、35mm、50mm、90mm）、带实时光线折射路径的交互式多镜片爆炸剖视图，以及可实际开合的 9 叶片机械光圈虹膜机构。工作台同步联动实时景深散景光学取景器模拟器、带动态 MTF 曲线的交互式玻璃镜片光学蓝图、基于 Web Audio 合成的机械布帘快门声与拨盘棘轮声，以及支持完全离线导出高分辨率 PNG 规格手册的定制黄铜顶盖铭文雕刻台。

- 目标受众：胶片艺术摄影师、工业设计师、高端机械器材收藏家、光学工程师，以及需要触感化交互式 3D 产品配置器与光学展示页的设计主导型工作室。
- 核心目标：让访客从任意角度检视精密光学工艺，通过实时 3D 联动机械动画与 Web Audio 声学反馈感受黄铜拨盘的清脆档位，亲手体验真实曝光与景深物理规律，并导出专属的黄铜铭文定制规格档案。
- 视觉与文案语气：建筑感、从容不迫、博物馆策展级光学匠造气质——用具体微米公差、克制的仪器排版与深邃曜石底色上的暖黄铜质感说话，杜绝夸张营销空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false` 以及标准 React 插件，确保 `dist/` 静态产物在任意子路径下均可直接打开。
  - 在 `src/main.tsx` 中自托管引入 Fontsource 字体字重：`@fontsource/cormorant-garamond`（400、500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）；并在 `tailwind.config.ts` 中分别注册为 `font-display`、`font-sans` 与 `font-mono`。
  - 将所有文案、品牌标识、镜头目录（28mm/35mm/50mm/90mm）、光学玻璃配方、表面涂装色板、胶片乳剂配置、工艺参数与默认雕刻文字集中存放在单一 `src/content.ts` 文件中，替换变量即可完成整站品牌迁移。
  - 直接使用原生 `three` 与 `three/examples/jsm/controls/OrbitControls.js` 在清晰的 React ref 组件内搭建 3D 场景，完善处理 `ResizeObserver` 自适应缩放、动画帧释放，并开启 `preserveDrawingBuffer: true` 以支持离线 PNG 规格卡截图合成。
  - 关键 WebGL 稳定性约束：严禁使用 `THREE.PMREMGenerator`、`THREE.HalfFloatType`、`EffectComposer`、外部 `.hdr`/`.exr` 环境贴图或 `MeshPhysicalMaterial.transmission > 0`（其额外浮点 FBO 渲染通道容易在无头 Chromium 或受限 GPU 下导致黑屏）。改为采用丰富的多光源博物馆影棚布光系统（`HemisphereLight` + 带 `PCFSoftShadowMap` 的暖钨丝主光 `DirectionalLight` + 冷光学青色轮廓光 `DirectionalLight` + 底部暖黄铜反射补光 `PointLight` + 柔和辅助 `DirectionalLight`），并通过 `MeshPhysicalMaterial` 配合 `transparent: true`、`opacity: 0.44-0.58`、`roughness: 0.05`、`metalness: 0.14`、`clearcoat: 1.0`、`clearcoatRoughness: 0.04`、`iridescence: 0.85`、增透镀膜微染色以及精密压圈来塑造通透的光学镜片质感。
  - 运行时全部通过离屏 `HTMLCanvasElement` → `THREE.CanvasTexture` 程序化生成表面微纹理：菱形滚花黄铜凹凸贴图、拉丝缎面金属粗糙度贴图、细颗粒硫化硬胶蒙皮凹凸贴图、快门速度与 ISO 刻度盘面文字，以及随用户输入实时刷新的黄铜顶盖铭文雕刻贴图。
  - 在 `src/audio/shutterAudio.ts` 中完全基于 Web Audio API 合成所有机械音效（零外部音频文件）：黄铜拨盘档位滴答声（滤波微脉冲）、机械横走布帘快门释放声（随快门速度缩放时长的双帘带通噪声与弹簧共鸣）以及过片扳手棘轮上弦声。仅在用户首次交互后初始化 `AudioContext`，并严格遵循顶栏静音开关状态。
  - 提供简洁的 `@media print` 打印样式表，使工坊规格档案可直接完整排版打印于单页 A4/Letter 纸张上。

## 变量
- [BRAND] — 光学工坊品牌名（默认：「时光学社」）。展示在顶栏、黄铜顶盖雕刻与规格手册中的虚构精密相机制造商名称
- [CAMERA_MODEL] — 旁轴机身型号名（默认：「时序 IV 旁轴机身」）。虚构机械胶片相机型号命名
- [LENS_LINE] — 定焦镜头系列名（默认：「曦轮」）。用于 28mm、35mm、50mm 与 90mm 定焦镜头的虚构光学系列前缀
- [ATELIER_CITY] — 工坊所在城市与地区（默认：「瑞士·萨尔嫩」）。展示在默认铭文与技术落款中的制镜工坊产地
- [HERO_HEADLINE] — 首屏舞台主标题（默认：「车削黄铜，精磨光学。」）。叠加于 3D 工坊首屏的博物馆级简短展示标题
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接并指向 https://vibefather.ai/t/3d-vintage-analog-camera-lens-atelier（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一处标题、段落、标签与画面细节；布局、配色、字体与动效保持原规范不变。
将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续不改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-vintage-analog-camera-lens-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
