---
name: "Kubernetes Pod 调度模拟器"
name_en: "Kubernetes Pod Scheduling Simulator"
colors:
  swiss_paper_stone: "#F6F5F1"
  node_card_white: "#FFFFFF"
  operations_ink: "#12151A"
  running_pod_cobalt: "#1D4ED8"
  pending_alert_amber: "#B45309"
  cordoned_drain_vermilion: "#C83E2B"
typography:
  console_title_node_hostnames_scenario_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  scheduler_explanations_filter_labels_form_controls: { family: "Inter", weights: [400, 500, 600] }
  cpu_1500m_memory_4_gib_taint_strings_gpu_a100_noschedule_yaml_manifest: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 列瑞士工作台（顶部场景栏 + 左侧 8 列 2x2 集群节点网格 + 右侧 4 列工作负载编排器与 Pending 队列 + 底部事件流 / YAML 分栏），在 1440x900 桌面端完整舒展；在 390x844 移动端转为整洁纵向堆叠。"
radius: "建筑感 4px–6px 面板与利落 Pod 方块，配 1px `#E2E0D8` 边框。"
---

# Kubernetes Pod 调度模拟器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士石纸底色** `#F6F5F1` — 洁净的日光工程控制台背景
- **节点卡片纯白** `#FFFFFF` — 集群节点机身、工作负载编排器与 YAML 抽屉
- **运维深墨** `#12151A` — 标题、资源容量数值与利落瑞士细线
- **运行 Pod 钴蓝** `#1D4ED8` — 已调度 Pod、CPU 利用率条与主部署按钮
- **挂起告警琥珀** `#B45309` — 不可调度 Pending 队列 Pod 与 GPU 节点污点标签
- **隔离驱逐朱红** `#C83E2B` — 已隔离/驱逐节点与资源不足拒绝徽标

## 字体排版
- **控制台标题、节点主机名与演练场景标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **调度器说明、过滤标签与表单控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **CPU（`1500m`）、内存（`4 GiB`）、污点字符串（`gpu=a100:NoSchedule`）、YAML 清单** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 列瑞士工作台（顶部场景栏 + 左侧 8 列 2x2 集群节点网格 + 右侧 4 列工作负载编排器与 Pending 队列 + 底部事件流 / YAML 分栏），在 1440x900 桌面端完整舒展；在 390x844 移动端转为整洁纵向堆叠。
- 圆角：建筑感 4px–6px 面板与利落 Pod 方块，配 1px `#E2E0D8` 边框。

## 动效语言
- 平滑过渡的堆叠 CPU/RAM 容量填充条与利落的 Pod 调度落位到达高亮
- 当工作负载调度失败时触发 Pending 队列徽标脉冲，并即时展开详细的预选拒绝原因拆解

## 视觉与图像风格
100% 确定性纯矢量集群节点拓扑图、堆叠容量柱状条与格式化 YAML（零外部图片）。

## 品牌语气
日光瑞士运维工程控制台——温润工程石纸底色、利落 1px 边框、等宽 CPU/GiB 容量表、钴蓝运行中 Pod 以及琥珀/朱红挂起诊断标识。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kubernetes-pod-scheduling-simulator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
