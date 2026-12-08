> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 机械风车计算器实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一台具有触感的博物馆级复古黄铜与哑光珐琅风车式机械计算器（[BRAND]，规格 '[MODEL_CODE]'，机壳饰面 '[DEFAULT_FINISH]'）。实现真正的 8 杆设置寄存器、13 位累加器寄存器、8 位转数计数器、可移动小数滑架、可旋转摇柄、Web Audio 机械棘轮声 + 溢出铃、引导式乘法课程，以及纸带审计卷。

- 受众：工业设计爱好者、数学/计算历史爱好者、创意技术专家，以及被触感机械模拟吸引的好奇访客。
- 目标：传递转动真实机械旋转式计算器时那种 unmistakable 的触感乐趣，并让人看到多位数乘法如何纯粹通过齿轮转动和滑架移动来完成。
- 基调：世纪中叶斯堪的纳维亚/德国精密机械风格——哑光皱纹珐琅铸铁、温暖缎面铣削黄铜杆、象牙色雕刻数字轮，以及利落的胡桃木桌面框架。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真实的针轮机械算术（`src/lib/pinwheelEngine.ts`）：8 位设置寄存器、滑架位置（`0–5`，将设置值乘以 `10^carriage`）、13 位累加寄存器（`0` 到 `9,999,999,999,999`，带真实的借位/进位回绕并触发黄铜铃！）、8 位转数计数器（`+` 转显示为象牙色，`-` 转显示为深红色，就像真实的旋转式机器一样！）、蝶形螺母寄存器清除器，以及键盘快捷键（`+`/`Enter` 正向摇柄、`-` 反向摇柄、`[`/`]` 滑架移位、`0–9` 直接拨杆输入）。
  - 为每次摇柄转动合成逼真的短促 Web Audio API 金属棘轮爆发声，为拨杆滑动/滑架移位合成清脆的定位咔嗒声，并在寄存器溢出/下溢时合成温暖共鸣的黄铜铃谐波铃声（首次点击时干净解锁，带静音切换）。

## 变量
- [BRAND] — 机械计算器铭牌（默认："Arithmo"）。虚构的复古精密计算机品牌
- [MODEL_CODE] — 黄铜雕刻型号规格（默认："MODEL IX · 8×8×13"）。机壳上的寄存器容量雕刻
- [DEFAULT_FINISH] — 默认机器珐琅饰面（默认："Obsidian Enamel & Brass"）。初始机壳配色
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/mechanical-pinwheel-calculator-lab（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mechanical-pinwheel-calculator-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
