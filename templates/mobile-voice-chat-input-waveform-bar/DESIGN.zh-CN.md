---
name: "移动端语音聊天输入波形栏"
name_en: "Mobile Voice Chat Input Waveform Bar"
rounded: "full"
colors:
  studio_daylight: "#F6F7F9"
  frosted_porcelain: "#FFFFFF"
  hairline_frost: "#E4E8EF"
  graphite_slate: "#0F172A"
  slate_muted: "#64748B"
  acoustic_emerald: "#10B981"
  deep_forest: "#059669"
  emerald_tint: "#ECFDF5"
  cancel_coral: "#F43F5E"
typography:
  attachment_tile_labels_sender_chips_modal_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  chat_bubbles_composer_input_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  live_elapsed_timer_playback_durations_speed_chips_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口居中浅色摄影棚舞台（min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden），零外部页眉、导航栏或页脚。独立消息输入组合宽 w-full max-w-[440px]（390px 移动端宽 358px、0px 溢出），上方最多 3 条气泡叠层（间距 10px）紧接下方 56px–60px 形变输入胶囊与 116px 折叠附件面板。"
radius: "形变输入胶囊 9999px，展开附件面板 22px，附件磁贴按钮 16px，消息与语音气泡 20px（配 6px 尾角），实时波形条 9999px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。"
---

# 移动端语音聊天输入波形栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **摄影棚日光白** `#F6F7F9` — 纯色全屏零装饰浅色摄影棚画布底色
- **磨砂瓷白** `#FFFFFF` — 形变输入胶囊、附件展开面板与接收消息气泡表面
- **极细霜线** `#E4E8EF` — 1px 胶囊描边、附件磁贴外环与细微分割线
- **石墨深灰** `#0F172A` — 主正文、等宽录音计时器与高对比交互状态
- **岩灰次要** `#64748B` — 占位符文案、左滑取消微提示与未激活波形刻度
- **声学翡翠** `#10B981` — 按住说话麦克风按钮、实时活跃波形条与语音播放进度
- **深林翠绿** `#059669` — 语音气泡播放键、发送确认强调色与翡翠悬停深度
- **浅翠微光** `#ECFDF5` — 已录语音消息气泡表面与实时录音态柔和底晕
- **取消珊瑚** `#F43F5E` — 实时录音脉动红点与左滑取消垃圾桶锁定强调色

## 字体排版
- **附件磁贴标签、发件人徽标与弹窗标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **聊天气泡、输入栏正文与控制浮层** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时计时器、播放时长、倍速标签与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中浅色摄影棚舞台（min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden），零外部页眉、导航栏或页脚。独立消息输入组合宽 w-full max-w-[440px]（390px 移动端宽 358px、0px 溢出），上方最多 3 条气泡叠层（间距 10px）紧接下方 56px–60px 形变输入胶囊与 116px 折叠附件面板。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制磨砂表面、动态 SVG/CSS 声学波形条、几何首字母头像与 Lucide 矢量图标，零外部图片、音频文件或 CDN 请求。

## 形状与圆角
- 圆角规范：形变输入胶囊 9999px，展开附件面板 22px，附件磁贴按钮 16px，消息与语音气泡 20px（配 6px 尾角），实时波形条 9999px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。（规范档位：`full`）

## 动效语言
- 60fps requestAnimationFrame 程序化声学包络在活跃录音胶囊中驱动 24 根律动翡翠波形条并同步跳动等宽计时器。
- 胶囊形变过渡在文本输入、展开式 + 附件面板（加号 45deg 弹簧旋转、4 磁贴 40ms 错峰入场）与实时录音态间顺滑切换。
- 按住翡翠麦克风按钮跟踪左滑取消珊瑚红垃圾桶锁（过 -84px 放大至 1.15x 并响起 Web Audio 滴答声）以及上滑 -44px 吸附免提锁定胶囊。
- 已录语音气泡内置 28 根可点击拖拽定位的波形条，播放时逐条以深翡翠绿点亮并支持 1x / 1.5x / 2x 倍速切换。
- 所有弹簧形变与波形脉动均严格遵循 prefers-reduced-motion。

## 品牌语气
磨砂日光精工——洁净瓷白表面、鲜明翡翠声学律动、高对比石墨灰文字与如丝般顺滑的胶囊形变。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-voice-chat-input-waveform-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
