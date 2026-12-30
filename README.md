```bash
$ whoami
kongweiguang — native desktop & UI, AI agent & realtime voice builder

$ ls ~/focus
rust/kpui   rust/gpui   iroh/p2p   java-21/agent   livekit/voice   mcp/skills
```

<p align="center">
  <samp>
    <a href="https://github.com/kongweiguang/Gmark">Gmark</a> ·
    <a href="https://github.com/kongweiguang/Kerminal">Kerminal</a> ·
    <a href="https://github.com/kongweiguang/nndesk">nnDesk</a> ·
    <a href="https://github.com/kpui-rs/kpui">KPUI</a> ·
    <a href="https://github.com/kpui-rs/kode">Kode</a>
    <br />
    <a href="https://github.com/open-ja/ja">Ja</a> ·
    <a href="https://github.com/open-ja/livekit-java">livekit-java</a> ·
    <a href="https://github.com/open-ja/livekit-agents-java">livekit-agents-java</a>
  </samp>
</p>

<br />

### Native Desktop

- **[Gmark](https://github.com/kongweiguang/Gmark)** — 本地优先桌面工作台，支持 Markdown 所见即所得编辑、离线 Typst 排版、代码阅读与零 LSP 符号跳转，以及 JSON/JSONL、CSV/TSV、SVG 与 PDF 预览
- **[Kerminal](https://github.com/kongweiguang/Kerminal)** — 原生桌面终端与远程工作台，支持 SSH / SFTP / 嵌入式 RDP / 串口分屏、Docker / Podman / tmux 运维、双模 MCP AI Agent 与零 WebView [原生插件系统](https://github.com/kongweiguang/Kerminal-Plugins)
- **[nnDesk](https://github.com/kongweiguang/nndesk)** — 基于 Iroh 1.5 P2P 的超低延迟原生远程桌面，支持 4:4:4 / 10-bit HDR 硬编、多屏与虚拟屏、语音对讲及文件传输，配套 [Mobile](https://github.com/kongweiguang/nndesk-mobile)（Android / iOS）、零安装 [Web](https://github.com/kongweiguang/nndesk-web) 与自托管 [Server](https://github.com/kongweiguang/nndesk-server)

### Native UI · [kpui-rs](https://github.com/kpui-rs)

- **[KPUI](https://github.com/kpui-rs/kpui)** — 超轻量（`<= 2.5 MB`）、Agent-First 的 Rust 原生桌面 UI 框架，基于 32B `Slot` 内核、Direct3D 11 AOT 与 CPU SIMD 渲染，内置无头测试 `kpui_test` 与 `kpui_mcp`，配套[双语文档站](https://kpui-rs.github.io/kpui-docs/)
- **[Kode](https://github.com/kpui-rs/kode)** — 基于 Rust + KPUI 构建的零 WebView 原生代码编辑器与工作台，提供 GB 级文本缓冲、ConPTY 终端与 Git Diff

### AI Agent & Realtime Voice · [OpenJa](https://github.com/open-ja)

- **[Ja](https://github.com/open-ja/ja)** — 极简纯 Java 21 后端 AI Agent 运行时，提供双循环运行时、树形会话、持久化工具账本、统一 HITL 审批、结构化输出、MCP / Skills、Docker 沙箱及 Spring Boot / Solon Starter，配套[在线文档](https://open-ja.github.io/ja-docs/)与[参考应用](https://github.com/open-ja/ja-agent-demo)
- **[livekit-java](https://github.com/open-ja/livekit-java)** — JDK 21 LiveKit 实时音视频 SDK，基于 JNA 直连官方 Rust `livekit-ffi`（零 Python 侧车），支持 Room、音视频 PCM、Data Streams、RPC、E2EE 与 DataTrack
- **[livekit-agents-java](https://github.com/open-ja/livekit-agents-java)** — 轻量、厂商中立的 JDK 21 实时语音 Agent 工作流底座，基于虚拟线程同进程运行，内置 Silero VAD v5 / Smart Turn v3 端侧检测，可桥接 [Ja](https://github.com/open-ja/ja)、AgentScope Java、Spring AI、LangChain4j 等框架

<br />

<p align="center">
  <sub>偏爱低开销与快响应，把每天要用的工具打磨顺手。</sub>
</p>
