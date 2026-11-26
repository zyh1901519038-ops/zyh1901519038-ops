# 周仪弘 / Zhou Yihong

2027 届 · 武昌首义学院 · 计算机科学与技术
方向：**嵌入式 Linux**（驱动 / 板级）· **AI 应用**（Agent / RAG / 本地部署）

---

## 系统与底层

**[linux-chardev-driver](https://github.com/zyh1901519038-ops/linux-chardev-driver)** — Linux 字符设备驱动（C）
设备号申请、`cdev` 注册、`class_create` 自动建节点；`file_operations` 全套（open/read/write/ioctl/poll）；内核环形缓冲区 + mutex；`wait_queue` 阻塞读与非阻塞分支。多进程并发测试 + 一键脚本。

**[modbus-toolkit](https://github.com/zyh1901519038-ops/modbus-toolkit)** — Modbus RTU / TCP 协议栈（Python）
两种封帧（CRC16 + MBAP），PDU 层复用，5 个功能码与异常响应；TCP 从站模拟器 + 命令行主站。**23 个单元测试，3 个起真实 socket 联调。**

**[firmware-analyzer](https://github.com/zyh1901519038-ops/firmware-analyzer)** — 固件镜像分析（Python）
20 种文件系统/压缩流签名扫描（按首字节建索引，单次遍历）；分块香农熵判断压缩或加密；ext 超级块定位（0x400，magic 在 0x438）；硬编码凭据检测。**21 个单元测试 + 自带固件合成器。**

## AI 应用

**[mini-coding-agent](https://github.com/zyh1901519038-ops/mini-coding-agent)** — 大模型工具调用 Agent（Python）
「模型选工具 → 执行 → 结果回填」循环；路径沙箱、命令白名单、上下文压缩、异常回喂；trace 落盘。**10 个单元测试覆盖注入与逃逸。**

**[rag-knowledge-qa](https://github.com/zyh1901519038-ops/rag-knowledge-qa)** — RAG 知识库问答（React + TypeScript / Node.js）
分段（含重叠窗口）→ 向量检索 top-k → 上下文拼接 → SSE 流式回答 → 引用展示；相似度阈值 + 拒答策略。前后端独立完成。

---

## 技术栈

`C / C++` `Python` `Linux` `Git` `Node.js` `React / TypeScript` `大模型 API` `Prompt / Agent / RAG`

---

<sub>项目均附单元测试，`git clone` 后可直接运行；CI 通过情况见各仓库的 Actions 标识。</sub>
