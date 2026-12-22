> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工接线真空管音箱工坊

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为位于 [CITY] 的手工搭棚真空管吉他音箱工坊 [BRAND] 打造的实拍级定制官网（「[CIRCUIT_NOTE]」、「[QUEUE_BADGE]」）。网站将 4 幅暖光影棚实拍摄影与互动式电子管拓扑/箱体配置器 SVG、实时 Web Audio 清音至过载谐波饱和试听台，以及基于 localStorage 的定制底盘排期抽屉融为一体。

- 目标受众：录音室吉他手、音乐制作人、精品乐器收藏家以及独立手工电子管音箱制琴师。
- 核心目标：让音乐人直观感受到手工焊接涂漆斜纹布与微红玻璃真空管的温润触感，自由调配专属功率/电子管/箱体规格，并直接在浏览器中亲耳聆听不对称电子管谐波饱和的丰润泛音。
- 品牌基调：精品录音室匠心工艺——暖琥珀色电子管灯丝辉光、复古涂漆斜纹麻布触感、坦诚扎实的电子手工技艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 将全部 4 幅托管实拍摄影图版从 https://media.vibefather.ai/assets/39d3decd-8fff-4d8f-a760-add3be78204a/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用 Web Audio API 基于 Karplus-Strong / 加法泛音原生合成吉他拨弦和弦乐句，接入真实不对称 WaveShaper 电子管饱和失真曲线、三段 BiquadFilter 音色均衡网络、类脉冲响应弹簧混响延迟网络，以及实时 Canvas 谐波/波形分析示波器（零外部 WAV/MP3 音频文件）。

## 变量
- [BRAND] — 精品电子管音箱工坊名称（默认值：「声管匠坊」）。原创手工搭棚吉他音箱工坊名
- [BRAND_SLUG] — 小写域名标识（默认值：「shengguanamps」）。用于工坊联系邮箱
- [CITY] — 音箱工坊所在城市（默认值：「奥斯汀 · 波特兰」）。电子手工工坊所在地
- [CIRCUIT_NOTE] — 核心搭棚布线与变压器规格（默认值：「点对点铆钉搭棚 · 纸层绕制输出牛」）。首屏工艺副标题
- [QUEUE_BADGE] — 当前工作台底盘排期（默认值：「底盘 #064 · 10 周手工焊接排期」）。不含公历年份的稀缺排期状态
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/hand-wired-vacuum-tube-amplifier-atelier（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-wired-vacuum-tube-amplifier-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
