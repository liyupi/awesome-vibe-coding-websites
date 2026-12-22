> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圣诞发条布谷鸟木屋

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
构建一座令人惊艳的传世钟表级 **Three.js 3D 瑞士黑森林圣诞布谷鸟与机械人偶钟**（「[WORKSHOP_NAME]」），由 [SENDER_NAME] 铭刻赠予 [RECIPIENT_NAME]，黄铜铭牌镌刻着「[PLAQUE_INSCRIPTION]」。整体风格宛如大师级制表师的温馨冬日工坊（`#140D0A` 暖深胡桃木护墙板背景、`#241712` 制表师工作台抽屉、`#6B3F24` 手雕黑森林胡桃木木屋、`#E2B857` 精密制表黄铜齿轮、指针与钟摆叶、`#B91C1C` 彩绘阿尔卑斯木窗猩红、`#1F4A36` 彩绘松木常青饰边、`#F6EFE2` 积雪木瓦屋檐与罗马表盘象牙白），以 24 个以上模块化 TypeScript 文件工程化打造：(1) **手雕积雪屋顶黑森林圣诞木屋与摇摆钟摆** —— 精雕细琢的木屋配有积雪坡面木瓦屋顶、微型冰柱、雕花冬青门楣、散发暖光的罗马数字表盘（`I–XII`）及平滑扫动的镂空华丽黄铜指针、顶部弹簧铰链红金布谷鸟阁楼小窗、饰有发光微型圣诞树与花环的下层木质阳台、平滑摆动并动态镌刻 `[RECIPIENT_NAME]` 的**雕花橡叶黄铜钟摆**，以及悬挂在闪亮黄铜链条上的 3 枚雕塑感**铸铁松果重锤**（点击任意松果或「上链重锤」按钮，重锤会伴随清脆棘轮咔嗒声明显上升并补充动力储备！）；(2) **整点报时全套机械人偶编舞** —— 点击「敲响圣诞整点！」（或直接点击布谷鸟小窗门！）即可触发完整欢乐演出：上方小窗弹开，一只彩绘关节可动的**冬日布谷鸟鸣禽**滑出，伴随逼真的「布谷！布谷！」鸣叫同步点头、张喙、振翅；与此同时，下方亮灯阳台上的一座**载有 4 位木雕圣诞报佳音歌者与小雪人的旋转木质转盘**缓缓现身，伴随阿尔卑斯八音盒颂歌优雅旋转！；(3) **X 光透视镂空机芯检视模式** —— 切换「X 光透视机芯」可将手雕胡桃木外壳优雅地变为半透明，展露 **14 枚程序化咬合的黄铜擒纵齿轮、锚式擒纵叉、摆轮与音钉报时滚筒**，按精确齿比实现机械同步运转！；(4) **4 组钟表大师镜头与工坊灯光** —— 提供「木屋主视角环绕」、「布谷鸟阁楼微距」、「内部齿轮机芯视图」与「钟摆与松果低仰角」4 组机位，以及「炉火暖意」/「冬日晨光」/「烛光午夜」3 种灯光氛围与交互式「拨动时针」表盘调节器；(5) **程序化 Web Audio 钟表拟音与传世礼物导出（`#gift=`）** —— 与钟摆精准锁相的机械 `滴……答……` 声、黄铜链条棘轮上链声、逼真的双管木质风箱「布谷」哨声、深沉共鸣的螺旋报时音簧与清脆阿尔卑斯颂歌音梳，外加可自定义的钟摆黄铜铭牌（支持 `#gift=` 分享链接）、**2 倍高清制表师礼赠证书 PNG** 及 **20 秒完整整点机械人偶演出 `.webm` 影片导出**！

- 受众：钟表与精密机械爱好者、手工艺与机械玩具收藏者、亲子家庭，以及寻求令人赞叹的触感 3D 圣诞传世好礼的送礼人。
- 目标：呈献纯粹的机械奇观——每一枚齿轮滴答咬合、松果重锤上链回升、布谷鸟探身欢唱、报佳音木偶翩跹起舞，还可开启 X 光透视一窥鲜活运转的黄铜机芯。
- 调性：旧世界瑞士工坊的温润匠心：手工擦蜡胡桃木、熠熠生辉的精密黄铜齿轮、覆雪雕花屋檐、惬意的滴答韵律与欢欣的机械人偶魔力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/fraunces (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 24 个以上模块化 TypeScript 文件，覆盖 src/clock/（chaletCaseBuilder.ts 手雕胡桃木木屋、积雪坡面屋檐、冰柱、Canvas 绘制的罗马数字表盘贴图、华丽黄铜指针与 X 光透明度切换；automataBuilder.ts 铰链布谷鸟小窗、关节可动振翅冬日布谷鸟及载有 4 位木雕圣诞歌者与迷你圣诞树的旋转亮灯阳台转盘；gearworksBuilder.ts 按精确齿比驱动的 14 枚程序化直齿黄铜齿轮、锚式擒纵机构与音钉八音盒滚筒；pendulumAndWeights.ts 带动态 Canvas 铭刻铭牌的摇摆雕花橡叶钟摆及 3 枚挂在黄铜链条上的可点击铸铁松果；clockEngine.ts 限制 pixelRatio <= 1.5、支持 OrbitControls、射线检测点击松果上链/小窗触发及 4 组钟表镜头的 Three.js 控制器）、src/audio/（cuckooAudio.ts 与钟摆同步的 Web Audio 滴答声、黄铜棘轮上链、逼真双音高木风箱「布谷」鸣叫、共鸣螺旋音簧、阿尔卑斯颂歌八音盒及 MediaStreamDestination）、src/store/（支持 #gift= 编解码的 clockStore.ts）、src/exporters/（exportClock.ts 导出 20 秒整点人偶演出 WebM 与 2 倍制表师礼赠证书 PNG）以及 src/components/（WorkshopHeader.tsx、ClockViewport.tsx、HorologyDock.tsx、PlaqueEngraverDrawer.tsx、ExportModal.tsx）。
  - 页面加载后立即以「炉火暖意」灯光下的「木屋主视角环绕」呈现积雪手雕黑森林圣诞木屋：钟摆平缓摇荡、松果重锤泛着金属光泽、暖光罗马表盘点亮，并展示醒目的金色「敲响圣诞整点！」与「X 光透视机芯」控制坞。
  - 当 WebGL2 不可用时提供手绘风格的钟表 Canvas2D 降级视图；确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 进行全面验收：触发「敲响圣诞整点」（验证布谷鸟探出鸣叫且歌者转盘旋转）、切换 X 光透视机芯、点击松果重锤上链、切换全部 4 组机位、自定义黄铜铭牌与 #gift= 链接，并验证 PNG/WebM 导出弹窗。

## 变量
- [WORKSHOP_NAME] — 制表工坊名称（默认：「黑森林钟表工坊」）。虚构的黑森林手工制表工坊
- [RECIPIENT_NAME] — 铭刻收礼人姓名（默认：「林川」）。镌刻于黄铜橡叶钟摆与礼赠证书之上
- [SENDER_NAME] — 送礼人落款（默认：「清羽与明轩」）。签署于制表师礼赠证书之上
- [PLAQUE_INSCRIPTION] — 钟摆黄铜铭文（默认：「愿冬日每一声报时，都回荡着温暖与奇遇。」）。展示于礼赠证书与钟摆铭牌的赠言
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-christmas-clockwork-cuckoo-chalet（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-christmas-clockwork-cuckoo-chalet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
