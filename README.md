# Hi, I'm pinguier 👋

**LLM Evaluation & AI Agents** &nbsp; [简体中文](https://github.com/Zhangpingui/Zhangpingui/blob/main/README.zh-CN.md)

<img align="right" width="21%" src="./assets/pinguier.png" alt="A pixel cat in teal headphones typing on a laptop" />

I'm a master's student in AI at **Xidian University**. When a model gets a task right, my next question is usually *“Can it do it again?”*

- 💼 **Previously** — LLM evaluation at **ByteDance**, then AI app harnesses at **Tencent**.
- 🧪 **Measuring** — How answers, latency and token usage vary across repeated runs.
- 🤖 **Building** — Human-in-the-loop agent harnesses with code-enforced guardrails instead of prompt-only promises.
- 🔍 **Exploring** — How changing context shifts an agent's tool choice and long-term memory recall.
- 🎧 **Outside of work** — Working out, Jay Chou and Stefanie Sun.
- 📬 **Email** — [pinguier@163.com](mailto:pinguier@163.com) · Open to collaborating on open-source evals and agents.

### 🚀 Featured Project

- **[EchoRelay](https://github.com/Zhangpingui/echo-relay)** — Self-hosted IM auto-reply & human-in-the-loop approval workbench for **WeCom** and **Feishu**.
  - **Code-enforced risk gate**: payments, credentials, contracts and prompt injection are blocked to manual review (`L3`) in code, regardless of model confidence.
  - **Read-only agent core**: bounded read-only retrieval loop with no shell/write/send access; user edits turn into style samples for offline threshold replay.
  - **Single-machine stack**: Node 24 native `node:sqlite` (WAL + FTS5 + vector RRF), Next.js 15 UI, Tauri 2 desktop overlay, and a native macOS Swift (`AXUIElement`) WeCom bridge.

### 🤝 Open-Source Contributions

- **[openbench-ai](https://github.com/lakshaychhaba0001-sys/openbench-ai)** ([PRs](https://github.com/lakshaychhaba0001-sys/openbench-ai/pulls?q=is%3Apr+author%3AZhangpingui)) — Repeated-run variability reports, side-by-side answer comparison, cost/latency analysis, and HF dataset import.
- **[dsh-engram](https://github.com/kenz1117/dsh-engram)** ([PRs](https://github.com/kenz1117/dsh-engram/pulls?q=is%3Apr+author%3AZhangpingui)) — Ingestion reliability, backup/restore isolation, and SQLite query optimization for local-first agent memory.
- **Merged fixes in** [agentscope](https://github.com/agentscope-ai/agentscope/pulls?q=is%3Apr+author%3AZhangpingui), [pi-web](https://github.com/agegr/pi-web/pulls?q=is%3Apr+author%3AZhangpingui), [mcphub](https://github.com/samanhappy/mcphub/pulls?q=is%3Apr+author%3AZhangpingui), [Tracely-ai](https://github.com/Jwuthri/Tracely-ai/pulls?q=is%3Apr+author%3AZhangpingui), and [agent-trace](https://github.com/Siddhant-K-code/agent-trace/pulls?q=is%3Apr+author%3AZhangpingui) *(stream cleanup, Markdown math, schema coercion, OTel tracing, and eval scorers)*.

### 🛠️ Tech Stack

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

### 📊 GitHub Activity

<img width="100%" src="https://ghchart.rshah.org/119975/Zhangpingui" alt="GitHub contribution calendar for Zhangpingui" />
