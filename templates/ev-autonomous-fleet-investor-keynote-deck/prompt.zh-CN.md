> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自动驾驶电动出行车队投资者路演演示文稿

严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互保持一致。

## 简介
为自动驾驶电动出行车队运营商 [BRAND] 打造一套旗舰级 12 页 16:9 交互式投资者主题路演演示文稿（Keynote Deck），用于支持其 [ROUND_NAME] 中的 [TARGET_RAISE] 股权融资，并在 [CITY_CORRIDOR] 规模化落地商业无人驾驶运营。该 Web 应用呈现影院级精密演示文稿体验：桌面端每页幻灯片无垂直滚动、完整自适应视口；移动端自动切换为顺滑的触控竖向卡片流；支持全套键盘与演讲者控制（方向键、Space、Home、End、G 总览网格、N 演讲备注与实时计时器、F 全屏以及每页一张 16:9 的纯净打印导出 PDF），并在幻灯片内原生嵌入可实时推演的财务与遥测交互沙盘。

- 目标受众：评估自动驾驶车队商业化落地成熟度的机构风投合伙人、基础设施债权投资人、主权出行基金以及城市交通主管部门。
- 核心目标：向机构投资者证明 [BRAND] 已跨越自动驾驶单位经济模型与安全拐点，支持投资人在演示现场直接压测单车盈利模型、ODD 城区扩张密度、硬件 BOM 降本曲线及 SPV 车队融资结构。
- 整体调性：专业权威、克制精密、硬件工程质感与机构级视觉电影感并重；文案精炼易扫读，以高信噪比量化数据为核心证据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保编译后的静态包可在任意子路径独立运行且不含源码映射。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/ibm-plex-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部 12 页幻灯片的文案、KPI 指标、ODD 分阶段部署数据集、硬件 BOM 代际参数、安全接管曲线、单车经济模型默认值、资本开支瀑布流分层、高管履历与每页演讲备注统一集中存放在强类型的 `src/content.ts` 文件中。
  - 将当前幻灯片索引与 `window.location.hash`（`#/slide/1` 至 `#/slide/12`）保持同步，当 hash 为空或无法识别时默认展示第 1 页。
  - 在 `src/index.css` 中编写专用 `@media print` 样式表，配置 `@page { size: 16in 9in; margin: 0; }` 与 `print-color-adjust: exact`，隐藏演讲者悬浮控制栏与弹窗，并通过打印专用视图按 `break-after: page` 顺序渲染全部 12 页 16:9 幻灯片，确保浏览器“打印 / 另存为 PDF”输出整齐的 12 页演示稿。
  - 桌面端（>= 768px）使用 ResizeObserver 或 CSS 比例容器将 1280x720 逻辑画布等比缩放居中于精简底部控制条之上的可用视口中，杜绝内容裁切或纵向滚动；移动端（< 768px）以响应式的可滚动卡片画布呈现当前页，支持左右滑动切页与 >= 44px 底部触控导航键。
  - 全面遵循 `prefers-reduced-motion`，为减弱动效偏好用户立即呈现清晰的静态首帧，关闭持续 Canvas 动画与位移过渡。

## 变量
- [BRAND] — 企业名称（默认：「轨行智驾」）。贯穿整套路演文稿的虚构自动驾驶车队运营商名称。
- [ROUND_NAME] — 融资轮次（默认：「C 轮商业化规模融资」）。显示于封面与融资诉求页的机构融资轮次名称。
- [TARGET_RAISE] — 目标股权融资金额（默认：「$145M」）。与资本开支瀑布流及融资诉求页联动的核心股权募资规模。
- [CITY_CORRIDOR] — 首发核心走廊（默认：「环湾都市走廊」）。在动态 ODD 热力图中重点呈现的首发大都会运营区域。
- [FOUNDER_NAME] — 首席执行官 / 主讲人（默认：「林致远」）。领导团队页展示的首席执行官姓名。
- [CONTACT_EMAIL] — 投资者关系邮箱（默认：「ir@guixing-autonomy.example」）。尾页投资者资料室卡片展示的虚构 IR 联系邮箱。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/autonomous-fleet-investor-keynote-deck 的精致「Template by VibeFather」署名链接（默认：保留；删除此行可移除）。

以下「页面与区块」中的示例文案针对默认值编写。如果你的变量值不同，请按相同篇幅、语气与信息结构改写所有标题、正文、标签与图示内容；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续在不改动组件代码的前提下快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ev-autonomous-fleet-investor-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
