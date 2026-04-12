# 技术栈相关调研
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/117
## 总结
已经确定采用的整体技术栈方向

---

# 桌面壳和框架技术栈选择
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/118
## 总结
Electron + Vue/React：S 级推荐
Tauri 2 + Vue/React：A 级推荐
NW.js + Vue/React：B 级推荐

---

# 前端技术栈
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/128
## 总结
原来的主方向是对的，但要更坚决地站到“轻交互桌面 Agent”这一边。

所以最终不是“换一套栈”，而是：

保留主方向
抬高 Radix + Floating UI + Zustand + Typed JSON-RPC Client 的地位
降低 Antd/Arco/重后台思路的权重
把多入口分包和统一调用层提升为硬原则

---

# 渐进式披露的SKILL系统设计
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/6
## 总结
1. 先给 Agent 看所有 skill 的索引（name + description）
2. Agent 根据用户请求自主决策需要哪个 skill 
3. Agent 主动调用 read 工具读取完整的 SKILL.md 
4. 执行 skill 中的命令，或暴露skill中完成的执行顺序 不是系统主动加载，而是 Agent 主动读取

---

# 不同于其他“需要手动输入”产品的一个想法/方向
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/8
## 总结
OpenClaw 不仅仅是一个 AI 客户端，它是用户数字环境的“第六感”。

区别于传统 AI 产品依赖用户“提问”的交互模式，OpenClaw 采用 “事件驱动架构” 。它通过 Electron 底层的 OS 级感知能力，实时监控窗口焦点、剪贴板、文件流及即时通讯插件，构建 “深度上下文”。

结合 “透明的 ReAct 推理流” ，用户不仅能得到结果，还能像查看代码执行日志一样审阅 AI 的每一步决策逻辑。在隐私层面，OpenClaw 坚持 “本地优先” ，所有感知数据在脱敏后优先由本地模型处理，仅在用户授权下调用云端能力。

目标用户：隐私敏感型专业人士、知识工作者、开发者、研究员。
核心价值：从“人指挥机器”转变为“机器配合人”，将用户在数字世界的操作效率提升 3 倍以上。

这个方向很有潜力。现在的 AI 工具大多还在“聊天框”里内卷，而 “感知环境、主动服务” 正是下一代 AI 操作系统的雏形。

---

# Agent的不同任务下的记忆保存方案
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/11
## 总结
Agent记忆方案的演进路径：

简单文本 → 事实清单 → 分类事实 → 事件流 → 情景摘要 → 知识图谱
核心原则：

根据场景选择合适的记忆结构
分类存储，区分短期目标和长期记忆
定期压缩，避免记忆无限增长
复杂任务需要事件流和情景摘要支撑

---

# 桌面像素角色悬浮球 Agent 产品与交互蓝图 
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/58
## 总结
* 如何长期保证低存在感
* 将注意力视为预算：中断是有成本的，因此应设计为最小提示 + 更佳时机
* 使用平静技术原则：大多数意义存在于“外围”，而不是弹窗中
* 保持悬浮球小巧且可停靠；通过不可见扩展命中区来提升可靠性，而不增加视觉压迫
* 避免视觉扰动型 UI：任务环和菜单应短暂、可预测、易于消失

---

# 桌面伴侣的默认工作路径与沙盒策略 
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/59
## 总结
最终结论非常明确：
* 实现一个 Go Workspace Manager
* 默认把用户产物写到用户可见的 Documents/CialloClaw
* 允许用户通过原生文件夹选择器修改工作区
* 用 Wails + adrg/xdg + Go os.User*Dir 作为默认技术栈
* 把沙盒支持（macOS security-scoped bookmarks、Flatpak portals、Snap interfaces）视为一个单独、可测试的适配层
* 只有在目标商店或分发方式真正要求时，再加上去

---

# 用 Go 实现 Agent 过程展示：SSE事件流 + 可视化执行轨迹
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/66
## 总结
整体采用 事件驱动 UI + SSE 事件流驱动的执行过程展示：前端通过 SSE 订阅执行事件，实时渲染步骤进度、工具调用摘要、引用和推理摘要。展示重点是“证据驱动的执行轨迹”，而不是暴露原始推理文本。

---

# 频链接自动总结技术方案选型
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/62
## 总结
推荐方案：
Go 负责任务编排与服务暴露 + yt-dlp+ Python ASR Worker（faster-whisper）+ LLM。

其中工程落地时，优先参考 AI-Video-Transcriber 的整体处理链路作为实现思路，再结合 Tuzfucius 的 B 站字幕实现做增强，最终由 Go 统一对外暴露服务。

---

# 开箱即用的实现方式和相关技术栈推荐
## 来源
https://github.com/1024XEngineer/CialloClaw/issues/63
## 总结
Koishi 的“开箱即用”并不是把所有能力都塞进核心代码，而是通过一条顺滑的默认路径，把启动流程、配置系统、插件加载、控制台体验串联起来：

使用 koishi start 读取配置并启动应用
通过 npm init koishi@latest 创建模板项目后即可直接运行
默认自动打开 Web 控制台
大多数能力通过插件提供，并可在控制台内安装、启用与配置
从实现上看，这套体验主要由三层构成：

CLI 启动层：负责命令解析、环境变量注入、worker 拉起与守护重启
Worker 运行层：负责读取配置、准备日志与运行参数、创建应用并启动
Loader 配置层：负责自动发现配置文件、加载 .env、解析插件树、支持热重载与配置回写

