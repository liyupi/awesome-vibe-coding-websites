---
name: "移动端滑动操作列表行"
name_en: "Mobile Swipe Actions List Row"
rounded: "none"
colors:
  studio_daylight: "#F6F7F9"
  porcelain_surface: "#FFFFFF"
  hairline_mist: "#E6E9EF"
  graphite_ink: "#0F172A"
  slate_muted: "#64748B"
  vivid_coral: "#F43F5E"
  warm_amber: "#F59E0B"
  indigo_tray: "#4F46E5"
  emerald_done: "#10B981"
typography:
  card_list_header_row_sender_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  message_snippets_action_pill_labels_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  order_reference_codes_relative_times_tsx_code_snippet: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口居中摄影棚舞台（min-h-screen w-full flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden），零外部页眉、导航栏或页脚。独立列表卡片宽 w-full max-w-[440px]（390px 移动端 358px 宽、0px 横向溢出），配 48px 内置顶栏、4 条 84px–88px 列表行（1px #E6E9EF 分割线）及卡片下方 52px 撤销胶囊专属槽位。"
radius: "列表卡片外框 20px，展开托盘操作胶囊 12px（齐边模式 0px），发件人首字母徽标 12px，撤销提示胶囊 9999px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。"
---

# 移动端滑动操作列表行 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **摄影棚日光白** `#F6F7F9` — 纯色全屏零装饰摄影棚画布底色
- **瓷白表面** `#FFFFFF` — 独立移动端列表卡片主体及可滑动前景列表行
- **极细雾线** `#E6E9EF` — 1px 极细横向行分割线与卡片描边
- **石墨深墨** `#0F172A` — 发件人主标题、未读文案与浮动撤销提示胶囊底色
- **岩灰次要** `#64748B` — 消息摘要、订单编号与相对时间标签
- **鲜明珊瑚** `#F43F5E` — 左滑删除操作胶囊及全滑弹性接管托盘
- **暖阳琥珀** `#F59E0B` — 左滑置顶操作胶囊及已置顶状态徽标
- **沉静靛蓝** `#4F46E5` — 左滑归档操作胶囊与未读圆点高亮
- **翡翠完成** `#10B981` — 右滑已读/完成展开托盘与完成确认状态

## 字体排版
- **卡片列表标题与列表行发件人标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **消息摘要、操作胶囊标签与控制浮层** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **订单参考编号、相对时间与 TSX 代码片段** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中摄影棚舞台（min-h-screen w-full flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden），零外部页眉、导航栏或页脚。独立列表卡片宽 w-full max-w-[440px]（390px 移动端 358px 宽、0px 横向溢出），配 48px 内置顶栏、4 条 84px–88px 列表行（1px #E6E9EF 分割线）及卡片下方 52px 撤销胶囊专属槽位。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制 UI 表面、柔和几何首字母徽标、1px 极细发丝分割线与 Lucide 矢量图标，零外部图片、照片或 CDN 请求。

## 形状与圆角
- 圆角规范：列表卡片外框 20px，展开托盘操作胶囊 12px（齐边模式 0px），发件人首字母徽标 12px，撤销提示胶囊 9999px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。（规范档位：`none`）

## 动效语言
- 1:1 指针跟手横向位移，超过卡片宽度 82% 后施加平滑阻尼橡皮筋阻力。
- 左滑操作胶囊（置顶 #F59E0B、归档 #4F46E5、删除 #F43F5E）随拖拽等比展开，释放位移超过 -68px 后弹性定格于展开宽度（桌面端 -192px，窄屏移动端 -176px）。
- 全滑弹性阈值（默认左滑 58%）：越过阈值时珊瑚红删除胶囊铺满托盘并伴随 1.08x 图标缩放与 Web Audio 棘轮滴答声，松手后 260ms 平滑折叠行高。
- 右滑展开翡翠绿已读/完成（#10B981）与暖金星标（#D97706）操作，右滑超过 46% 立即触发已读/完成切换并弹性复位。
- 全部动画遵循 prefers-reduced-motion，在减弱动态模式下关闭弹性过冲并降级为 120ms 干脆淡入淡出。

## 品牌语气
沉静日光精密质感——纯净洁白卡片表面、1px 极细发丝分割线，搭配鲜明珊瑚红、琥珀黄与翡翠绿手势托盘。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-swipe-actions-list-row · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
