> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 医院网站

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为服务 [REGION_NAME] 地区的区域医疗中心 [HOSPITAL_NAME]（总机：[PHONE_MAIN]；急诊横幅：[EMERGENCY_LINE]）构建一座沉静、高对比度的医院官网。采用暖临床白底色（#FCFBF8）搭配医院信任蓝（#1356A8）、舒缓薄荷绿（#3CC2A0）、珊瑚红提醒色（#FF6F59）以及大字号高对比度排版。全站常驻顶部急诊提示横幅，展示三座区域院区的示例急诊候诊时间，并将 Hash 路由与 window.location.hash 双向同步，涵盖：(1) #/home — 沐浴阳光的中庭建筑首屏、快捷就医入口（查找医生、预约挂号、急诊候诊时间、患者门户）、核心科室概览、院区急诊候诊条与示例数据透明说明；(2) #/departments — 交互式临床科室卡片，点击展开详细诊疗服务视图（心内科、骨科、妇产与家庭医学、医学影像诊断、神经内科、急诊与全科）；(3) #/doctors — 可筛选医师名录（按专科、院区地点、沟通语言、接受新患者开关及关键词搜索），点击展开完整的虚构医师简介面板并支持一键带入预约；(4) #/locations — 三座区域院区与诊所卡片，展示示例急诊候诊时长、停车楼信息、公共交通路线以及患者与探视指南（探视时间、停车费率、就诊携带物品清单）；(5) #/appointments — 分步式预约挂号申请流程，提交后即时生成示例预约回执；(6) #/portal — 交互式模拟患者门户预览，包含分标签示例检验报告、医护团队消息（附可回复输入框）与费用账单；(7) #/library — 按主题筛选的健康科普图书馆与完整文章阅读弹窗/视图，以及医院招聘空缺岗位与基金会公益捐赠等级。所有候诊时长、门户记录与医师资料均明确标注为示例数据，严禁做出任何医疗疗效承诺或显示日历日期。

- 目标受众：患者、家属、探视访客、转诊临床医生、求职者以及社区公益捐赠人。
- 核心目标：为焦虑的就诊者提供即时的安心感与清晰导视——将急诊候诊时间、找医生、院区停车与预约挂号全部置于一键触达之内。
- 视觉调性：安心可靠、公开透明、现代公共医疗美学——通俗易懂、留白充裕、对比清晰。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (500, 600, 700) 与 @fontsource/inter (400, 500, 600)。
  - 将全部 4 张生成的医院建筑与临床环境 WebP 照片本地打包至 public/images/，并通过 ./images/*.webp 引用。
  - 将当前路由（#/home、#/departments、#/doctors、#/locations、#/appointments、#/portal、#/library、#/careers、#/giving）与 window.location.hash 双向同步。

## 变量
- [HOSPITAL_NAME] — 医疗系统名称（默认值：「子午谷医疗中心」）。虚构的区域医院网络名称
- [REGION_NAME] — 服务区域（默认值：「子午谷地区」）。虚构的所服务河谷或湾区名称
- [PHONE_MAIN] — 总机电话（默认值：「(555) 019-4400」）。示例虚构 555 号段电话
- [EMERGENCY_LINE] — 急诊指引横幅（默认值：「紧急情况请拨打 911 · 24/7 护士分诊专线：(555) 019-4911」）。顶部急诊横幅文案
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/hospital-website 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hospital-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
