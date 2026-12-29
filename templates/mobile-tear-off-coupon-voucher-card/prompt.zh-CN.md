> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端撕拉优惠券卡片

请严格按照以下规范构建此页面。将所有 [VARIABLES] 替换为你自己的值，其余布局、配色、字体与动效规范保持不变。

## 简介
为 [BRAND] 构建一个独立、零装饰外框的「移动端撕拉优惠券卡片」交互 UI 组件，居中呈现在纯净的暖象牙色摄影棚画布（`#F6F2EA`）之上。核心主体是一张复古花边齿孔凸版印刷优惠券，呈现 [OFFER_TITLE] 的 [OFFER_AMOUNT] 礼遇，以锐利的纵向虚线撕裂齿孔与上下半圆缺口连接左侧暖棉纸主券面与右侧焦朱砂烫金撕拉副券。拖拽或轻点即可撕下右侧领取副券，伴随逼真的纸张铰链倾角旋转、克制的几何彩纸微芒、倾斜盖下的「CLAIMED」油墨印章、可一键复制的 [PROMO_CODE] 优惠码以及即时「重置礼券」按钮。同时配备固定在 `fixed bottom-4 right-4` 并标记 `data-vf-stage-chrome` 的精简浮动 Controls 与 Code 胶囊。

- 目标受众：希望在不引入沉重图形库的前提下打造高记忆点实体感礼券核销交互的电商产品设计师、创意前端工程师及移动端 Web 团队。
- 核心目标：在纯净暖象牙色零装饰摄影棚舞台上呈现博物馆级花边齿孔纸质礼券，融合真实拖拽撕拉物理、Web Audio 撕纸音效合成、油墨印章盖章编排、烫金主题预设与一键 TSX 导出。
- 视觉气质：手作凸版印刷暖意——棉质象牙纸、焦朱砂印油、拉丝烫金边框与锐利触感齿孔工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/` 在任意静态子路径下正常运行。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/fraunces`（600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/content.ts` 中集中管理礼券文案、序列号、变量绑定（[BRAND]、[OFFER_AMOUNT]、[OFFER_TITLE]、[PROMO_CODE]）以及 3 套烫金配色预设（朱砂烫金、墨绿黄铜、午夜古铜）。
  - 在 `src/components/TearOffVoucherCard.tsx` 中实现独立可复用组件，采用锐利内联 SVG 花边齿孔路径、上下圆形撕口缺口、细腻纸张颗粒肌理、统一 Pointer Events 驱动的真实拖拽铰链倾角旋转与临界撕断、几何彩纸火花粒子层、倾斜 SVG「CLAIMED」油墨印章显影及一键复制优惠码。
  - 在 `src/audio.ts` 中通过 Web Audio API 纯代码合成逼真的短促滤波白噪撕纸声、拖拽沿齿孔的细微棘轮滴答声以及温润橡胶盖章落印声（仅在首次用户手势后启动，可在 Controls 中开关）。
  - 在 `src/codeSnippet.ts` 中提供干净可一键复制的独立 `TearOffVoucherCard.tsx` 源码字符串，供右下角 Code 抽屉展示。

## 变量
- [BRAND] — 虚构店铺或工作室发行方名称（默认：「藏红烘焙坊」）。印于优惠券顶部凸版眉条及页面 `<title>` 中。
- [OFFER_AMOUNT] — 醒目折扣或面额数字（默认：「立减 30%」）。锚定在左侧主券面的粗体展示数字。
- [OFFER_TITLE] — 可核销商品或礼遇标题（默认：「单一产地臻选豆」）。紧贴折扣数字下方的 4–8 字精炼说明。
- [PROMO_CODE] — 撕开副券后显露的可复制优惠码（默认：「ROAST-30K」）。副券分离后呈现的简短等宽字母数字码。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-tear-off-coupon-voucher-card 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你替换了变量值，请保持相同篇幅、语气与结构重写全部标题、摘要、标签与券面信息；布局、配色、字体与动效规范保持不变。
请将所有文案、素材路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

## 设计规范
### 色彩
- 暖象牙舞台 `#F6F2EA` — 纯色全屏零装饰暖纸摄影棚画布底色
- 棉质券面纸 `#FFFDF8` — 左侧主优惠券表面、Controls 浮层与锐利凸版基底
- 焦朱砂印红 `#C8432A` — 右侧可撕领取副券底色、醒目折扣主字与 CLAIMED 印章色
- 拉丝烫金 `#C9963B` — 精致双线烫金内框、微光高光、显露优惠码描边与彩纸微芒
- 浓焙墨褐 `#1C1917` — 主券面正文、竖向条码线条与高对比交互控件
- 暖灰石色 `#78716C` — 次要核销条款、撕拉微提示文案与序列号元信息
- 羊皮纸发丝线 `#E5DDD0` — 虚线撕裂齿孔、细微纸面装饰线与未撕开密码槽描边
- 墨绿烫金 `#1E4D3B` — Controls 内可切换的「墨绿黄铜」主题副券底色
- 午夜石板 `#1E293B` — Controls 内可切换的「午夜古铜」主题副券底色

### 字体排版
- 折扣主数字与编辑感礼遇标题：Fraunces (OFL)，字重 600/700
- 核销说明、操作控件与控制浮层标签：Inter (OFL)，字重 400/500/600
- 序列编号、优惠码、副券竖标与 TSX 代码片段：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距与布局：全视口居中暖象牙摄影棚舞台（`min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden`），不含任何外部页眉、导航栏或页脚。独立花边优惠券宽度为 `w-full max-w-[448px]`（在 390px 移动端无缝收束至 358px 且横向溢出为 0px）、高约 204px–216px，左侧主券面占 70%、右侧可撕副券占 30%，下方间隔 16px 设 44px 规整槽位放置重置与复制按钮。
- 圆角：券面外缘采用精密 SVG 半圆花边与上下圆形撕口缺口（肩角 12px），显露后的优惠码胶囊 10px，CLAIMED 双环印章 12px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。
- 动效：实时指针跟手撕拉：向下或向外拖动右侧副券时，副券围绕顶部齿孔铰链平滑偏转（0deg 至 22deg），撕口裂隙同步张开露出细微锯齿纸毛，迷你剪刀图标沿虚线齿孔下滑并触发轻脆 Web Audio 齿孔棘轮滴答声。
- 动效：阈值撕断（拖拽进度 `> 54%` 或单击）：副券以逼真的 480ms 抛物线重力翻落并渐隐分离，同步触发滤波白噪撕纸音效，并从撕缝迸发 18 枚拉丝金与焦朱砂几何彩纸火花。
- 动效：油墨印章落印：分离 120ms 后，倾斜的焦朱砂「CLAIMED」油墨印章干脆压印至主券右上方（`scale 1.65 -> 1.0`、`opacity 0 -> 1`、`rotate -11deg`），同时覆膜隐藏码条平滑翻转显露可一键复制的 [PROMO_CODE]。
- 动效：点击「重置礼券」让右侧副券沿齿孔弹性滑回咬合，并淡出 CLAIMED 印章；全部动效在 `prefers-reduced-motion` 下优雅降级。
- 图像与视觉：100% 纯代码绘制的 SVG 花边礼券轮廓、细腻 `fractalNoise` 纸张纹理、内联 SVG 序列条码、做旧 SVG 橡胶印章、拉丝金属 CSS 微光与 Lucide 矢量图标，零外部图片或 CDN 请求。

## 页面与区块
### [BRAND] — 移动端撕拉优惠券卡片 (`index.html`)
1. **纯净零装饰暖象牙摄影棚舞台** — 纯色暖象牙摄影棚底布（`#F6F2EA`）铺满整个视口，为居中的独立纸质礼券留出温润留白。舞台外围严禁出现页眉、营销主标题、介绍段落、导航栏、假手机边框或页脚，仅居中呈现交互式撕拉优惠券组件。
   布局：全视口居中纵向弹性容器（`min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden`），在 1440x900 桌面端与 390x844 移动端均实现 0px 横向溢出。
   动效：沉静暖纸纯底，将全部实体动感聚焦于铰链撕拉副券、烫金彩纸火花与油墨落印。
2. **花边齿孔可撕优惠券卡片** — 触感十足的两段式手作凸版优惠券（`w-full max-w-[448px]`、高约 210px、细腻多层纸张贴地阴影），左右外缘呈精密半圆花边，纵向虚线撕裂齿孔上下各开半圆缺口，将左侧主券（70%）与右侧领取副券（30%）利落分隔。左侧主券（`#FFFDF8` 棉纸底配细微 SVG 纸纹与 `#C9963B` 拉丝烫金细双框）：顶部展示几何印徽、[BRAND]（「藏红烘焙坊」）与等宽编号「NO. 0842-K」（严禁出现任何日历日期或年份）；核心区呈现醒目展示字 [OFFER_AMOUNT]（「立减 30%」，粗体 Fraunces `#C8432A`）与 [OFFER_TITLE]（「单一产地臻选豆」）；底部展示核销说明（「单次工坊礼遇 · 长期有效」）以及触感优惠码框——撕开前覆有烫金遮罩（「••••-•••• · 撕开副券显示」），撕开后平滑翻转显露可一键复制的 [PROMO_CODE]（「ROAST-30K」）及行内复制按钮。右侧撕拉副券（`#C8432A` 焦朱砂底配 `#C9963B` 烫金细框、内联 SVG 竖向条码、旋转等宽提示「TEAR TO CLAIM」、外侧花边齿缘与停驻在顶部缺口的迷你剪刀图标）：支持鼠标/触控拖拽实现真实铰链偏转、锯齿撕口张开与剪刀随动下滑，也支持单击自动撕开。撕拉进度越过 54% 即在安全视口内优雅翻落脱离，撕缝迸发 18 枚烫金与朱砂几何微芒，并由倾斜双环焦朱砂「CLAIMED」印章干脆落印券面。
   布局：居中 `relative w-full max-w-[448px]` 容器，为副券旋转与彩纸粒子预留充足纵向无遮挡空间，同时外层舞台设置 `overflow-x-hidden` 保证 390px 移动端零横向滚动。
   动效：1:1 拖拽铰链旋转、剪刀沿虚线同步推进、抛物线翻落分离、18 枚彩纸火花迸发、印章弹性落印及烫金遮罩翻牌显码。
3. **行内撕拉提示与领取后重置条** — 紧贴礼券正下方（间距 16px）设 40px 极简自适应操作条：未撕开时呈现轻柔触感引导（「向下拖拽右侧副券或点击撕开」）与面向键盘/无障碍用户的轻量「撕开副券」幽灵按钮；撕开领取后切换为深墨色「复制 [PROMO_CODE]」胶囊（点击切为翡翠对勾「已复制！」）及干脆的「重置礼券」按钮（`RotateCcw` 图标），一键将副券弹性拼回齿孔。
   布局：居中 `w-full max-w-[448px] h-10 mt-4 flex items-center justify-center gap-2.5`。
   动效：未撕提示与领取后复制/重置胶囊之间 180ms 平滑交叉淡变。
4. **右下角浮动 Controls 与 Code 胶囊** — 极简暖纸摄影棚控制条严格固定在 `fixed bottom-4 right-4`，并由带精确属性 `data-vf-stage-chrome` 的单一容器包裹，使缩略图与悬停视频录制自动将其隐藏。容器内仅放两枚暖象牙磨砂胶囊（`bg-[#FFFDF8]/92 backdrop-blur-md border border-[#1C1917]/12 text-[#1C1917]`）：(1)「Controls」（`SlidersHorizontal` 图标），点击向上展开暖纸浮层，内含烫金主题切换（「朱砂烫金」/「墨绿黄铜」/「午夜古铜」）、纸张阻力切换（「脆纸」/「厚卡纸」）、Web Audio 撕纸音效开关、快捷演示触发按钮（「一键撕开领取」「重置礼券」），以及静置在 Controls 浮层最底部的 11px [CREDIT] 署名链接；(2)「Code」（`Code2` 图标），点击打开居中代码弹窗，展示可一键复制的独立 `TearOffVoucherCard.tsx` React + TypeScript + Tailwind 源码及复制成功确认。
   布局：`fixed bottom-4 right-4 z-50 flex items-center gap-2` 容器并标注 `data-vf-stage-chrome`；Controls 浮层与 Code 弹窗严格控制在 390px 移动端视口宽度内。
   动效：Controls 浮层 160ms 向上缩放淡入，以及复制代码后的勾选图标平滑切换。

## 素材
- icon：通过 `lucide-react` (ISC) 安装：`Scissors`、`Copy`、`Check`、`RotateCcw`、`Sparkles`、`SlidersHorizontal`、`Code2`、`X`、`Volume2`、`VolumeX`、`Ticket`。
- font：通过 `@fontsource/fraunces`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono` 自托管 OFL 字体，零外部字体 CDN 请求。

## 禁忌事项
- 严禁在独立优惠券卡片外部渲染任何页眉、主视觉大标题、介绍文案、导航栏、侧边栏或可见页脚——保持 `#F6F2EA` 暖象牙摄影棚画布 100% 零装饰。
- 严禁遗漏固定在 `fixed bottom-4 right-4` 的 Controls 与 Code 胶囊外层容器上的精确属性 `data-vf-stage-chrome`，并务必将可选 [CREDIT] 链接收入 Controls 浮层内部而非直接悬浮在舞台上。
- 严禁在优惠券外围绘制假手机硬件边框、顶部刘海、卡包应用顶栏或移动操作系统壳体。
- 严禁在文案、优惠码或代码注释中提及任何真实咖啡连锁、零售商店、交通机构或移动钱包品牌。
- 严禁在优惠券任何位置印刷日历日期、截止月/日或年份——统一使用如「单次工坊礼遇 · 长期有效」与「NO. 0842-K」等无日期表述。
- 严禁让旋转分离的副券或彩纸粒子在 390x844 移动端视口引发横向溢出；务必在外层舞台干净裁切 `overflow-x-hidden`。
- 严禁在首屏加载时直接呈现已撕开的领取状态——须默认完整呈现锐利花边、上下齿孔缺口、剪刀提示与烫金副券，让人第一眼即产生撕拉冲动。
- 严禁加载外部 CDN 字体、图片或音频文件；撕纸与盖章音效通过 Web Audio API 合成，字体通过 Fontsource 打包，在 `vite.config.ts` 中配置 `base: './'` 与 `sourcemap: false`，并在 `ASSETS.md` 中列明依赖包协议。

---
— 提示词由 VibeFather 制作 · https://vibefather.ai/t/mobile-tear-off-coupon-voucher-card · CC BY-NC 4.0（非商用免费；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
