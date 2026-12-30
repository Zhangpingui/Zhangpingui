# 你好，我是 pinguier 👋

**大模型评测与智能体开发** &nbsp; [English](https://github.com/Zhangpingui)

<img align="right" width="21%" src="./assets/pinguier.png" alt="戴着青绿色耳机、敲着键盘的像素小猫" />

我是**西安电子科技大学**人工智能专业的硕士研究生。模型答对一道题后，我常常会想，再让它做一次，结果还会一样吗？

- 💼 **此前** — 先在**字节跳动**做大模型评测，后来在**腾讯**做 AI 应用的 Harness 开发。
- 🧪 **模型评测** — 用同一组题反复测试，观察答案、耗时和 Token 成本的波动。
- 🤖 **智能体开发** — 做人机协同的 Agent 工作台，用代码硬闸而非纯提示词兜底边界风险。
- 🔍 **最近在想** — 任务不变，只换一段上下文，智能体的工具选择和长期记忆召回会怎么变？
- 🎧 **日常** — 喜欢健身，也爱听周杰伦和孙燕姿的歌。
- 📬 **邮箱** — [pinguier@163.com](mailto:pinguier@163.com)，欢迎一起做模型评测和智能体相关的开源项目。

### 🚀 个人项目

- **[EchoRelay](https://github.com/Zhangpingui/echo-relay)** — 自托管的多端 IM 自动回复与人工审批工作台，优先支持**企业微信**和**飞书**。
  - **代码层风控硬闸**：转账、密码、合同、Prompt 注入等由 `PolicyGate` 直接拦进人工审批（`L3`），不靠模型自信度放行。
  - **只读 Agent + 风格自学习**：查证循环只开放只读检索、没有外发和写文件权限；每次人工改稿自动沉淀为风格样本，并支持离线回放标定阈值。
  - **零中间件单机全栈**：Node 24 原生 `node:sqlite`（WAL + FTS5 + 向量 RRF）+ Next.js 15 工作台 + Tauri 2 桌面悬浮审批 + macOS 原生 Swift（`AXUIElement`）企微桥。

### 🤝 开源贡献

- **[openbench-ai](https://github.com/lakshaychhaba0001-sys/openbench-ai)**（[PR 记录](https://github.com/lakshaychhaba0001-sys/openbench-ai/pulls?q=is%3Apr+author%3AZhangpingui)）— 重复运行波动报告、答案并排对比、成本与耗时统计及 HF 数据集导入。
- **[dsh-engram](https://github.com/kenz1117/dsh-engram)**（[PR 记录](https://github.com/kenz1117/dsh-engram/pulls?q=is%3Apr+author%3AZhangpingui)）— 本地跨会话记忆的写入稳定性、备份恢复隔离与 SQLite 查询优化。
- **其余已合入修复**：[agentscope](https://github.com/agentscope-ai/agentscope/pulls?q=is%3Apr+author%3AZhangpingui)、[pi-web](https://github.com/agegr/pi-web/pulls?q=is%3Apr+author%3AZhangpingui)、[mcphub](https://github.com/samanhappy/mcphub/pulls?q=is%3Apr+author%3AZhangpingui)、[Tracely-ai](https://github.com/Jwuthri/Tracely-ai/pulls?q=is%3Apr+author%3AZhangpingui)、[agent-trace](https://github.com/Siddhant-K-code/agent-trace/pulls?q=is%3Apr+author%3AZhangpingui)（异步流清理、Markdown 公式解析、参数转换、OTel 观测与评测打分器）。

### 🛠️ 技术栈

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/python/python-original.svg" height="32" alt="Python" title="Python" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/typescript/typescript-original.svg" height="32" alt="TypeScript" title="TypeScript" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/nodejs/nodejs-original.svg" height="32" alt="Node.js" title="Node.js" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/sqlite/sqlite-original.svg" height="32" alt="SQLite" title="SQLite" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/tauri/tauri-original.svg" height="32" alt="Tauri" title="Tauri" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/postgresql/postgresql-original.svg" height="32" alt="PostgreSQL" title="PostgreSQL" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/redis/redis-original.svg" height="32" alt="Redis" title="Redis" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/pytest/pytest-original.svg" height="32" alt="pytest" title="pytest" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/git/git-original.svg" height="32" alt="Git" title="Git" />
</p>

### 📊 GitHub 贡献记录

<img width="100%" src="https://ghchart.rshah.org/119975/Zhangpingui" alt="Zhangpingui 的 GitHub 贡献日历" />
