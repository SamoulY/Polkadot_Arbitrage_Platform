# Polkadot Arbitrage Platform

# 🤖 Polkadot AI Multi-Chain Arbitrage & Rebalancer
### 波卡 AI 跨链资产再平衡与同币价差套利机器人

> **Hacker House 2026 演示实战版** > 该项目是一款专为波卡（Polkadot）多链生态设计的智能资产管理 Agent。它结合了 **Groq Llama-3.3** 的毫秒级推理能力与波卡原生的 **XCM 跨链技术**，实现了从策略分析到链上执行的完整闭环。

---

## 🌟 核心亮点 (Core Highlights)

### 1. 🧠 AI 智能套利决策系统
集成 **Groq Llama-3.3-70B** 顶级模型。Agent 不仅能自动计算投资组合的权重偏离，还能实时识别**同币种在不同链间的价差 (Same-asset Price Gap)**。
* **示例**：监测到 $WND 在 Asset Hub 与 Frequency 链之间存在 1.5% 的溢价，AI 将自动规划跨链套利路径。

### 2. 🔗 真实链上签名存证 (On-chain Proof)
拒绝纯前端 UI 模拟。系统深度集成波卡插件（Polkadot{.js}），支持**真实的私钥签名提交**：
* **现场证明**：点击执行后，真实唤起钱包签名窗口。
* **哈希追踪**：实时捕获交易哈希，并提供 **Subscan 浏览器** 跳转链接，确保每一笔操作在链上真实可查。

### 3. 🌐 跨链 XCM 调度模型
利用波卡原生 **XCM (Cross-Consensus Messaging)** 协议逻辑。模拟资产在不同平行链、中继链与资产枢纽（Asset Hub）之间的锁定、路由与结算，展示波卡底层架构的无缝流转能力。

### 4. ⚡ 高频多链数据同步
并行连接 **Frequency** 与 **Westend** 多个 RPC 节点，实时同步链上余额与最新市值，确保 AI 获取的是“秒级”真实账本数据。

---

## 🚀 现场演示流程 (Demo Walkthrough)

1.  **资产画像**：连接钱包，机器人自动抓取多链资产余额，计算当前持仓分布。
2.  **AI 策略生成**：
    * 点击 `获取 AI 诊断报告`。
    * AI 分析结果示例：“检测到 WND 权重超标且存在跨链价差，建议执行套利并平衡至 XRQCY”。
3.  **链上签名执行**：
    * 点击 `执行一键跨链平衡`。
    * **关键点**：向观众展示弹出的钱包签名请求，证明 Agent 拥有真实的链上操作权限。
4.  **存证核验**：
    * 在日志栏点击绿色的 **Extrinsic Hash**。
    * 直接跳转至 Subscan 展示交易入块详情。

---

## 🛠 技术架构 (Technical Stack)

| 模块 | 技术实现 | 作用 |
| :--- | :--- | :--- |
| **多链交互** | `@polkadot/api` | 连接并行链 RPC，查询账本状态 |
| **推理大脑** | **Groq Llama-3.3** | 跨链价差分析、权重计算、调仓建模 |
| **签名系统** | `extension-dapp` | 唤起插件进行真实的链上 Extrinsic 提交 |
| **跨链协议** | **XCM Logic** | 模拟跨链资产转移 (Reserve Transfer) |
| **数据存证** | **Subscan SDK** | 现场验证交易入块及链上事件 |

---

## 🎯 未来规划 (Roadmap)

* **🔄 多链多币种聚合套利**：
    * 扩展至 **Moonbeam (EVM)** 和 **Astar (Wasm)**，支持跨虚拟机环境。
    * 接入 **Hydration (DEX)** 实时 LP 价格喂价，实现全自动价差捕获。
* **🤖 自动化执行代理**：
    * 引入 **Proxy Accounts (代理账户)**，实现 Agent 在预设阈值内的“无感”自动套利。
* **⚖️ 动态风险管理**：
    * 基于 AI 模型预测 XCM 网络拥堵情况，自动选择手续费最优的跨链路径。

---

## 👨‍💻 项目说明

* **活动**：Dot Your Future Hacker House 2026
* **赛道**：AI + Web3 Tooling / DeFi Arbitrage
* **状态**：**MVP (最小可行性产品)** - 已实现多链同步、Groq 集成、真实签名及 Subscan 追踪。

---

### 如何启动项目？

1.  **克隆代码**。
2.  使用 **VS Code Live Server** 插件运行 `index.html`（必须在服务器环境下运行以支持插件通信）。
3.  确保您的波卡钱包已切换至 **Westend** 测试网并领有足够的 **WND** 燃料。

```bash
# 建议使用本地开发服务器
npx serve .
2. 使用静态服务器启动，例如：

