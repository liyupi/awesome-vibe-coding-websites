---
name: "触感胶片调色 LUT 实验室"
name_en: "Tactile Film Color Grading LUT Lab"
colors:
  anodized_darkroom_charcoal: "#111214"
  brushed_tungsten_panel: "#1B1D21"
  machined_bezel_rule: "#2E323A"
  film_amber: "#F59E0B"
  phosphor_scope_green: "#34D399"
  neutral_tungsten_white: "#ECEFF4"
typography:
  console_nameplate_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_captions_stock_descriptions: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  rgb_coordinates_ire_values_exposure_stops_lut_readouts: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用全视口零冗余滚动的广播级控制台布局（上方为电影主监视器 + 实时示波器，下方为三路色轮 + 胶片预设与推子机架）；390x844 移动端切换为清晰堆叠的响应式抽屉布局。"
radius: "精密机加工 8px 控制台舱格、利落的圆形拉丝金属轨迹球色轮与 4px 触感微动按键。"
---

# 触感胶片调色 LUT 实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极氧化暗房炭黑** `#111214` — 精密机加工硬件机身主底色
- **拉丝钨钢面板** `#1B1D21` — 内凹控制模块、色轮凹槽与示波器边框底色
- **机加工边框线** `#2E323A` — 利落的 1px 内凹铝合金边框与推子滑轨
- **胶片琥珀橙** `#F59E0B` — 主背光硬件 LED、当前激活胶片指示灯与导出主按钮
- **荧光示波器绿** `#34D399` — 校准广播遥测读数、Rec.709 徽章与亮度波形轨迹
- **中性钨灯白** `#ECEFF4` — 镌刻面板标签与精密数字读数

## 字体排版
- **控制台铭牌与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控件说明文字与胶片预设描述** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **RGB 坐标、IRE 亮度值、曝光档位与 LUT 读数** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用全视口零冗余滚动的广播级控制台布局（上方为电影主监视器 + 实时示波器，下方为三路色轮 + 胶片预设与推子机架）；390x844 移动端切换为清晰堆叠的响应式抽屉布局。
- 圆角：精密机加工 8px 控制台舱格、利落的圆形拉丝金属轨迹球色轮与 4px 触感微动按键。

## 动效语言
- 60fps 顺滑指针追踪轨迹球色轮与可拖曳原片/调色分屏划像滑杆
- 切换胶片乳剂按键时呈现细腻的 140ms 背光 LED 瞬切反馈（遵循 prefers-reduced-motion）

## 视觉与图像风格
5 套高工艺程序化离线 HTML5 Canvas 电影测试场景（含分层布光、渐变、建筑剪影、镜面高光、肤色参考色块与电影标准色卡），并支持通过拖放或文件选择器上传本地真实照片。

## 品牌语气
广播级 DI 数字中间片调色间——阳极氧化精密铝合金硬件、荧光示波器与克制沉稳的大师匠心。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-film-color-grading-lut-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
