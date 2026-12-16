> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 奢华行李箱工坊工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一座博物馆级的 Three.js 3D 定制硬壳与皮革行李箱工坊工作室，展示 '[CASE_EDITION]'（'[ATELIER_STAMP]'，[CURRENCY]）。风格仿若一间静谧的巴黎／苏黎世奢华行李箱制造商沙龙，采用暖石灰象牙色（`#F5F2EC`）、浓缩咖啡小牛皮色（`#1C1917`）、拉丝香槟金（`#B08D57`）与暖麂皮托盘色（`#EBE5DA`），展示一只精细罗纹的程序化 3D 铝制与皮革行李箱，静置于倒角石材画廊基座之上，呈现清晰的金属反射与柔和的工作室阴影。功能包括：(1) 4 款定制旅行轮廓（`International Carry-On 36L · 55×40×23cm`、`Cabin Plus 44L · 56×45×25cm`、`Check-In Medium 68L · 68×45×27cm`、`Expedition Trunk 96L · 76×42×37cm`），可变形呈现真实 3D 尺寸、容积升数与精确皮重 kg；(2) 触感材质与五金工艺——6 种程序化 PBR 外壳饰面（Champagne Grooved Alloy、Raw Brushed Silver、Smoked Titanium、Matte Obsidian、Alpine Moss Alloy、Full-Grain Pebbled Saddle Leather）、5 种手工缝制马缰皮革饰边与护角配色（Cognac、Espresso、Terracotta、Forest、Onyx）、4 种五金金属（Brushed Brass、Satin Titanium、Polished Chrome、Matte Black）用于锁扣、铆钉与万向轮轮毂，以及 4 种定制内衬（Sand Alcantara、Herringbone Linen、Deep Burgundy Wool、Slate Twill）；(3) **标志性动态 3D 机构**——一键 **`Open Clamshell 180°`** 平滑地将行李箱倾斜至水平并掀开铰链盖，展示模块化收纳袋、皮革固定带与拉链网眼隔板（可切换 `Packing Kit` 选项：Minimal、Business Garment、Photographer Padded Insert！），另有 **`Extend Handle`** 平滑向上滑出双杆伸缩铝制拉杆！；(4) **实时 3D 皮革字母组合烫印**——最多输入 3 个首字母（`e.g. A.L.V`），选择烫印箔（`Gold Foil`、`Silver Foil`、`Blind Deboss`），即可看到精确的字母组合实时渲染于悬挂的 3D 皮革吊牌上，并用 `Monogram Tag` 相机胶囊放大查看！；(5) **交互式航空公司客舱尺寸合规检查器**——SVG 正交行李箱对头顶行李舱适配量规，依据 6 项通用国际客舱标准（`EU Compact`、`Transatlantic Standard`、`US Domestic`、`Regional Commuter`、`Checked Standard`、`Oversize Check`）核验精确外部 cm/in 尺寸，并显示绿色 Fit／琥珀色 Check-In 徽章；以及 (6) 真正的离线导出（2x 4 角度工作室 Lookbook PNG——Closed 3/4、Open Interior、Monogram Close-Up、Side Profile——带尺寸标注的 Spec SVG、JSON 保存／加载，以及 `@media print` 定制行李箱委托证书 PDF）。

- 受众：奢华行李箱 DTC 创始人、定制皮革工匠、工业产品设计师，以及眼光挑剔的常旅客。
- 目标：交付一款触感惊艳、转化率超高的奢华 3D 配置器，其罗纹金属光泽、动画蛤壳式开合与实时字母组合烫印，真正呈现定制质感。
- 基调：静谧的巴黎与苏黎世交融的行李箱制造商优雅风范：金属精密、温暖马鞍皮革工艺、宁静字体排印。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（luggageModel.ts、cabinSizer.ts 验证精确外部厘米/英寸尺寸、体积 L 和自重 kg 是否符合 6 项全球航空客舱标准，materialsPbr.ts 程序化波纹阳极氧化金属凹凸/法线/反照率贴图、鹅卵石纹全粒面皮革纹理、人字纹内衬和实时 CanvasTexture 3 字母烫印 Monogram Luggage Tag，luggageGeometry.ts 构建两个铰接铰链翻盖半壳，具有真实水平罗纹凹槽几何、铆接倒角护角、双金属搭扣锁、皮革顶部和侧面提手、动画双管伸缩拉杆、4 个嵌入式双万向轮组件和精细内衬 + 可互换模块化收纳袋/衣物折叠板/相机隔板，scene3d.ts 豪华工作室照明，带有微妙的金属边缘反射、石质基座阴影捕捉器和阻尼相机预设 Hero 3/4、Open Interior、Monogram Tag、Top Handle），src/presets/（editions.ts 包含 4 个收藏家行李箱），src/store/（luggageStore.ts 包含 50 步撤销/重做），src/components/（TopBar.tsx、Viewport3D.tsx、ConfiguratorRail.tsx、CabinSizerView.tsx、CommissionCardView.tsx）和 src/exporters/（exportLuggage.ts）。
  - 使 180° 翻盖开启动画平滑、物理上合理（沿左侧脊缝铰接，不穿透基座！），并且打开和定制内部收纳插件真正有回报感。
  - 实现完整的离线导出：2x 4 角度工作室 Lookbook PNG、带尺寸的航空适配 SVG、JSON 配置保存/加载和 `@media print` Atelier Commission Certificate PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对所有 4 种行李箱尺寸、外壳/皮革饰面、Open Clamshell 180° 动画、Extend Handle 动画、Live Monogram 更新、Cabin Sizer 视图和导出进行彻底验证，控制台零错误。

## 变量
- [BRAND] — 行李箱工坊品牌（默认：“Valise Atelier”）。虚构的奢华旅行用品品牌
- [CASE_EDITION] — 主推行李箱型号（默认：“Cabin 36L · Champagne Alloy”）。默认加载的行李箱版本
- [ATELIER_STAMP] — 工艺材质副标题（默认：“Anodized Alloy & Bridle Leather”）。工坊工艺说明文字
- [CURRENCY] — 定制计价货币（默认：“USD”）。定制订单定价的货币代码
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-luxury-luggage-atelier-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-luxury-luggage-atelier-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
