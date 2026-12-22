> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑胶唱片店与试听应用

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
构建一款温暖迷人、触感十足的**精品黑胶唱片店与唱机试听应用**（「[SHOP_NAME]」），用于由 [SENDER_NAME] 向 [RECIPIENT_NAME] 赠予一张精选黑胶密纹唱片，并在封套上附带手写寄语「[SLEEVE_NOTE]」。整体风格如沐浴阳光的东京爵士喫茶试听吧（`#F5EFE4` 温润档案封套米白、`#E8DEC9` 试听吧亚麻底色、`#261A14` 烘焙胡桃木唱片箱与深墨、`#C83E2B` 发烧唱头朱红、`#D9A441` 机加工黄铜唱臂与烫金侧标 Obi、`#1F4A42` 祖母绿彩胶点缀），规划 24+ 模块化 TypeScript 文件：（1）**交互式 3D 透视木质唱片箱（8 张原创精绘专辑！）**——支持实体手感前后翻阅 8 张精品原创 LP 封套（`01 · 午夜喫茶爵士`、`02 · 科帕卡巴纳雨季波萨`、`03 · 壁炉假日摇摆`、`04 · 京都站台 Lo-Fi`、`05 · 霓虹高架合成器`、`06 · 维也纳冬日弦乐`、`07 · 峡湾氛围漂流`、`08 · 天鹅绒模拟灵魂乐`），每张均呈现独一无二的程序化 Canvas2D/SVG 现代主义封面艺术、日式烫金侧标 Obi、半透明彩胶配色（`琥珀金`、`红宝石烟熏`、`钴蓝冰晶`、`祖母绿泼墨`、`奶油大理石` 等）以及精致内页文案；（2）**直驱唱机试听舞台 Canvas（`60fps`）**——选中唱片后，彩色黑胶从纸质封套中丝滑抽出并落上拉丝金属转盘；点击**「落针 / 播放」**后，铰接黄铜唱臂优雅摆入旋转纹路，伴随真实唱针落盘声 `thump-kshhh!`，呈现随旋转流动的高光纹路、实时 `33 / 45 RPM` 转速与 `±8% 音高` 推子、可交互**转盘拖拽定位/搓碟**，以及细腻跳动的模拟 VU 电平表指针；（3）**8 首风格迥异的程序化 Web Audio 原创编曲 + 黑胶炒豆底噪引擎**——8 张专辑中的每一张均触发完全独立的和弦进行、音色质感、速度与律动编排（Rhodes 电钢/立式贝斯爵士、尼龙弦波萨、雪橇铃假日摇摆、复古颗粒 Lo-Fi 电钢、Juno 琶音合成器波、温暖弦乐四重奏、冰川氛围铺底、Rhodes 灵魂乐），并可自由叠加调节 `黑胶底噪` 与 `模拟暖色 EQ`；以及（4）**手写赠礼混音封套（`#gift=`）、2x 藏家 LP 封套 PNG 与旋转黑胶 `.webm` 短片导出**！

- 目标受众：音乐爱好者、黑胶发烧友、独立设计师、移动应用爱好者，以及喜爱互赠精选音乐礼物的朋友。
- 核心目标：让翻阅木箱里一张张精美的专辑封套、为 8 张风格各异的彩色黑胶落下唱针的体验自然温润、真实动人、令人流连忘返。
- 语调风格：东京爵士喫茶的模拟温情：日光米白纸张、手工打磨胡桃木唱片箱、泛着光泽的彩胶纹路与真挚考究的音乐手作感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/fraunces (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 24+ 模块化 TypeScript 文件中完成架构组织：src/shop/（catalogData.ts 8 张原创唱片数据，含独立彩胶配色、BPM、调式、曲目单与内页手记；AlbumArtCanvas.tsx 为全部 8 张专辑定制的程序化 Canvas2D/SVG 封面绘板；RecordCrate3D.tsx 带翻页物理与唱片滑出动画的 3D 透视木箱浏览器；TurntableCanvas.tsx 60fps 直驱转盘，含半透明彩胶音纹、旋转中心碟标、镜面高光、铰接黄铜唱臂与可拖拽搓碟/定位）、src/audio/（vinylSynthEngine.ts 8 套真正风格迥异的程序化 Web Audio 乐曲循环 + 落针拟音 + 可调灰尘炒豆声 + 33/45 RPM 音高缩放 + MediaStreamDestination 录制轨）、src/store/（shopStore.ts 含 #gift= 精选唱片题献编解码）、src/exporters/（exportVinyl.ts 2x 藏家 LP 封面与 Obi 侧标 PNG 导出 + 15 秒旋转黑胶 WebM 视频导出）及 src/components/（ShopHeader.tsx、ListeningDeckControls.tsx、LinerNotesCard.tsx、GiftSleeveModal.tsx、ExportModal.tsx）。
  - 首帧直接以日光暖米色喫茶美学开场，「01 · 午夜喫茶爵士」已安放在胡桃木直驱唱机上，旁侧为可翻阅的 8 碟木质唱片箱与醒目的朱红色「落针 · 播放黑胶」主按钮。
  - 确保唱片碟标与编号绝不出现公历年份，390x844 移动端具备舒顺的唱片店试听人机体验，零控制台报错、零 <a href='./'> 链接。

## 变量
- [SHOP_NAME] — 精品唱片店名称（默认：「喫茶黑胶行」）。原创东京风格黑胶试听唱片店
- [RECIPIENT_NAME] — 赠予聆听者姓名（默认：「林晚」）。手写于赠礼黑胶 Obi 侧标与封套上
- [SENDER_NAME] — 选片人署名（默认：「周砚」）。落款于精选黑胶赠礼卡片上
- [SLEEVE_NOTE] — 封套手写寄语（默认：「落下唱针，斟一杯热饮，让 A 面慢慢旋转。」）。展示于赠礼封套与导出 PNG 的寄语
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/vinyl-record-shop-listening-app（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vinyl-record-shop-listening-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
