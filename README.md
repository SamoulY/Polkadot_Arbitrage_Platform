# Polkadot Arbitrage Platform

# 🚀 Omni-Agent Hub: AI Arbitrage & Smart Pay

**Project Status:** Hacker House Live Demo  
**Tech Stack:** Polkadot XCM / Moonbeam EVM / AI-Driven Liquidity Agent

---

## 💡 项目愿景 (The Vision)
**Omni-Agent Hub** 是一个连接 Substrate 与 EVM 生态的智能流动性中继。它将复杂的 **AI 跨链套利** 引擎与极简的 **Smart Pay** 支付前端相结合。用户无需关心底层链的差异，只需扫码支付，AI Agent 会自动完成资产转换与最优路径清算，实现真正的“全链资产自由”。

---

## 🌟 核心特征 (Key Features)

### 1. 🤖 AI-Driven Arbitrage (AI 套利引擎)
* **动态路径预测**：AI 实时监控 Westend (Asset Hub) 与 Moonbase (EVM) 之间的 xcWND 价格波动。
* **流动性平衡 (LP Balancing)**：Agent 自动分析跨链池深度，在执行支付的同时进行流动性对冲，将支付手续费转化为套利利润。
* **风险控制**：内置滑点保护逻辑，确保在 XCM 跨链传输期间，资产的汇率波动处于安全阈值。

### 2. 📱 Smart Pay: 极简扫码支付
* **异构链地址识别**：通过 `jsQR` 智能识别收款码，自动解析 `AccountId20` (EVM) 格式，并精准映射至 XCM 支付路由。
* **链抽象体验 (Chain Abstraction)**：用户支付波卡原生 WND，商家接收 Moonbase 原生 DEV。全程无需用户手动跨桥或额外准备目标链 Gas 费。
* **双向签名验证**：通过 SubWallet 显式展示从资产锁定 (Stake) 到 Agent 清算 (Settle) 的完整逻辑链条。

---

## 🛠️ 技术流程 (Technical Workflow)

1. **识别 (Scan)**：前端毫秒级解析二维码像素，识别目标地址并判定网络。
2. **决策 (AI Decision)**：AI 模块计算当前最佳 WND/DEV 兑换比率。
3. **锁定 (Step 1 - XCM)**：用户签署 XCM 交易，将 WND 安全质押至 Agent 托管地址。
4. **结算 (Step 2 - Settle)**：Agent 确认质押后，在 Moonbase 侧执行等值 DEV 支付，完成全链路闭环。

---

## 🎯 路演展示亮点 (Pitching Points)

* **极致体验**：屏蔽了波卡与以太坊之间繁琐的网络切换与助记词管理，实现“扫码即付”。
* **架构深度**：深入应用 XCM `limitedReserveTransferAssets` 指令，展示了对异构链账户体系（AccountId32 vs AccountId20）的深度理解。
* **可持续商业模式**：支付即套利。Agent 作为一个流动性枢纽，通过平衡多链流动性赚取差价，解决了支付网关的盈利难题。

---

## 📂 项目结构 (Project Structure)

* `index.html`: 集成扫码识别、XCM 逻辑构造与 EVM 支付唤起的 Omni-Frontend。
* `agent_logic/`: 核心 AI 调度与对冲算法描述。
* `assets/`: 演示用收款二维码及项目演示视频。

---

## 🏃 快速启动演示 (Quick Start)

1. **账户准备**：在 SubWallet 中导入测试账户 A (持有 WND) 与 Agent 账户 B (持有 DEV)。
2. **环境连接**：确保浏览器已加载 SubWallet 插件并配置好 Moonbase Alpha 测试网。
3. **现场演示**：
   - 打开 `index.html`。
   - 上传收款码图片。
   - 按照页面日志引导，依次完成“XCM 质押”与“Agent 清算”两次签名。

---

> **Note:** 这是一个专为波卡 Hacker House 设计的技术 Demo，旨在展示 XCM 协议在实际支付场景中的巨大潜力。
