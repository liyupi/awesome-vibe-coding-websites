---
name: "反馈路线图更新日志中心"
name_en: "Feedback Roadmap Changelog Hub"
colors:
  snow_canvas: "#F8FAFC"
  pure_white_card: "#FFFFFF"
  charcoal_ink: "#0F172A"
  electric_blue: "#2563EB"
  shipped_emerald: "#059669"
  planned_amber: "#D97706"
  slate_hairline: "#E2E8F0"
typography:
  portal_header_section_titles_and_changelog_release_headlines: { family: "Plus Jakarta Sans", weights: [600, 700] }
  feature_request_titles_descriptions_comments_and_roadmap_cards: { family: "Inter", weights: [400, 500, 600] }
  vote_counters_release_version_tags_v3_4_item_ids_and_comment_counts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "吸顶顶部导航栏与主工作区严格共用居中的 max-w-[1140px] 容器（零溢出的行动按钮！）。反馈视图采用均衡的 8:4 桌面端分栏（左侧为主反馈看板，右侧为精炼的「最新上线视觉亮点」与「路线图进度脉搏」视觉侧栏，确保首屏视觉重心饱满且无底部大片留白！）。390x844 移动端优雅转为纵向堆叠。"
radius: "利落现代 SaaS 弧度：卡片与路线图列 14px、触感投票方块与按钮 10px、状态与分类胶囊 999px。"
---

# 反馈路线图更新日志中心 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪白画布** `#F8FAFC` — 主体洁净页面底色
- **纯白卡片** `#FFFFFF` — 反馈列表行、路线图列、更新日志卡片与评论抽屉
- **炭黑墨色** `#0F172A` — 主标题、投票数字与激活态导航文字
- **电光蓝** `#2563EB` — 「+ 提交建议」主按钮、已投票激活填充、开发中徽章与激活导航标签
- **已上线翡翠绿** `#059669` — 已上线状态徽章、最新版本胶囊与管理员保存轻提示
- **规划中琥珀** `#D97706` — 规划中状态徽章与管理员模式高亮横幅
- **岩灰细线** `#E2E8F0` — 锐利 1px 结构卡片与列表边框

## 字体排版
- **门户顶栏、区块标题与更新日志发布标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **功能需求标题、描述、评论与路线图卡片** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **票数计数器、发布版本标签（v3.4）、条目 ID 与评论计数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：吸顶顶部导航栏与主工作区严格共用居中的 max-w-[1140px] 容器（零溢出的行动按钮！）。反馈视图采用均衡的 8:4 桌面端分栏（左侧为主反馈看板，右侧为精炼的「最新上线视觉亮点」与「路线图进度脉搏」视觉侧栏，确保首屏视觉重心饱满且无底部大片留白！）。390x844 移动端优雅转为纵向堆叠。
- 圆角：利落现代 SaaS 弧度：卡片与路线图列 14px、触感投票方块与按钮 10px、状态与分类胶囊 999px。

## 动效语言
- 富有触感的投票数字弹跳与电光蓝激活态切换（在 prefers-reduced-motion 模式下瞬时响应）。
- 顺滑侧滑展开的反馈详情与评论抽屉，以及「+ 提交建议」弹窗内实时显现的重复需求匹配列表。

## 视觉与图像风格
丰富的代码绘制 SaaS UI 视觉锚点：为社区成员与产品负责人定制温暖的 SVG 编辑风格半身肖像头像（绝不使用单调的纯字母圆圈！），并在首屏「最新上线 · [LATEST_VERSION]」精选卡片及每条更新日志中嵌入精致的代码绘制微型产品功能预览卡！

## 品牌语气
开放透明、利落干练的现代 SaaS 实用美学、亲和而精准的社区产品质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/feedback-roadmap-changelog-hub · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
