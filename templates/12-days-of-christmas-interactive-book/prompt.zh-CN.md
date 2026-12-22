> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 圣诞十二日互动书

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
构建一本令人叹为观止的藏家典藏版 **泥金植物插画《圣诞十二日》互动音乐绘本**（「[PRESS_NAME]」），在其藏书票扉页由 [SENDER_NAME] 题献给 [RECIPIENT_NAME]，并镌刻赠言「[DEDICATION_LINE]」。整体装帧宛如静置在暖胡桃木书桌上的工艺美术运动 / 凯尔姆史考特 风传世冬日对开本古籍（`#211712` 暖胡桃木书房桌面背景、`#F7F1E3` 手工抄造奶油棉浆羊皮纸页、`#EFE6D2` 毛边中缝书脊阴影、`#1F3328` 森林版画墨色、`#9E2A2B` 威尼斯泥金绯红、`#CFA03E` 抛光流光金箔、`#264966` 冬夜普鲁士蓝点缀），以 24 个以上模块化 TypeScript 文件工程化打造：(1) **触感精装翻开对开本与 3D 翻页引擎** —— 逼真的双页摊开跨页，配有亚麻硬壳封板边框、柔和的中央装订书沟阴影、垂落书页间的绯红丝带书签、鎏金四角卷草花饰、丝滑的 3D CSS 透视卷页过渡（支持上一页/下一页箭头、键盘方向键或滑动翻页！），以及清脆逼真的 **Web Audio 羊皮纸翻页拟音**；(2) **全部十二日逐日精绘的专属动态插画图版** —— 封面/藏书票扉页（`献给 [RECIPIENT_NAME]`、`[DEDICATION_LINE]`、`[SENDER_NAME]` 与交互式金蜡封印）外加全部 12 幅独立手绘动态 Canvas2D 插画图版（第 1 日：枝叶轻曳的金色梨树与欢唱鹧鸪；第 2 日：掠过橄榄枝的一对莹光斑鸠；第 3 日：香草花环中的三只华丽法国母鸡；第 4 日：吐出飘浮乐谱的四只鸣禽；第 5 日：**五枚流光旋转的黄金指环**，伴随高光闪耀与星辉光晕；第 6 日：栖于鎏金蛋上的六只白鹅；第 7 日：滑过普鲁士蓝月夜涟漪水面的七只优雅天鹅；第 8 日：八盏田园提灯与挤奶木桶；第 9 日：舞厅星光下翩跹旋转的九位剪影舞者；第 10 日：跃过积雪拱门的十位纹章骑士；第 11 日：吹奏出金色风带旋律的十一位风笛手；第 12 日：鼓槌有节奏敲击行进的十二位定音鼓手！）—— 点击任意图版上的元素即可触发交互动态、金箔星尘迸发与对应乐器清音！；(3) **递进式程序化 Web Audio 颂歌交响曲** —— 逼真的多乐器合成器（巴洛克羽管键琴、温润木笛、专为五枚金环打造的晶莹钢片琴钟声、拨弦竖琴以及欢庆小军鼓/定音鼓），支持访客点击「唱响本日」（精准演奏该跨页的递进倒数旋律！）或「自动巡览十二日」（伴随颂歌自动翻页！）；(4) **泥金左页排版与十二日罗马数字书带** —— 华丽的泥金首字下沉花体字母、与音乐播放同步点亮的韵律诗行高亮，以及交互式底部 `扉页 · I – XII` 罗马数字快速跳转栏；以及 (5) **可定制藏书票 `#gift=` 传世分享链接、2 倍可打印泥金插画图版 PNG（当前页！）与绘本巡览 `.webm` 影片导出**！

- 受众：亲子家庭、陪伴孩子共读的父母、书籍艺术藏家、插画师，以及寻求温暖且极具艺术价值的圣诞传世礼物的人士。
- 目标：让访客为互动泥金手抄本的精湛匠艺发出惊叹——十二日中的每一日都倾注心血独立插绘、灵动运转、可触可点并洋溢音乐生机。
- 调性：传世绘本的奇幻温情：暖奶油棉浆羊皮纸、流光溢彩的金箔、细腻的植物版画线条、轻柔的羽管键琴清音与隽永的炉边怀旧感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/eb-garamond (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/cormorant-garamond (600, 700, 600-italic)、@fontsource/eb-garamond (400, 500, 600, 400-italic) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 24 个以上模块化 TypeScript 文件，覆盖 src/book/（daysData.ts 包含扉页与第 1–12 日的完整诗节、罗马数字、音乐动机与植物学图注；drawHelpers.ts 羊皮纸肌理、金箔流光渐变、冬青植物边框与木刻排线绘制工具；plates1to4.ts 第 1–4 日专属动态 Canvas2D 艺术图版；plates5to8.ts 第 5–8 日专属动态 Canvas2D 艺术图版，含流光五枚金环与天鹅；plates9to12.ts 第 9–12 日专属动态 Canvas2D 艺术图版，含舞者、笛手与鼓手；IlluminatedPlateCanvas.tsx 60fps 交互动态画布，支持点击星尘与乐器触发；BookSpread.tsx 3D 透视翻页对开本，左页首字下沉诗节、右页动态插画图版；FrontispieceSpread.tsx 可定制藏书票题献扉页）、src/audio/（carolSymphonyAudio.ts 程序化 Web Audio 羽管键琴、木笛、钢片琴、竖琴、小军鼓/定音鼓 + 羊皮纸翻页摩挲声 + 递进诗节音序器 + MediaStreamDestination）、src/store/（支持 #gift= 编解码的 bookStore.ts）、src/exporters/（exportStorybook.ts 导出当前跨页 2 倍可打印泥金图版 PNG 与绘本巡览 WebM）以及 src/components/（LibraryHeader.tsx、RomanChapterBar.tsx、DedicationDrawer.tsx、ExportModal.tsx）。
  - 打开后立即停留在第 I 日（「梨树上的鹧鸪」）——同时允许访客轻松回翻至藏书票扉页或继续向后翻阅至第 XII 日——使首屏第一时间展现华丽的摊开泥金双页绘本、金箔植物插画、首字下沉诗行与流光罗马数字跳转带！
  - 确保 390x844 移动端阅读丝滑流畅（上方动态插画、下方诗节卡片的整洁纵排布局，支持滑动/轻点翻页），零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端与 prefers-reduced-motion 进行全面验收：翻阅扉页、第 I 日、第 V 日（五枚金环）、第 VII 日（天鹅）与第 XII 日（鼓手），点击插画画布验证金箔星尘响应，自定义藏书票题献，测试 #gift= 分享链接，并验证 PNG/WebM 导出弹窗。

## 变量
- [PRESS_NAME] — 传世出版社印记（默认：「壁炉石印书馆」）。虚构的泥金绘本出版社名称
- [RECIPIENT_NAME] — 绘本题献收礼人（默认：「知夏」）。印制于藏书票扉页图版之上
- [SENDER_NAME] — 赠书人落款（默认：「清姨与星河」）。签署于扉页之上
- [DEDICATION_LINE] — 扉页题献赠言（默认：「愿十二日的乐韵与金箔魔法，照亮每一个冬日。」）。铭刻在封内的专属家庭题献
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/12-days-of-christmas-interactive-book（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/12-days-of-christmas-interactive-book?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
