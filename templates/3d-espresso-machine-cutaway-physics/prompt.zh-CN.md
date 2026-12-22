> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 意式咖啡机剖面物理模拟

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND_NAME] 构建一座极具触感与工业设计美学的 Three.js 3D 意式咖啡机剖面物理工作室，展示「[MACHINE_MODEL]」（「[PHYSICS_BADGE]」、「[FOLEY_TAG]」）。将雕塑感十足的意式浓缩咖啡机安置于温润胡桃木与水磨石精品咖啡吧台之上，配利落定向建筑棚拍布光（`#14110F` 深焙浓缩暗影工作室界面、拉丝紫铜 `#C87A4B`、油脂金 `#E3A857`、温润雪花石白 `#F5EFE6` 排版文字）：(1) **匠心双锅炉咖啡机 + 顺滑 `0%–100%` 透明剖视滑块** — 精雕外观支持 4 款材质饰面切换（`拉丝精钢与胡桃木`、`哑光黑曜与黄铜`、`托斯卡纳鼠尾草与橡木`、`经典奶油白与紫铜`），配双机械指针压力表（锅炉 Bar + 冲煮头 Bar 实时指针动画！）、可拨动胡桃木萃取拨杆、滚花蒸汽旋钮、不锈钢沥水格栅、带陶瓷浓缩杯的温杯架，以及锁合于镀铬冲煮头的无底裸把粉碗。拖动 `剖视透视` 滑块即可将外机身面板平滑淡化为半透明建筑玻璃，显露内部结构：双枚闪耀的**紫铜萃取与蒸汽锅炉**（带发光 PID 加热管）、隔热水箱、旋转叶片泵、紫铜热虹吸管路（内含蓝→琥珀→绯红温度分色的加压水流发光粒子），以及粉碗内受压咖啡粉饼的剖面！；(2) **真实达西定律意式萃取物理与实时变压曲线** — 调节研磨细度（`180–420 µm`）、粉量（`16.0–22.0g`）、冲煮水温（`88.0–96.0°C`），并可在 **4 条经典变压曲线**间切换（`经典 9-Bar 恒压`、`弹簧拉杆 9→4 Bar 递减`、`低压预浸泡闷蒸`、`6-Bar 高流率快萃`）——点击 `启动萃取`（或拖拽 32 秒萃取时间轴！）即可驱动胡桃木拨杆物理动作、泵压攀升，呈现粘稠的**蜂蜜金虎斑纹浓缩液柱**从无底粉碗缓缓流入透明玻璃杯，杯内深色浓缩液与金黄油脂层真实上涨，并在研磨过细堵粉（`>11 Bar, <0.4 ml/s`）或过粗通道效应（苍白急流）时即时预警！；(3) **交互式万向蒸汽棒与绵密微奶泡** — 切换 `释放蒸汽` 从不锈钢蒸汽嘴喷射涡旋体积蒸汽粒子，并伴随真实 Web Audio 高压嘶鸣声；(4) **实时双轴萃取遥测与风味罗盘** — 32 秒实时 SVG 曲线同步绘制压力（Bar）、流速（ml/s）与液重（g），并计算萃取率（`% EY`）、总溶解固体（`% TDS`）、粉液比（`1:2.1`）以及感官风味判定（`甘甜醇厚 / 萃取不足偏酸 / 过度萃取偏苦`）；(5) **真实程序化 Web Audio 咖啡吧拟音** — 随 Bar 压力变化的低频旋转泵震动嗡鸣、柔和锅炉微沸声、浓稠油脂落杯细流声、镀铬拨杆清脆咔哒声与蒸汽棒嘶鸣（带静音开关）；(6) **纯离线专业导出** — 20 秒剖视萃取影院级 `.webm` 影片（镜头从外观丝滑环绕至紫铜内构剖视再切入无底萃取微距 + 完整咖啡师拟音！）、2x 影棚渲染静帧 `.png` 以及可打印冲煮参数配方卡 `.png` / JSON 导出。

- 目标受众：精品咖啡发烧友、咖啡师、工业设计师、机械物理教育者及硬件产品营销人员。
- 核心目标：打造博物馆级别的 3D 机械剖视与真实萃取物理工作室，调节研磨度与压力即可直观改变内部锅炉水流、蜂蜜金油脂流注、遥测曲线与声学拟音。
- 风格基调：米兰匠艺工业工程美学：闪耀紫铜锅炉、温润车削胡桃木、宛如高级制表般的精密机械压力表。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包 `@fontsource/fraunces`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 设计 28–36+ 个职责清晰的 TypeScript 模块，分布于 `src/espresso/`（`physicsModel.ts` 达西渗流粉饼水阻、预浸泡润湿、流速 ml/s、液重 g、%EY、%TDS 与风味平衡求解器；`profiles.ts` 4 条标志性变压曲线与 4 款机身材质饰面；`store.ts` 实时调参拨豆与萃取时间轴状态）、`src/scene/`（`machineExterior.ts` 雕塑感精钢/黑曜石机身、胡桃木拨杆、双枚 CanvasTexture 动态指针压力表、温杯架与沥水格栅；`internalCutaway.ts` 闪耀紫铜萃取/蒸汽双锅炉、PID 发热盘管、旋转叶片泵、热虹吸紫铜管与温度分色加压水粒子；`portafilterPour.ts` 无底粉碗、粘稠蜂蜜金浓缩液柱动画、双层透明玻璃杯与逐渐升高的分层油脂；`steamJet.ts` 万向蒸汽棒与体积蒸汽微泡粒子发射器；`espressoEngine.ts` Three.js 棚拍灯光、20 秒剖视运镜编排、OrbitControls 与 `preserveDrawingBuffer`）、`src/audio/`（`baristaAudio.ts` 程序化旋转泵低鸣、锅炉微沸、拨杆咔哒、浓缩滴落与蒸汽棒轰鸣，接驳 `MediaStreamDestination`）、`src/exporters/`（`webmBaristaFilm.ts` + `recipeCardPng.ts`）以及 `src/components/`（`TopBar.tsx`、`EspressoViewport.tsx`、`ExtractionGraph.tsx`、`BaristaInspector.tsx`、`ShotTimeline.tsx`、`ExportModal.tsx`）。
  - 首屏预构图锁定在令人过目难忘的剖视微距主视角（剖视度 65%、萃取进程 `t=14.2s` 黄金中段！），清晰展露内部闪耀紫铜锅炉与发光热力水流，同时无底手柄正将浓郁蜂蜜金浓缩液柱倾入半满玻璃杯并积聚厚实油脂，双表 9.0 Bar 指针与萃取曲线锐利发光！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端开展全面验证，测试 0%→100% 剖视切换、全部 4 款机身饰面、全部 4 条变压曲线、研磨/粉量/水温调节对物理结果的影响、启动萃取动画、蒸汽喷射、20 秒影院模式及导出弹窗，确保零控制台或 WebGL 报错。

## 变量
- [BRAND_NAME] — 意式咖啡机工坊名称（默认值：「琥珀机坊」）。虚构的意式咖啡硬件品牌
- [MACHINE_MODEL] — 默认机型名称（默认值：「IX 号机 · 双锅炉剖视版」）。初始机型规格
- [PHYSICS_BADGE] — 物理引擎徽章（默认值：「达西渗流 · 9-Bar 变压 · TDS」）。萃取仿真标签
- [FOLEY_TAG] — 音效徽章（默认值：「旋转泵 + 蒸汽拟音」）。声景标签
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/3d-espresso-machine-cutaway-physics（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-espresso-machine-cutaway-physics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
