[Uploading github (1).md…]()
# codex-guide<div align="center">

<img src="https://img.shields.io/badge/OpenAI-Codex_CLI-10a37f?style=for-the-badge&logo=openai&logoColor=white" alt="Codex CLI" />
<img src="https://img.shields.io/badge/Claude-Pro_/_Code-d97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude" />
<img src="https://img.shields.io/badge/Gemini-Advanced-4285f4?style=for-the-badge&logo=google&logoColor=white" alt="Gemin<div align="center">

# 🚀 OpenAI Codex CLI & 主流 AI 编程工具国内配置指南

<p>
  <img src="https://img.shields.io/badge/OpenAI-Codex_CLI-10a37f?style=for-the-badge&logo=openai&logoColor=white" alt="Codex CLI" />&nbsp;
  <img src="https://img.shields.io/badge/Claude-Pro_/_Code-d97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude" />&nbsp;
  <img src="https://img.shields.io/badge/Gemini-Advanced-4285f4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini" />&nbsp;
  <img src="https://img.shields.io/badge/X_/_Grok-Premium-000000?style=for-the-badge&logo=x&logoColor=white" alt="X Grok" />
</p>

**5 分钟跑通本地终端 AI 编程工作流 ｜ 常见地区限制报错排查 ｜ 正规原号直充与美区验证通道**

<p>
  <a href="https://wzyp.cn/shop/AH7YRRW4">
    <img src="https://img.shields.io/badge/👉_点击进入：嘻嘻希希官方正规直充与成品号自助通道-FF4B4B?style=for-the-badge" alt="立即开通" />
  </a>
</p>

</div>

---

## 📌 流程总览图

```mermaid
graph LR
    A[1. 本地安装 Node.js] --> B[2. 全局安装 Codex CLI]
    B --> C{3. 账号订阅权限}
    C -->|无海外卡/免折腾| D[正规原号直充 / 成品号]
    C -->|有外币卡/美区ID| E[官方自行内购]
    D --> F[4. 终端 codex login 授权]
    E --> F
    F --> G[🎉 开始 AI 辅助编程]
```

---

## 🛠️ 一、 环境准备与快速安装

1. **检查 Node.js 环境**（需 Node.js 18 及以上版本）：
   ```bash
   node -v
   ```

2. **全局安装官方 Codex CLI**：
   ```bash
   npm install -g @openai/codex
   ```

3. **登录并授权账号**：
   ```bash
   codex login
   ```
   > 执行后会自动拉起浏览器窗口，登录已开通订阅的账号并点击授权即可返回终端使用。

---

## 💳 二、 账号与官方订阅权限开通

Codex CLI 需要绑定有效的 **ChatGPT Plus / Pro / Business** 订阅权限才可正常调用模型。

### 方式 1：自行海外渠道开通
* 自行注册美区 Apple ID，购买合规美区礼品卡在 iOS 官方 App 内购订阅；
* 或使用支持海外扣款的实体外币信用卡在官网绑定支付。

### 方式 2：国内免折腾正规直充 / 独享成品号（支持微信 / 支付宝）
如果没有海外支付方式，或需要快速开通、验证多款 AI 工具，可直接通过下方自助平台办理（**纯正规 iOS 内购 / 实体卡渠道、绝非黑卡、支持个人原号直充保留历史记录、30 天质保**）：

> 🔗 **24小时自动发货入口：[👉 点击进入：嘻嘻希希官方代充平台](https://wzyp.cn/shop/AH7YRRW4)**

| 业务专区 | 支持规格与服务说明 | 核心优势 |
| :--- | :--- | :--- |
| **Codex / GPT 专区** | 个人原号直充、独享成品账号、专用新号注册验证 | 免换号、保留全部历史对话与配置 |
| **Claude 会员专区** | Claude Pro 官方合规渠道直充、独享成品号 | 稳定防封、支持 Claude Code 调用 |
| **Gemini 会员专区** | Gemini Advanced iOS 苹果正规内购直充、成品号套餐 | 苹果官方正规内购渠道、安全可靠 |
| **X / Grok 会员专区** | 官方会员直充与独享成品账号 | 实时接入最新 Grok 模型能力 |
| **美区实体卡验证专区** | 单次短信验证（一次性）、30 天长效验证托管（不限次/可续费） | 真实美国实体 SIM 卡、告别虚拟号风控 |

---

## 🔑 三、 原号直充：一键提取 Session 凭证教程

选择**「个人原号直充」**全程**无需提供账号密码**，安全性 100%。只需在电脑浏览器登录官网后，按以下步骤提取临时会话凭证即可：

1. 在电脑浏览器登录官网 `https://chatgpt.com`；
2. 按键盘 **`F12`**（Mac 电脑按 `Command + Option + I`）打开开发者工具，切换到顶部的 **`Console`（控制台）** 标签；
3. 复制下方代码粘贴进去并按回车，凭证会自动复制到剪贴板，直接前往 **[自助充值页面](https://wzyp.cn/shop/AH7YRRW4)** 粘贴提交即可：

```javascript
fetch("https://chatgpt.com/api/auth/session",{credentials:"include"})
  .then(r=>r.text())
  .then(t=>{copy(t);console.log("✅ 提取并复制成功，请直接前往充值页粘贴！");});
```

---

## 🩺 四、 常见报错与快速排查

| 报错提示 | 原因说明 | 解决方式 |
| :--- | :--- | :--- |
| `Region not supported` / `403` | 终端未走受支持地区的网络节点 | 检查代理软件是否开启「全局模式」，或在终端配置 `HTTPS_PROXY` 环境变量。 |
| 提示额度不足 / 需升级套餐 | 当前为免费版账号或周额度已用完 | 升级至 Plus / Pro 订阅，前往 **[官方正规直充通道](https://wzyp.cn/shop/AH7YRRW4)** 开通后重新运行 `codex login`。 |
| 注册账号卡在手机号接码 | 普通虚拟号段被官方风控拦截 | 使用真实美区实体 SIM 卡接收验证码（**[美区实体卡验证入口](https://wzyp.cn/shop/AH7YRRW4)**）。 |

---

<div align="center">
  <sub>💡 提示：建议右上角点击 <b>Star ⭐</b> 收藏本仓库，方便随时查阅最新配置方法与报错排查方案。</sub>
</div>i" />
<img src="https://img.shields.io/badge/X_/_Grok-Premium-000000?style=for-the-badge&logo=x&logoColor=white" alt="X Grok" />

# 🚀 OpenAI Codex CLI & 主流 AI 编程工具国内配置指南

**5 分钟跑通本地终端 AI 编程工作流 ｜ 常见地区限制报错排查 ｜ 正规原号直充与美区验证通道**

[![立即开通](https://img.shields.io/badge/👉_进入官方正规直充与成品号自助通道-FF6B6B?style=for-the-badge)](https://wzyp.cn/shop/AH7YRRW4)

</div>

---

## 📌 流程总览图

```mermaid
graph LR
    A[1. 本地安装 Node.js] --> B[2. 全局安装 Codex CLI]
    B --> C{3. 账号订阅权限}
    C -->|无海外卡/免折腾| D[正规原号直充 / 成品号]
    C -->|有外币卡/美区ID| E[官方自行内购]
    D --> F[4. 终端 codex login 授权]
    E --> F
    F --> G[🎉 开始 AI 辅助编程]
```

---

## 🛠️ 一、 环境准备与快速安装

1. **检查 Node.js 环境**（需 Node.js 18 及以上版本）：
   ```bash
   node -v
   ```

2. **全局安装官方 Codex CLI**：
   ```bash
   npm install -g @openai/codex
   ```

3. **登录并授权账号**：
   ```bash
   codex login
   ```
   > 执行后会自动拉起浏览器窗口，登录已开通订阅的账号并点击授权即可返回终端使用。

---

## 💳 二、 账号与官方订阅权限开通

Codex CLI 需要绑定有效的 **ChatGPT Plus / Pro / Business** 订阅权限才可正常调用模型。

### 方式 1：自行海外渠道开通
* 自行注册美区 Apple ID，购买合规美区礼品卡在 iOS 官方 App 内购订阅；
* 或使用支持海外扣款的实体外币信用卡在官网绑定支付。

### 方式 2：国内免折腾正规直充 / 独享成品号（支持微信 / 支付宝）
如果没有海外支付方式，或需要快速开通、验证多款 AI 工具，可直接通过下方自助平台办理（**纯正规 iOS 内购 / 实体卡渠道、绝非黑卡、支持个人原号直充保留历史记录、30 天质保**）：

> 🔗 **24小时自动发货入口：[👉 点击进入：嘻嘻希希官方代充平台](https://wzyp.cn/shop/AH7YRRW4)**

| 业务专区 | 支持规格与服务说明 | 核心优势 |
| :--- | :--- | :--- |
| **Codex / GPT 专区** | 个人原号直充、独享成品账号、专用新号注册验证 | 免换号、保留全部历史对话与配置 |
| **Claude 会员专区** | Claude Pro 官方合规渠道直充、独享成品号 | 稳定防封、支持 Claude Code 调用 |
| **Gemini 会员专区** | Gemini Advanced iOS 苹果正规内购直充、成品号套餐 | 苹果官方正规内购渠道、安全可靠 |
| **X / Grok 会员专区** | 官方会员直充与独享成品账号 | 实时接入最新 Grok 模型能力 |
| **美区实体卡验证专区** | 单次短信验证（一次性）、30 天长效验证托管（不限次/可续费） | 真实美国实体 SIM 卡、告别虚拟号风控 |

---

## 🔑 三、 原号直充：一键提取 Session 凭证教程

选择**「个人原号直充」**全程**无需提供账号密码**，安全性 100%。只需在电脑浏览器登录官网后，按以下步骤提取临时会话凭证即可：

1. 在电脑浏览器登录官网 `https://chatgpt.com`；
2. 按键盘 **`F12`**（Mac 电脑按 `Command + Option + I`）打开开发者工具，切换到顶部的 **`Console`（控制台）** 标签；
3. 复制下方代码粘贴进去并按回车，凭证会自动复制到剪贴板，直接前往 **[自助充值页面](https://wzyp.cn/shop/AH7YRRW4)** 粘贴提交即可：

```javascript
fetch("https://chatgpt.com/api/auth/session",{credentials:"include"})
  .then(r=>r.text())
  .then(t=>{copy(t);console.log("✅ 提取并复制成功，请直接前往充值页粘贴！");});
```

---

## 🩺 四、 常见报错与快速排查

| 报错提示 | 原因说明 | 解决方式 |
| :--- | :--- | :--- |
| `Region not supported` / `403` | 终端未走受支持地区的网络节点 | 检查代理软件是否开启「全局模式」，或在终端配置 `HTTPS_PROXY` 环境变量。 |
| 提示额度不足 / 需升级套餐 | 当前为免费版账号或周额度已耗尽 | 升级至 Plus / Pro 订阅，前往 **[官方正规直充通道](https://wzyp.cn/shop/AH7YRRW4)** 开通后重新运行 `codex login`。 |
| 注册账号卡在手机号接码 | 普通虚拟号段被官方风控拦截 | 使用真实美区实体 SIM 卡接收验证码（**[美区实体卡验证入口](https://wzyp.cn/shop/AH7YRRW4)**）。 |

---

<div align="center">
  <sub>💡 提示：建议右上角点击 <b>Star ⭐</b> 收藏本仓库，方便随时查阅最新配置方法与报错排查方案。</sub>
</div>
