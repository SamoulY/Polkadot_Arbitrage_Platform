# Polkadot_Arbitrage_Platform
# Polkadot 多资产再平衡工具（主网演示）

一个 **纯前端、多资产再平衡工具**，面向 **Polkadot 主网**。  
该项目设计为 **Hackathon / 演示原型**，展示多资产检测与链上再平衡功能，无需任何后端。

所有操作直接在浏览器执行，钱包交互通过 **Polkadot.js 插件** 安全处理。

---

## 功能特点

- **连接钱包**：通过 Polkadot.js 插件安全连接 Polkadot 主网钱包。  
- **扫描活跃资产**：检测最近创建或转账的 Polkadot Asset Hub 资产。  
- **读取余额**：读取钱包中 DOT（原生币）和所有活跃资产的余额。  
- **统一再平衡**：输入目标比例，执行链上演示转账，实现资产再平衡逻辑。  
- **纯前端**：无需任何后端，浏览器即可运行。

---

## 演示 / 使用场景

该工具适用于：

- **Hackathon 演示**：实时展示多资产钱包扫描与再平衡操作。  
- **教育学习**：演示 Substrate `pallet-assets` 的使用及多资产管理。  
- **加密套利/再平衡原型**：为未来的 **加密套利或资产再平衡平台** 打下基础。

---

## 快速开始

### 前置条件

- 现代浏览器（Chrome / Firefox）  
- 已安装 [Polkadot.js 插件](https://polkadot.js.org/extension/)  
- Polkadot 主网钱包，持有部分 **DOT** 或 Asset Hub 资产  

### 本地运行

1. 将 `index.html` 保存到一个文件夹中  
2. 使用静态服务器启动，例如：

