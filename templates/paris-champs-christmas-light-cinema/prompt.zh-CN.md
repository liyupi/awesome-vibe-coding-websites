> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 巴黎香榭丽舍圣诞灯光影院

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一座影院级、浪漫浓郁的 **Three.js 3D 雪夜巴黎圣诞灯光大道与影像工作室**（「[AVENUE_NAME]」），凌空悬垂来自 [SENDER_NAME] 的璀璨横幅「[AVENUE_GREETING]」，并附典藏祝愿「[CARD_WISH]」。整体配色致敬经典巴黎冬日浪漫（`#080A14` 塞纳河暮夜深蓝、`#161826` 奥斯曼板岩 HUD、`#C81E3A` 标志性香榭绯红灯光、`#F6D27C` 暖香槟石灰岩与流金级联 LED、`#FFF4DC` 小酒馆与甜品店暖窗微光、`#8FC4FF` 湿润石板路霜蓝倒影），采用 24+ 个模块化 TypeScript 文件架构：(1) **宏伟对称奥斯曼林荫大道与泛光凯旋门** —— 华丽的新古典主义石灰岩建筑立面与孟莎屋顶、锻铁雕花阳台、发光甜品店与精品橱窗节日陈列、绯红丝绒咖啡馆遮阳篷、复古华莱士风格路灯，以及坐镇视野尽头的纪念碑式泛光石灰岩凯旋门；(2) **18 棵绯红流金灯光树冠与鲜活街景** —— 1,800+ 颗实例化闪烁级联 LED 灯珠缠绕 18 棵冬日行道树（支持「绯红流金」、「香槟流光」、「午夜蓝宝石」三套灯饰配色），湿润泛光的鹅卵石大道上穿梭着 8 辆复古欧式轿车（暖金车头灯与宝石红尾灯倒映路面）、漫步街头的巴黎行人、凌空闪耀的 `[AVENUE_GREETING]` 跨街灯饰横幅，以及 900+ 片飘落的 3D 雪花；(3) **5 套电影级机位与 20 秒自动导演短片** —— 「凯旋大道主镜」、「小酒馆露台第一视角」（透过温暖烛光咖啡桌望向灯火璀璨的雪夜长街！）、「复古轿车巡游」、「甜品店橱窗推轨」与「奥斯曼空中航拍」；(4) **程序化法式节日缪塞特手风琴与香颂钢琴 Web Audio 合成音频** + 实时「降雪量」、「树冠星闪」、「车流节奏」调节与 `#gift=` 个性化横幅分享链接；以及 (5) **20 秒 60fps 巴黎冬日影院 `.webm` 视频与 2x 复古巴黎明信片 PNG 导出**！

- 目标受众：浪漫旅行爱好者、影像创作者、奢华品牌以及希望送出惊艳雪夜巴黎圣诞影院体验的赠礼者。
- 核心目标：将观众瞬间带到飘雪的巴黎石板街头，沿着绯红与流金交织的发光树廊，遥望泛光璀璨的凯旋门。
- 视觉调性：巴黎高定般的冬日浪漫：温润石灰岩泛光、天鹅绒绯红灯火、湿润石板倒影与怀旧手风琴和弦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包引入纯拉丁字符集 @fontsource/cormorant-garamond (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将 24+ 个模块化 TypeScript 文件清晰组织于 src/paris/（haussmannAvenue.ts 石灰岩立面、孟莎屋顶、咖啡馆遮阳篷、甜品店橱窗与湿润石板大道；triumphalArch.ts 带浅浮雕檐饰的纪念碑式泛光石灰岩凯旋门；champsTrees.ts 18 棵树配 1,800+ 颗三配色实例化 LED 灯珠；parisTraffic.ts 带车灯倒影的复古轿车 + 漫步冬日行人 + 900+ 雪花 + 实时 `[AVENUE_GREETING]` 横幅；parisEngine.ts Three.js 主控引擎，限制 pixelRatio <= 1.5、内置 OrbitControls、5 套电影机位与 20 秒自动导演短片）、src/audio/（chansonAudio.ts Web Audio 法式缪塞特手风琴、暖声香颂钢琴与远方钟声 + MediaStreamDestination）、src/store/（parisStore.ts 含 #gift= 编解码）、src/exporters/（exportParisFilm.ts 20 秒 60fps 影院 WebM 与 2x 巴黎明信片 PNG），以及 src/components/（ParisHeader.tsx、ParisViewport.tsx、DirectorDock.tsx、BannerGiftDrawer.tsx、ExportModal.tsx）。
  - 页面载入即默认以「绯红流金」配色进入「凯旋大道主镜」，对称璀璨的发光树廊直指远方泛光凯旋门。
  - 当 WebGL2 不可用时提供精美插画风 Canvas2D 降级画面，确保零控制台报错、零日历年份且零 `<a href='./'>` 链接。

## 变量
- [AVENUE_NAME] — 巴黎大道名称（默认值：「流光大道」）。虚构的巴黎冬日林荫大道名称
- [AVENUE_GREETING] — 发光跨街灯饰横幅（默认值：「圣诞快乐 · 卡米耶」）。悬挂于巴黎大道上空的发光横幅文案
- [SENDER_NAME] — 明信片落款（默认值：「卢卡斯 & 克莱尔」）。印于典藏巴黎节日明信片上的寄件人署名
- [CARD_WISH] — 节日明信片祝语（默认值：「金色林荫道、静谧飘雪，与难忘的冬日夜晚。」）。印于导出明信片上的祝福语
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/paris-champs-christmas-light-cinema 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/paris-champs-christmas-light-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
