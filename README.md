# 周仪弘 / Zhou Yihong

2027 届 · 武昌首义学院 · 计算机科学与技术（专业前 30%）
方向：**AI 应用与基础设施全栈**（LLM Gateway · Agent · Hybrid RAG · Text-to-SQL · Eval）· **嵌入式 Linux**（驱动 · RK3568 板级）

> **7 个开源仓库 · 646 项单元测试 · 全部带 GitHub Actions CI 绿标 · 4 个 AI 全栈项目均已部署公网可免登录直接体验**

---

## AI 应用全栈（公网在线可体验）

| 项目 | 核心架构与量化实测 | 在线演示 | CI |
|---|---|---|---|
| **[llm-gateway](https://github.com/zyh1901519038-ops/llm-gateway)**<br>Aegis 轻量级大模型 API 网关与混沌演练台 | FastAPI + React 18/TS + 纯 NumPy 语义缓存 + SQLite WAL + Docker；OpenAI 兼容 SSE 流式代理、三态熔断器（`CLOSED→OPEN→HALF_OPEN`）自动降级、精确/语义双层缓存、虚拟 Key 与 RPM/TPM 双令牌桶限流与预算熔断、全中文可观测控制台；**104 项测试（89 后端 + 15 前端）**，实测 **缓存 P50 129.7ms → 1.98ms（提速 65x）、主节点宕机 48/48（100%）熔断降级** | [![Live Demo](https://img.shields.io/badge/Live_Demo-Online-46E3B7?logo=render&logoColor=white)](https://aegis-llm-gateway-m7kg.onrender.com) | [![CI](https://github.com/zyh1901519038-ops/llm-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/zyh1901519038-ops/llm-gateway/actions) |
| **[coding-agent-eval](https://github.com/zyh1901519038-ops/coding-agent-eval)**<br>生产级 Coding Agent 与 Trace/Eval 评测平台 | Python / FastAPI / SQLite WAL / Docker；Windows & POSIX 四层原生沙箱、标准 stdio MCP + AST Server、原子分组上下文优化与 Diff 回滚；**30 题 Eval（281 项测试）**，DeepSeek 实测 100% 通过下 **Token -20.6%、P95 -36.3%、成本 -20.8%** | [![Live Demo](https://img.shields.io/badge/Live_Demo-Online-46E3B7?logo=render&logoColor=white)](https://coding-agent-eval.onrender.com) | [![CI](https://github.com/zyh1901519038-ops/coding-agent-eval/actions/workflows/ci.yml/badge.svg)](https://github.com/zyh1901519038-ops/coding-agent-eval/actions) |
| **[rag-knowledge-qa](https://github.com/zyh1901519038-ops/rag-knowledge-qa)**<br>企业级 Hybrid RAG 知识库与检索调试台 | FastAPI + React 18/TS + SQLite WAL + Docker；PDF/MD/代码结构化切分预览、BM25 + 向量 + RRF + Rerank 四阶段检索、POST SSE 引用高亮与域外拒答、检索链路可视化调试面板；**24 题 Eval（74 项测试）**，**Top-5 召回率 69.4% → 100%、MRR 0.55 → 0.97、P95 15.6ms** | [![Live Demo](https://img.shields.io/badge/Live_Demo-Online-46E3B7?logo=render&logoColor=white)](https://rag-knowledge-qa-nzvw.onrender.com) | [![CI](https://github.com/zyh1901519038-ops/rag-knowledge-qa/actions/workflows/ci.yml/badge.svg)](https://github.com/zyh1901519038-ops/rag-knowledge-qa/actions) |
| **[chatbi-sql-workbench](https://github.com/zyh1901519038-ops/chatbi-sql-workbench)**<br>企业级 Text-to-SQL 智能数据分析工作台 | FastAPI + React 18/TS + `sqlglot` + SQLite + Docker；内置 8 表 10,496 行电商/SaaS 业务库、Schema 剪枝（**Token -51.5%**）、`sqlglot` AST 只读安全护栏（100% 拦恶意注入）、报错 Self-Correction 自动修复与原生 SVG 图表；**25 题 Spider 风格 Eval（143 项测试）**，**EX 准确率 84% → 100%** | [![Live Demo](https://img.shields.io/badge/Live_Demo-Online-46E3B7?logo=render&logoColor=white)](https://chatbi-sql-workbench.onrender.com) | [![CI](https://github.com/zyh1901519038-ops/chatbi-sql-workbench/actions/workflows/ci.yml/badge.svg)](https://github.com/zyh1901519038-ops/chatbi-sql-workbench/actions) |

<sub>注：免费托管实例休眠后首次打开约需 30 秒唤醒，打开后免登录、免填 API Key 即可直接交互体验。</sub>

---

## 系统底层与嵌入式 Linux

- **[linux-chardev-driver](https://github.com/zyh1901519038-ops/linux-chardev-driver)** — Linux 字符设备驱动（C） [![CI](https://github.com/zyh1901519038-ops/linux-chardev-driver/actions/workflows/ci.yml/badge.svg)](https://github.com/zyh1901519038-ops/linux-chardev-driver/actions)
  动态设备号申请、`cdev` 注册、`class_create` 自动建节点、`file_operations` 全套（open / read / write / ioctl / poll）、内核环形缓冲区 + mutex + `wait_queue` 阻塞/非阻塞读；CI 中真实编译内核模块并运行多进程并发测试。
- **[modbus-toolkit](https://github.com/zyh1901519038-ops/modbus-toolkit)** — Modbus RTU / TCP 协议栈（Python） [![CI](https://github.com/zyh1901519038-ops/modbus-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/zyh1901519038-ops/modbus-toolkit/actions)
  RTU（CRC16）与 TCP（MBAP）双封帧、PDU 层复用、5 个功能码与异常响应、TCP 从站模拟器与命令行主站；**23 项单元测试**（含真实 Socket 联调与 TCP 半帧补齐）。
- **[firmware-analyzer](https://github.com/zyh1901519038-ops/firmware-analyzer)** — 固件镜像静态分析工具（Python） [![CI](https://github.com/zyh1901519038-ops/firmware-analyzer/actions/workflows/ci.yml/badge.svg)](https://github.com/zyh1901519038-ops/firmware-analyzer/actions)
  20 种文件系统/压缩流签名扫描、分块香农熵分析判定加密段、ext 超级块定位（0x438）、UTF-16 中文串提取与硬编码凭据检测；**21 项单元测试**。

---

## 技术栈

- **AI 与多 Agent 工程**：`Orca 多 Agent 编排 (Codex / Antigravity / DeepSeek Harness)` `LLM Gateway (熔断/降级/语义缓存/限流)` `Agent & MCP` `Hybrid RAG (BM25 / RRF / Rerank)` `Text-to-SQL (sqlglot AST)` `Trace & Eval` `ComfyUI 量化与 LoRA`
- **全栈与后端**：`Python` `FastAPI` `React 18` `TypeScript` `Tailwind CSS` `POST SSE` `SQLite WAL` `Docker` `GitHub Actions CI`
- **系统与嵌入式**：`C / C++` `Linux 驱动` `Framebuffer / input` `TCP Socket` `aarch64 交叉编译` `RK3568` `STM32`

---

<sub>所有代码仓库均附自动化单测与 CI，欢迎点击上方 Live Demo 直接体验。</sub>

