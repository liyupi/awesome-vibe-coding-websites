---
name: "讨论论坛网站"
name_en: "Discussion Forum Website"
colors:
  midnight: "#101935"
  midnightsoft: "#1C2650"
  star: "#FFD166"
  pink: "#EF476F"
  page: "#EEF1F8"
  card: "#FFFFFF"
  ink: "#1B2140"
  muted: "#5B6280"
  line: "#DFE3EF"
  teal: "#118AB2"
  green: "#0E9F7A"
  violet: "#7B61FF"
  orange: "#E07A1F"
  gold: "#A37A00"
typography:
  display_headings_and_thread_titles: { family: "Epilogue Variable", weights: [700, 900] }
  body_ui_and_post_text: { family: "Albert Sans Variable", weights: [400, 500, 600] }
  mono_timestamps_counts_handles: { family: "DM Mono", weights: [400, 500] }
spacing: "页面容器 max-w-[1200px] px-6；卡片圆角 rounded-[14px] 配 1px 细线边框与 p-5；列表行 py-4 配 1px 细线分隔；8px 节奏基准。"
radius: "卡片 14px；按钮 10px；标签芯片与头像 rounded-full；输入框 10px。"
---

# 讨论论坛网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜蓝** `#101935` — 页头、发帖按钮文字、版主徽章与星辉黄底上的主文字
- **柔午夜** `#1C2650` — 午夜蓝上的悬停行与页脚背景
- **星辉黄** `#FFD166` — 「发起新帖」按钮、激活标签下划线、页头星图星点与高亮；始终搭配午夜蓝文字
- **星云粉** `#EF476F` — 铃铛未读红点、举报理由、锁帖图标与版务操作
- **浅灰蓝底** `#EEF1F8` — 页面底层背景
- **卡片白** `#FFFFFF` — 柔和白色卡片
- **墨蓝** `#1B2140` — 主文字
- **静灰** `#5B6280` — 次要文字与时间戳
- **细线灰** `#DFE3EF` — 卡片边框与分隔线
- **湖蓝** `#118AB2` — 版块色：望远镜与器材；认证观测员徽章
- **翠绿** `#0E9F7A` — 版块色：观测实录
- **星紫** `#7B61FF` — 版块色：深空摄影；高产贡献者徽章
- **暖橙** `#E07A1F` — 版块色：活动与观星派对；活动发起人徽章
- **暗金** `#A37A00` — 黄色系版块文字与圆点（白底满足 AA 对比度）

## 字体排版
- **展示 / 各级标题与主题标题** — Epilogue Variable（OFL），字重 700/900。请自托管字体文件。
- **正文 / 界面与帖子内容** — Albert Sans Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽 / 时间戳、计数与用户名** — DM Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：页面容器 max-w-[1200px] px-6；卡片圆角 rounded-[14px] 配 1px 细线边框与 p-5；列表行 py-4 配 1px 细线分隔；8px 节奏基准。
- 圆角：卡片 14px；按钮 10px；标签芯片与头像 rounded-full；输入框 10px。

## 动效语言
- 首页滚动显现：版块卡片向上淡入 20px，耗时 350ms，错峰 40ms，仅触发一次；内容默认可见。
- 回应按钮按下时缩放至 1.2 并回弹，计数立即更新。
- 投票后进度条在 300ms 内平滑过渡至新宽度。
- 编辑器标签页与帖子排序标签以 150ms 淡入切换；移动端抽屉以 220ms 滑入。
- prefers-reduced-motion：所有状态变化即时完成。

## 视觉与图像风格
无照片或插画。头像为按成员名称派生的彩色圆形配白色首字母；页头承载代码绘制的星图；图标源自 lucide。浅灰蓝页面底色上铺陈柔白卡片与午夜蓝页头，星辉黄与星云粉作为唯二强强调色，各版块配专属色。

## 品牌语气
亲切具体，宛如由会员亲笔撰写的社团月刊：真实提问、实在回答，摒弃空洞的企业社区黑话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/discussion-forum-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
