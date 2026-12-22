---
name: "物业管理公司网站"
name_en: "Property Management Company Website"
colors:
  warm_brick: "#B5462F"
  brick_tint: "#F8E7E1"
  ink_navy: "#1D2A44"
  navy_deep: "#14203A"
  sand: "#EFE6D8"
  white: "#FFFFFF"
  steel: "#5A6478"
  hairline: "#E5DFD2"
typography:
  display_headlines_prices_net_monthly: { family: "Source Serif 4", weights: [600, 700] }
  body_paragraphs_controls_table_cells: { family: "Inter", weights: [400, 500, 600, 700] }
spacing: "区块纵向间距桌面端 92px / 移动端 64px；区块眉题使用 13px 加宽字距标签（业主区块用暖砖红，租客区块用墨海军蓝），其下为 clamp(28px, 3.2vw, 44px) 的 Source Serif 700 标题；卡片内边距 26px，网格间距 22px。"
radius: "温润住宅质感：卡片 10px、标签与输入框 8px、胶囊形主按钮、照片 10px。"
---

# 物业管理公司网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖砖红** `#B5462F` — 业主侧强调色：行动按钮、租金价格、地图星标
- **浅砖粉** `#F8E7E1` — 业主侧标签与高亮面板
- **墨海军蓝** `#1D2A44` — 标题文字、租客侧强调色、深色区块底色
- **深海军蓝** `#14203A` — 页脚底色与深色面板
- **温润沙色** `#EFE6D8` — 页面主背景与浅色区块底色
- **纯白** `#FFFFFF` — 卡片与表单面板
- **钢灰** `#5A6478` — 次级辅助文字；深色背景上使用 #A7B0C4
- **细线灰** `#E5DFD2` — 分割细线与卡片边框

## 字体排版
- **展示字体：主标题、租金价格、月净收益** — Source Serif 4（OFL），字重 600/700。请自托管字体文件。
- **正文字体：段落、表单控件、表格单元格** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块纵向间距桌面端 92px / 移动端 64px；区块眉题使用 13px 加宽字距标签（业主区块用暖砖红，租客区块用墨海军蓝），其下为 clamp(28px, 3.2vw, 44px) 的 Source Serif 700 标题；卡片内边距 26px，网格间距 22px。
- 圆角：温润住宅质感：卡片 10px、标签与输入框 8px、胶囊形主按钮、照片 10px。

## 动效语言
- 借助 useInView 触发单次渐显上浮入场（14px、500ms、60ms 错落延迟）。
- 估算器数值变化时执行 200ms 补间过渡；费率表各行按 50ms 间隔依次淡入；地图城镇圆点单次弹出，错落间隔 60ms。
- 新增报修记录行以 160ms 滑入；状态进度节点填充过渡为 200ms。
- 在 prefers-reduced-motion 下立即关闭全部动效；禁止视差滚动、禁止滚动劫持、禁止自动播放媒体。

## 视觉与图像风格
同一拍摄基调的温暖住宅摄影：沐浴在金色光线下的在管双拼住宅带顶门廊、两栋住宅外观（工艺风独栋与红砖联排）、明亮精装客厅、带钥匙柜的整洁租赁办公桌，以及规整的维修工具包——画面中不出现人物、不出现可读文字招牌、不出现品牌标识。

## 品牌语气
坦诚直率的经纪人表达——温暖但重数据。像成年人之间坦诚沟通那样把费用讲透；租客端文案简洁明了、直切重点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/property-management-company-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
