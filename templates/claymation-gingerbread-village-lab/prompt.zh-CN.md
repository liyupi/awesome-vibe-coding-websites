> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黏土动画姜饼村实验室

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
由 [BAKERY_BRAND] 打造的暖心触感 **Three.js 3D 定格黏土动画姜饼村搭建器与节日礼遇工坊**，开篇即呈现一座热闹温馨的童话姜饼小镇，专为 [RECIPIENT_NAME] 题献、寄赠人署名为 [SENDER_NAME]，小镇入口拱门上以手挤糖霜写就祝福牌匾「[VILLAGE_SIGN]」。整体以阳光烘焙童话屋的暖萌质感定调（`#2A1B16` 烘烤可可棕底色、`#3D2820` 肉桂胡桃木界面托盘、`#FFF8EE` 打发蛋白糖霜奶白、`#C8763E` 烘焙姜饼陶土橘、`#D9383A` 薄荷拐杖糖红、`#3E8E63` 霜糖薄荷松果绿、`#FFBE55` 暖甜糖窗蜂蜜光），精工锻造一款令人爱不释手的掌中玩具：（1）**奶油蛋糕转盘上的预设童话 3D 小镇**——圆形木质烘焙转盘之上堆叠着手捏蛋白霜雪丘与一条泛着温润光泽的**热可可小河**（河面漂浮迷你棉花糖！），16 块可点击地块默认已错落排布成迷人的初始小镇（确保首屏即刻洋溢纯手工定格动画魔力！），环绕柔光箱暖调布光与轻盈飘落的糖粉雪花；（2）**8 款手捏可食用黏土积木组件**——点击任意地块即可摆放、替换或旋转（按 `R` 键或旋转按钮）：`姜饼烘焙小屋`（透出暖光的拱形糖玻璃窗 + 波浪糖霜屋檐 + 吐出棉花烟圈的烟囱）、`薄荷糖风车`（缓缓转动的拐杖糖风车叶）、`糖果钟楼`（摇曳鸣响的金色杏仁糖铃铛）、`软糖松树林`（哑光绿黏土松树点缀晶亮浆果软糖）、`糖霜小拱桥`、`热可可市集摊位`、`棉花糖雪人与街灯`，以及`糖霜礼盒小屋`（点击可弹开隐藏的节日密语！），另附 3 套一键切换的精选小镇布局预设（`肉桂山谷`、`薄荷糖岭`、`星光烘焙坊`）；（3）**正宗 12fps 定格黏土动画与 60fps 丝滑模式一键切换**——可随时开启真实的 12fps 阶梯抽帧定量效果，作用于转动风车叶、升腾烟囱棉团、微晃雪人、摇曳松树与飘落糖雪（更融入细腻的手工捏制微颤感！），并搭配 **3 种光影氛围**（`暖炉晨光`、`琥珀烘焙暮色`、`星辉糖夜`）；（4）**欢快铝板琴与烘焙工坊拟音 Web Audio**——摆放积木时发出软糯的黏土轻拍声，旋转时伴随轻脆木质拨动声，配合 3 首俏皮节日铝板琴旋律与温暖炉火/烤箱轻响氛围音；（5）**定制糖霜牌匾、`#gift=` 分享链接与明信片 PNG / 定格动画 WebM 导出**——自由编辑 `[RECIPIENT_NAME]`、`[SENDER_NAME]`、`[VILLAGE_SIGN]`（实时手挤渲染在 3D 小镇糖霜拱门上！），一键复制完整保存自定义布局的 `#gift=` 分享链接、下载 2x 童话明信片 PNG，或录制 12 秒同步铝板琴原声的**定格动画节日转盘 `.webm` 短片**！

- 目标受众：家庭、挚友、插画师、独立创作者，以及任何想送出一份充满童趣与手作温度的 3D 圣诞姜饼村礼物的人。
- 核心目标：从第一帧起就散发温暖治愈的手工黏土魅力，邀请访客亲手重排姜饼小屋、切换 12fps 定格抽帧，并将亲手搭建的美味童话小镇寄给心爱之人。
- 整体基调：俏皮、温馨、纯手工绘本温度：烘烤肉桂暖棕、晶亮糖霜花边、Q 弹黏土物理反馈与清脆欢快的铝板琴声。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fredoka (OFL-1.1)、@fontsource/nunito (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 单独拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/fredoka（500、600、700）、@fontsource/nunito（400、600、700）与 @fontsource/jetbrains-mono（400、500）。
  - 架构 18 个以上模块化 TypeScript 源码文件，分布于 src/clay/（clayMaterials.ts 程序化微指纹凹凸哑光软陶材质、烘烤姜饼颗粒纹理、晶亮蛋白糖霜清漆与拐杖糖条纹纹理；buildingPieces.ts 8 款精雕细琢的程序化 Three.js 黏土积木，内含旋转风车叶、摇摆铃铛、烟囱棉花烟圈与发光糖窗；turntableBase.ts 木质蛋糕转盘、手捏雪丘、带棉花糖的亮面热可可溪流，以及支持实时 Canvas 纹理渲染的手挤糖霜祝福拱门牌匾；villageScene.ts Three.js 渲染器，配备影棚暖柔光箱照明、3 套晨/暮/夜光影氛围、12fps 定格抽帧与 60fps 时钟切换、带挤压拉伸弹性落位动效的射线拾取地块摆放与糖粉飘雪）、src/audio/（bakeryAudio.ts 程序化 Web Audio 铝板琴旋律、黏土软拍声、糖霜轻响、钟声与暖炉轻爆音及 MediaStreamDestination 音频捕获）、src/store/（villageStore.ts 管理 3 套初始布局、撤销/重做与 `#gift=` URL 编解码）、src/exporters/（exportVillage.ts 2x 明信片 PNG 与定格动画 WebM 导出）以及 src/components/（BakeryHeader.tsx、VillageCanvas.tsx、PiecePaletteDock.tsx、GiftBannerDrawer.tsx、ExportModal.tsx）。
  - 默认以「琥珀烘焙暮色」下的「肉桂山谷」完整初始小镇开场，使蜂蜜色发光糖玻璃窗、温润姜饼饼墙、垂坠蛋白糖霜、缓缓转动的薄荷糖风车以及「[VILLAGE_SIGN]」糖霜牌匾瞬间释放治愈魔力。
  - 当 WebGL2 不可用时提供优雅的 Canvas2D 插画版小镇降级视图，严格保证零控制台报错、零公历年份、零 `<a href='./'>` 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：摆放与旋转积木、切换 12fps 定格模式、切换全部 3 套光影氛围与小镇预设、编辑糖霜牌匾、生成 `#gift=` 链接及导出弹窗。

## 变量
- [BAKERY_BRAND] — 黏土烘焙工坊名称（默认值：「糖窑手作工坊」）。虚构的温馨姜饼手作工坊名称
- [RECIPIENT_NAME] — 礼遇收件人（默认值：「林小溪」）。受邀步入姜饼小镇的收礼人
- [SENDER_NAME] — 礼遇寄赠人（默认值：「阿明与阿柔」）。在节日小镇明信片落款的寄赠者
- [VILLAGE_SIGN] — 手挤糖霜拱门牌匾文案（默认值：「冬日最暖的祝福！」）。挤绘在小镇入口糖霜拱门上的问候语
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/claymation-gingerbread-village-lab（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/claymation-gingerbread-village-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
