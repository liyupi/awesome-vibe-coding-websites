> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制电动升降桌人体工学商店

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余部分保持不变。

## 简介
一座高转化的暖纸建筑感与工业极简电商门店，内置实时 Three.js 3D 电动升降桌配置器：顾客可实时将桌高从 68 cm 坐姿平滑调节至 122 cm 站姿，亲眼观察三节伸缩钢柱丝滑延展；并在 3D 场景中自由定制白橡木、胡桃木与建筑亚麻油毡桌面、桌面尺寸、桌架漆面、理线槽、显示器支架、桌下抽屉及站立抗疲劳垫，使用人体工学坐站姿态计算器一键同步理想桌高，并通过侧滑结账抽屉即时完成模拟下单。

- 目标受众：建筑家具 DTC 品牌创始人、办公硬件品牌、室内工作室设计师及在线销售可定制实体产品的独立制造者。
- 目标：交付一套轻量、零后端的 Three.js 3D 电动升降桌门店网站，具备逼真的程序化 PBR 木纹与亚麻油毡材质、顺滑的三节伸缩升降动画、人体工学姿态计算器、工业蓝图剖面与持久化侧滑结账抽屉，在 1440x900 桌面端与 390x844 移动端均流畅精致。
- 视觉调性：暖纸建筑杂志极简美学融合日式北欧工业工程质感——温润纸面基底、精加工石墨黑油墨、毫米级精准读数以及克制的窑变赤陶信号点缀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态相对资源路径正常解析且不输出任何 source map。
  - 在 src/main.tsx 本地引入 @fontsource/space-grotesk（字重 500、600、700）、@fontsource/inter（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 400、500、600）。
  - 将全部商店文案、产品定价、桌面/桌架/尺寸/配件目录定义、姿态计算公式、工程参数、工作室用户故事、FAQ 条目与展厅信息统一集中在 src/content.ts 中。
  - 在 src/three/materials.ts 中纯通过 HTML5 Canvas 程序化生成高清 PBR 木纹贴图（白橡木实木、油润北美黑胡桃）、建筑哑光亚麻油毡（森林苔藓绿、碳灰哑光）、外露桦木多层板倒角边缘及粉末喷涂钢架粗糙度贴图——零外部贴图或 HDRI 链接。
  - 在 src/three/DeskViewport.tsx 中构建模块化 Three.js 电动升降桌 3D 场景，借助 PMREMGenerator 加载 Three.js RoomEnvironment 工作室环境反射、柔和 PCFSoftShadowMap 阴影、带阻尼惯性与丝滑视角预设的 OrbitControls、从 68 cm 至 122 cm 平滑插值的三节伸缩钢柱，以及可实时开关的 3D 理线槽、带极简无标显示器的机械臂、桌下储物抽屉与防疲劳地垫。
  - 在 src/audio/sound.ts 中通过 Web Audio API 合成可选的轻柔低噪电机升降微鸣（随升降速度响应）与干脆的触感按键声，严格在用户首次交互后解锁，并在顶部导航栏提供清晰静音/开启开关。

## 变量
- [BRAND] — 家具工作室品牌名（默认：「简素工学」）。显示在页眉、首屏与页脚中的虚构建筑级人体工学家具品牌名。
- [MODEL_NAME] — 旗舰升降桌型号（默认：「简素 01 型」）。旗舰 3D 电动升降桌的型号代号。
- [TAGLINE] — 首屏副标题宣言（默认：「轻音双电机建筑构架，为持久专注姿态精密铣造。」）。位于旗舰升降桌主标题下方的利落工业编排短句。
- [SHOWROOM_ADDRESS] — 虚构展厅街道地址（默认：「波特兰市赤杨铸造大道 418 号」）。展示在建筑风格页脚中的虚构展厅地址。
- [WARRANTY_TERM] — 机械质保承诺（默认：「10 年车架质保」）。展示在信任条与 FAQ 中的质保周期标识（仅写年限时长，严禁出现公历年份）。
- [ACCENT_COLOR] — 工业信号强调色 HEX（默认：「#C4552D」）。用于激活高度标尺、姿态指示线与核心交互高亮的暖调窑变赤陶色。
- [CREDIT] — 在页脚保留小字号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-custom-standing-desk-ergonomics-store（默认：yes；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按同等长度、语气与结构重写所有标题、段落、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、素材路径与链接按区块键名集中保存在单一内容文件中（例如 `src/content.ts`），便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-custom-standing-desk-ergonomics-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
