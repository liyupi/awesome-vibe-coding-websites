---
name: "触感 Lo-Fi 磁带循环音频台"
name_en: "Tactile Lo-Fi Tape Loop Audio Deck"
colors:
  studio_desk_charcoal: "#1B1917"
  brushed_champagne: "#E5DFD3"
  matte_walnut: "#4A3121"
  smoked_acrylic: "#181513"
  vu_amber_glow: "#F59E0B"
  tape_vermilion: "#D94E28"
  sage_lock_led: "#2E7D32"
  engraved_ink: "#1F1D1A"
typography:
  chassis_wordmark_cassette_label_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  cartridge_presets_stem_descriptions: { family: "Inter", weights: [400, 500, 600] }
  mechanical_4_digit_tape_counter_db_scales_bpm_hz: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 1440x900 桌面端以居中雕塑感硬件乐器形态呈现（max-w-[1180px]），两侧由哑光胡桃木护颊包边：顶部卡带与静音控制条 + 上舱（左侧烟熏磁带舱窗含旋转卷轴与机械走带键，右侧暖光双 VU 表与磁带效果旋钮）+ 下舱（四轨开槽通道推子混音台）；在 390x844 移动端堆叠为整洁的模块化模拟机架。"
radius: "16px 机加工木饰外机身圆角、10px 内凹烟熏亚克力视窗圆角、6px 机械琴键式走带按键圆角，以及正圆形滚花铝制旋钮。"
---

# 触感 Lo-Fi 磁带循环音频台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **录音室炭灰桌面** `#1B1917` — 温暖深色录音室桌面背景，衬托胡桃木与铝合金机身
- **拉丝香槟铝** `#E5DFD3` — 精密机加工金属四轨磁带机主面板
- **哑光胡桃木** `#4A3121` — 经典左右两侧木质机身护颊端盖
- **烟熏亚克力** `#181513` — 内凹磁带走带舱窗与深色机械按键槽
- **VU 琥珀辉光** `#F59E0B` — 温暖白炽背光模拟 VU 表头外壳与磁带计数器数字
- **磁带朱红** `#D94E28` — 标志性模拟点缀色：播放/循环指示灯、磁带标签彩条与推子帽
- **鼠尾草锁定灯** `#2E7D32` — 通道激活 SOLO/ON 状态 LED 指示点
- **丝印墨黑** `#1F1D1A` — 清晰高对比度的面板丝印刻度与字标

## 字体排版
- **机身字标与磁带标签标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **卡带预设与分轨说明文字** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **机械四位磁带计数器、dB 刻度与 BPM/Hz 数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：在 1440x900 桌面端以居中雕塑感硬件乐器形态呈现（max-w-[1180px]），两侧由哑光胡桃木护颊包边：顶部卡带与静音控制条 + 上舱（左侧烟熏磁带舱窗含旋转卷轴与机械走带键，右侧暖光双 VU 表与磁带效果旋钮）+ 下舱（四轨开槽通道推子混音台）；在 390x844 移动端堆叠为整洁的模块化模拟机架。
- 圆角：16px 机加工木饰外机身圆角、10px 内凹烟熏亚克力视窗圆角、6px 机械琴键式走带按键圆角，以及正圆形滚花铝制旋钮。

## 动效语言
- 播放状态下双辐条磁带卷轴保持连续平滑的 SVG 旋转，并随磁带转速旋钮实时加速或减速（停止时或在 prefers-reduced-motion 模式下干净暂停）
- 模拟 VU 表指针根据 Web Audio AnalyserNode 实时振幅灵敏摆动
- 机械式播放 / 停止 / 半速走带按键具备真实的纵向按压段落阻尼感

## 视觉与图像风格
100% 雕塑感触觉 CSS/SVG 复古音频硬件：带手写风奶油色条纹标签（[DEFAULT_TAPE]）的透明烟熏磁带外壳、缠绕磁带条的双辐条卷轴、温暖琥珀背光模拟 dB VU 表弧形刻度盘、滚花旋转效果旋钮及开槽混音推子。

## 品牌语气
温暖模拟怀旧感——拉丝香槟铝面板、深色胡桃木侧板、琥珀色背光 VU 表玻璃、清晰丝印刻度标识。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-lo-fi-tape-loop-audio-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
