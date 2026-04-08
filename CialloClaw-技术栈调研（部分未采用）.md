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