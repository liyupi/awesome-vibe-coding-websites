> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机密档案涂黑揭秘与荧光笔划动效

请严格按照下方规范构建本网站。只需将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互细节保持不变。

## 简介
纯工作室舞台 60fps 解密档案揭秘动效生成器：配备斜切物理剥离涂黑条动画、有机质感斜头荧光笔刷划痕、带微后坐力震颤的重磅做旧橡皮图章盖印、纯代码合成 Web Audio 打字机/马克笔/印章拟音音效、支持双括号标记的实时涂黑文本编辑、浏览器离线 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 代码。

- 目标受众：无需桌面后期合成软件即可快速制作锐利解密档案特写镜头的调查纪录片导演、视频论文作者、深度新闻编辑与动效设计师。
- 核心目标：让创作者在浏览器内完全离线编写、拖拽、试听并导出透明底或纸质纹理的 60fps 档案涂黑揭秘动画，或一键复制确定性合成代码直接接入制作管线。
- 视觉气质：粗野主义档案编辑张力——温润牛皮档案纸质感、冷峻碳黑涂黑条、凌厉单色打字机排版、高饱和荧光笔颜料与极具威严的橡皮印章重击。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript + Canvas 2D
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource/oswald (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可在任意静态子路径独立运行且不生成 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/ibm-plex-mono`（400、500、600、700）、`@fontsource/oswald`（600、700）与 `@fontsource/inter`（400、500、600），在首次绘制或导出 Canvas 前等待 `document.fonts.ready`。
  - 将默认变量、双括号 `[[redacted]]` 段落文本解析器、荧光笔色板、牛皮档案纸与午夜情报终端主题配色、印章预设及代码导出模板统一集中在 `src/content.ts` 中管理。
  - 将整套 60fps 动效实现为 `src/engine/renderDossier.ts` 中的纯确定性函数 `renderAt(ctx, timeSec, config, width, height)`，覆盖 8.00 秒完整循环（60fps 共 480 帧），包含缓存程序化纸纤维纹理瓦片、支持 `[[redacted]]` 词组的确定性换行排版引擎、斜切剥离涂黑条几何、固定种子有机斜头笔刷路径，以及带阻尼后坐力震颤与放射状干墨飞溅噪点的做旧橡皮印章渲染。
  - 在 `src/audio/dossierFoley.ts` 中使用纯 Web Audio API 合成拟音音效：机械打字机剪切清脆声、带通滤波毡头荧光笔刮纸沙沙声，以及沉厚低频木柄橡皮印章砸落闷响，零外部音频文件；严格在用户首次手势后解锁 `AudioContext`。
  - 在 `src/engine/exporter.ts` 中实现浏览器离线 3840x2160 2x PNG 导出（Alpha 背景模式下在档案纸张外围完整保留透明通道）与确定性 1920x1080 60fps WebM 导出（通过 `canvas.captureStream(60)` + `MediaRecorder`，优先 VP9 并附安全兜底与实时帧进度显示）。

## 变量
- `[BRAND]` — 档案馆或虚构机构名（默认值：「北方海事档案馆」）。以粗体窄体大写印制在档案页眉主抬头位置。
- `[CASE_REF]` — 案卷索引编号（默认值：「FILE REF: K-409-B // CLEARANCE IV // SET 07」）。字母与数字组成的档案检索编号条——仅使用卷宗编号，绝不包含公历日期或年份。
- `[SUBJECT]` — 档案核心主题行（默认值：「深海声学中继站核查记录」）。呈现在粗野主义密级分割线正下方的调查主题标题。
- `[STAMP_TEXT]` — 橡皮印章文字（默认值：「DECLASSIFIED」）。在动画高潮节拍重击砸落在档案页边的大写印章文案。
- `[HIGHLIGHT_HEX]` — 荧光笔墨水色 HEX（默认值：「#F4FF3B」）。斜头荧光笔划过已揭晓关键词时使用的荧光颜料色值。
- `[CREDIT]` — 在页脚保留细小的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/redacted-classified-dossier-reveal-fx（默认保留；删除此行即可移除）

下方「页面与区块」中的示例文案均按默认变量值撰写。如果你的变量值不同，请按同等长度、语气与结构重写每一处标题、段落、标签与画面文字；布局、配色、字体与动效保持不变。
请将全部文案、素材路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/redacted-classified-dossier-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
