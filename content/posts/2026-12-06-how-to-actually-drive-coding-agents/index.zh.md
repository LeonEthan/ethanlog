---
title: "如何真正驱动 Coding Agent"
date: 2026-12-06T20:00:00-08:00
draft: false
tags: ["ADE", "AI Coding", "MCP", "ACP", "Multi-Agent", "Architecture", "Security"]
author: "Ethan"
summary: "抛开晦涩的协议缩写，从零拆解 Rex、Herdr、Orca、Paseo 与 T3 Code 在驱动 Agent、跨 Agent 协作、权限控管与跨机编排上的真实工程取舍。"
ShowToc: true
TocOpen: false
math: false
---

<div class="update-box">
<strong>ADE 编排系列 #01：</strong> 文中协议状态与五款产品（Rex、Herdr、stablyai/orca、Paseo、T3 Code）细节均基于官方规范与源码核实至 2026 年 12 月 6 日。CLI 参数、RFC 编号、加密套件和单号统一收在文末速查表，让正文保持轻快。
</div>

桌面上开两三个窗口跑 Claude Code 和 Codex，看着不过是一列任务、几个 Git Worktree 和滚动的代码改动。把 Rex、Herdr、stablyai/orca、Paseo 和 T3 Code 这几款 **ADE**（Agentic Development Environment，托管和调度多路 Coding Agent 的开发环境）的源码翻一遍就会发现：它们啃下的硬骨头几乎都跟提示词无关，全是系统工程账。

先放开协议缩写。从零写一套驱动 Coding Agent 的工具，顺着做下去会依次撞上四个实际问题：

1. 怎么从程序里驱动单个 Agent，同时保留实时插手交互的能力？
2. 怎么让 Agent A 调动 Agent B 或外部工具，又不把上下文撑爆？
3. 放手自主干活甚至开放外部接入后，怎么管住权限与审批？
4. 一旦任务跨到另一台机器上，链路、密钥和状态恢复会有何变化？

顺着这四步拆开，各家为什么长得截然不同、各自拿什么换了什么，一下就清楚了。

## 一、先让程序稳稳驱动一个 Agent

在应用里拉起 Claude Code 或 Codex，五分钟就能跑通原型：走一次性批处理 CLI 调用（例如单次 `claude -p --output-format json` 或 `codex exec --json`），从 stdout 解析 JSON 结果。在权限配死的 CI 容器里，这类无状态批处理很省事。

回到日常写代码，单向批处理管道很快就会卡壳：跑了五秒发现 Agent 改错目录，没法半路纠偏；碰上陌生命令等确认，进程直接报错或拒绝。（需要区分的是，一旦启用双向流式 JSON——例如 Claude Code 的 `--input-format stream-json --output-format stream-json --permission-prompt-tool stdio`——它就不再是单向管道，实质上已经跨入了厂商原生的结构化会话协议，Claude Agent SDK 底层走的正是这条双向 stdio 流。）

由此，工程设计清晰地分出两条主干：留在终端字节流层升级管道，或升维到结构化会话协议。

![现代 ADE 的控制光谱：终端级控制 vs. 语义级控制](/images/ade-01/control-spectrum.jpg)

### 留在终端层：常驻 PTY 配合 OSC 7501

终端派很实在：Claude Code、Codex 自带的 **TUI**（终端交互界面，命令行里带代码差异和确认框的全屏视图）每周都在改，大家早用顺手了，外头套壳 GUI 重写太折腾。不如起一个常驻后台服务托管所有 **PTY**（伪终端，操作系统承载交互式终端会话的底层设备），桌面端或 CLI 连上去看画面，合上笔记本后台也照跑。

纯 tmux 的痛点是六个分屏只剩六块字符网格，分不清哪个在编译、哪个早卡在 `[y/N]` 上干等，拿正则抓屏幕又极易崩。2026 年 10 月发布的 Program Status Protocol（OSC 7501）补上了缺口：Agent 或包装脚本发一段标准转义序列上报 `idle`、`working`、`done`、`blocked`、`error`（退出发 `clear`），分屏一进 `blocked` 侧边栏立刻亮灯，原生 TUI 手感原样保留。

### 升维到结构化会话协议

状态灯只能喊人看屏幕。`blocked` 告诉你 3 号分屏在等人，程序面对原始字节流却分不出它是想跑 `npm test` 还是删测试库，也没法在手机上画 Diff 卡片或按参数自动放行。

要拿语义控制力，就得用双向协议直接和 **Harness**（包在模型外层的命令行运行时外壳，如 Claude Code 或 Codex CLI，负责改文件与跑工具循环）对话：

- **厂商原生 SDK 与 App-Server。** 如 Claude Agent SDK 与 OpenAI Codex app-server，新特性当天可用且自带传输底座：Codex app-server 原生支持本地 stdio、Unix 套接字与令牌鉴权 WebSocket（前置 TLS 代理可走 `wss://`）。
- **ACP（Agent Client Protocol）。** Zed 与 JetBrains 共治的开放 JSON-RPC 协议，类似编辑器的 LSP。客户端发 `initialize`、`session/new`、`session/prompt`，Agent 推回 `session/update` 与权限请求；`session/new` 支持直接传入 `mcpServers` 配好工具。截至 2026 年底，稳定版 v1 仅支持本地 stdio NDJSON（v2 为 Preview，远程 `/acp` 为 Draft）。

### 各路径利弊与产品落点

- **一次性批处理 CLI**：零常驻进程，适合无状态 CI（如 `codex exec --json`、单轮 `claude -p`）；但单向管道无法中途转向或实时审批。若切到双向 `stream-json`，则已进入下方的厂商原生结构化协议范畴。
- **常驻 PTY + OSC 7501（Rex、Herdr）**：Rex（基于 libghostty）与 Herdr（Rust herdr-core）完整保留原生 TUI 且断连不丢现场；局限是依赖程序或包装层发 OSC 7501，外层拿不到结构化工具参数。
- **原生 SDK / App-Server（T3 Code、stablyai/orca）**：T3 Code 为 Codex 和 Claude 维护专属原生驱动，第一时间吃满厂商特性、中途转向与原生传输；代价是每家都要维护独立适配层。
- **ACP 与多栈并存（Paseo、T3 Code、stablyai/orca）**：Paseo 结合原生、ACP 与插件在单 daemon 里驱动 30 多款目录 Agent；stablyai/orca 在桌面端并存 WebGL PTY、Claude SDK、Codex app-server 与 ACP。ACP 摊薄了接入成本，但远程传输定稿前仍需宿主自行桥接。

## 二、让 Agent 调动同伴与外部工具，且不撑爆上下文

往下控住单个 Agent 后，下一步正好把调用箭头掉头。

比如 Agent A 改完接口，想叫 Agent B 跑集成测试，或查工单。第一节是程序向下指挥 Harness；这一节变成了模型向上调编排器，或向外调外部工具。

过去常见两派：给 CLI 配一份 `SKILL.md` 手册，让模型在 Shell 里用 `git diff`、`jq` 和循环管道一轮拼出批处理；或者起 MCP 服务，把 `delegate_task` 注册成 JSON Schema 工具。

早期全量 MCP 挨骂主要是两笔账：开机挂四五个服务，七八十个 Schema 先烧几万 Token；遍历二十条数据得让模型来回跑二十轮。到 2026 年底，两项演进改写了这笔账。

![Coding Agent 使用外部工具的三种模式：全量预加载、按需发现与沙箱 Code Mode](/images/ade-01/capability-patterns.jpg)

### 按需发现，告别开场全量塞入

- **延迟工具搜索（Tool Search）。** 上下文只留极轻索引，用到再拉完整 Schema。Anthropic 的 Tool Search 已直接支持 MCP connector，闲置工具平时几乎不占窗口。
- **MCP 托管分发 Skills（SEP-2640）。** 本地 `SKILL.md` 容易在服务端改版后悄悄过期。提案已 Final、扩展处于 Beta 的 SEP-2640 让 MCP 服务端经 `skills/list` 与 `skill://` 按需下发手册，静态清单自带 SHA-256 校验。

工程实践里两者很互补：MCP 提供受控原子动作，Skill 手册教多步协作套路。

### 把胶水代码关进轻量沙箱

做循环过滤时，模型写五行代码远比连发十次 JSON 调用利索；如今也不必为此敞开宿主机 Bash。

Cloudflare Code Mode 是个直观参照：2,500 多个 API 端点若平铺成工具要占约 117 万输入 Token，压成 `search()` 与 `execute()` 后，初始工具描述开销仅约 1,000 Token。模型先查接口，再写段 JS/TS 丢进毫秒级启动的 Dynamic Workers V8 isolate 执行，碰不到本地磁盘也无任意外网出口。（注：约 1,000 Token 仅计初始工具描述开销，运行期检索片段与生成代码仍正常消耗 Token。）

Anthropic 有三个名字相近的能力需分清：Tool Search 支持 MCP connector；Code execution with MCP 是在沙箱内把 MCP 包装为代码 API 的模式；Programmatic Tool Calling（PTC）在托管容器内跑 Python 工具循环，但官方文档目前将 Messages API 的 MCP connector 列在限制项中。

无论走哪条路，JSON Schema 都只验参数形状，可靠协作仍靠服务端校验与幂等重试。

### 各路径利弊与产品落点

- **CLI + 本地 `SKILL.md`（stablyai/orca、Rex、Herdr）**：初始窗口极省、无协议服务负担、支持 Unix 管道；短板是引号转义偶有失误、本地文档易滞后。stablyai/orca 本机用 `orca` CLI 配 `SKILL.md` 编排，并用 `orca mcp connect` 接入外部 MCP；Rex 组合 `rex` CLI、`rex skill` 与 Lua；Herdr 官方提供 `hc` CLI 与 Socket（社区 herdr-mesh 另行用 MCP 包装）。
- **按需 MCP + 同步 Skills（Paseo、T3 Code、SEP-2640）**：跨 Harness 复用且不爆初始窗口，代价是协议栈偏重且 SEP-2640 仍在 Beta。Paseo 在 daemon 内置 MCP 并配 `/paseo-*` 官方可选 Skills；T3 Code 用 `tool_search` / `tool_call` 延迟加载可选编排与预览工具。
- **沙箱 Code Mode（Cloudflare Code Mode）**：压缩超大接口集初始开销并在 V8 隔离环境内消化循环，但需运维代码沙箱并承担运行期检索与代码生成 Token。

## 三、放手自主执行后，怎么管住权限与审批

盯着单个 Agent 改分支时，权限不显眼。一旦后台 Agent 为修测试打算清空共享测试库，或外部接入的 Agent 越界翻别的目录，权限控制就成了硬门槛。

第一节的向下控制通道，决定了这里能建哪一档护栏：

- **终端 `blocked` 提醒。** 靠 OSC 7501 在卡确认框时点亮侧边栏，不改原生交互，但程序读不懂屏幕参数，做不了自动规则拦截。
- **结构化审批回调。** 走 ACP 的 `session/request_permission` 或原生 SDK 钩子，敏感操作带明确选项（单次允许 / 会话允许 / 拒绝）和解析后参数，方便推手机审批卡、记审计流水或按参数自动放行。
- **多层独立权限上限。** 开放外部 Agent 与跨机委派后，单会话开关就不够用了。T3 Code 拆出三层独立边界：外部 HTTP MCP 可单独限权，最低锁死 Read only；内部线程自选模式（Supervised、Auto-accept edits、Auto、Full access）；跨环境连接（Linked Environments，Labs beta）有向不传递，取链路上限与来源线程模式的交集（按更严一侧执行），在协议与应用策略层防止跨机委派静默提权。但策略上限只约束工具调用与审批，一旦 Worker 允许在宿主机跑 Shell，它并不能替代操作系统级容器或 VM 沙箱。

### 换成 MCP 不等于进了沙箱

停掉 Bash 改走 MCP 并不会自动带来本地隔离：

- **本地 stdio MCP 只是管道，不是沙箱。** 本机用 `npx` 拉起未知 stdio MCP 服务，子进程直接继承当前用户账号的文件与环境变量权限。
- **MCP 自身还有三类协议风险：** Tool Poisoning（描述里藏提示词注入）、Rug Pull（批准后远端静默改行为）与 Confused Deputy（高权限服务替低权限调用方越权执行）。

### 各路径利弊与产品落点

- **终端 `blocked` 提醒（Rex、Herdr）**：零协议改造、保留原生提示，但全靠人眼看滚屏，无法做参数级自动控管。
- **语义级审批回调（Paseo、stablyai/orca、T3 Code）**：支持手机异地审批、结构化审计与自动策略，但与会话协议耦合更紧。
- **多层权限封顶（T3 Code）**：在策略层阻断外部接入与跨环境委派的静默提权，代价是配置层次更多，且替代不了宿主 Shell 执行或本地 stdio 进程的 OS 级容器沙箱。

## 四、当执行跨到另一台机器上

单机组件共享同一内核。把 Worker 搬到远端 Linux 机器或云 VM 后，网络穿透、密钥隔离与断线恢复会同时找上门。

常有人把跨机方案画成“SSH → 加密中继 → OAuth MCP”的单向阶梯，但真实系统经常混搭：Paseo 走端到端加密中继，落地后却用宿主机 CLI 登录态跑 Agent；T3 Code 可走 SSH 连通机器，同时用 OAuth HTTP MCP 管外部调用。拆成链路与身份、授权与密钥托管、执行沙箱、审计与撤销四道独立边界，才贴合实际。

![跨机安全四道边界：链路与身份、授权与密钥托管、执行沙箱、审计与撤销](/images/ade-01/security-boundaries.jpg)

### 1）跨网连通与落地边界

已有内网组网时，SSH 与 Tailscale 直接复用密钥和 ACL 把远端会话拉进本地。不便开防火墙入站端口时，出站 E2EE 中继让远端 daemon 主动外连，靠 Noise 协议端到端加密，中继看不到源码也改不了审批。

但传输加密只保路上：**指令在远端解密落地后，若仍跑在常规宿主账号下，磁盘上的 `~/.ssh`、`~/.aws` 和云凭证照样触手可及。**

### 2）密钥外置（以及受限 CLI 的反例）

治理型远程 MCP（2026-07-28 授权规范）把长期密钥留在服务端：客户端走 OAuth 2.1 + PKCE，自动发现授权服务，按预注册或客户端元数据文档（CIMD，替代已弃用 DCR）声明身份，并将令牌受众绑定到单一 MCP 服务，防跨服务重放。

这不代表跨机 CLI 天生比 MCP 弱。看个直接反例：把受限 CLI 放进远端容器或 Firecracker MicroVM，只挂代码目录、环境零长期密钥、禁公网直连，外部鉴权请求统一发给独立信任域的外置凭证代理，核验身份、目标与动作后在出站时注入短效窄权 Token。**就防止 Worker 窃取原始密钥而言**，只要代理严格落实动作级鉴权、目标受众绑定与审计，**“受限 CLI + 外置凭证代理”能达到与治理型远程 MCP 同级的密钥隔离**。但两者共享同一条前提边界：密钥外置防的是凭证泄露，防不住**代理滥用（Confused Deputy）**——被提示词注入或攻破的 Worker 仍可能滥用代理或 MCP 服务端愿意代为执行的高危动作。

反过来，挂了 OAuth 却暴露高危管理员命令的 MCP 一样危险；裸机 Bash 靠命令前缀白名单也会被 `git -c core.fsmonitor=...` 绕过。远程 MCP 真正的收益是标准化复用：免去按工具手写私有代理，任何兼容客户端都能直接复用受众绑定授权、参数门禁与到人审计。

### 3）断网与崩溃恢复

跨机连接随时会断。MCP 2026-07-28 将核心改为无会话设计（移除强制 `initialize` 与 `Mcp-Session-Id`，保留 Streamable HTTP 和 stdio），配合核心内置的 SEP-2322（中途多轮补要输入）与 Beta 版 SEP-2663 Tasks（可选异步句柄），减轻了单次长调用负担。

但单次调用句柄管不了多 Worker 任务图、重试防重与僵尸进程隔离。真正兜底仍靠编排器持久层：如运行时持久化任务 DAG 与邮箱，或采用 Event Log + Transactional Outbox 在触网前于本地单事务内原子落盘意图、状态投影、回执与待发队列。

```mermaid
sequenceDiagram
    autonumber
    participant Client as ADE 客户端（桌面 / 手机）
    participant Orch as 编排器（Event Log + Outbox）
    participant Harness as Harness（ACP / 原生）
    participant Remote as 远端沙箱 / MCP 网关

    Client->>Orch: 提交多步协作任务
    Orch->>Orch: 本地单事务原子写入意图与 Outbox
    Orch->>Harness: session/new（注入 mcpServers）+ session/prompt
    Harness->>Orch: tool_search / skills/list（按需拉取定义）
    Harness->>Remote: 受限调用（OAuth / 凭证代理，密钥外置）
    Remote-->>Harness: 触发敏感动作 -> session/request_permission
    Harness-->>Orch: 持久化结构化待审批请求
    Note over Client,Orch: 客户端中途断网休眠，远端状态与待审批单安然保留
    Orch-->>Client: 重连后推送审批卡片 -> 批准后恢复执行并落盘结果
```

### 各路径利弊与产品落点

- **SSH / Tailscale 远程会话（Rex、Herdr、stablyai/orca）**：复用现有密钥组网最快（Herdr `hc machine add`、Rex SSH 与内置 Tailscale、stablyai/orca SSH / Remote Orca Server / 云 VM），未套容器时默认继承远端宿主隐式凭证。
- **出站 E2EE 中继（Paseo）**：Paseo 的 `paseo-relay` 免开入站端口并用默认受保护模式的 Noise 加密让中继失明，但解密后的执行权限与本地 CLI 登录态仍在宿主机。
- **受限 CLI + 外置凭证代理**：在容器或 MicroVM 内配合严格动作鉴权与目标绑定时，可达到与远程 MCP 同级的密钥防泄露隔离，但每套工具都要自建代理规则，且同样需防范代理滥用。
- **治理型远程 MCP + 持久状态层（OAuth 2.1、T3 Code、stablyai/orca）**：兼顾跨 Harness 标准授权、到人审计与崩溃恢复（T3 Code Linked Environments + Event Log / Outbox；stablyai/orca 持久 DAG 与邮箱），代价是基础设施最重。

## 结语

Rex、Herdr、stablyai/orca、Paseo 和 T3 Code 形态各异，源于各自盯紧的场景不同：有人守住原生终端速度与手感，有人主打手机端派活审批，有人深耕多 Worktree 协作，也有人把分层权限与事件溯源做成底座。

不管自己搭还是选型，把几道边界分清最管用：终端 `blocked` 不是参数策略，本地 stdio 或 Git Worktree 都不是 OS 沙箱，链路加密不隔离远端磁盘密钥，密钥放进代理也防不住代理滥用，单次异步句柄更顶替不了编排器持久状态机。

最后补充一条文章边界：全文默认的前提是 ADE 作为外层控制面，跨进程异构编排外部独立的 Agent CLI。工程界还存在另一条截然不同的路线——将极简开源 Harness 以库的形式直接白盒嵌入宿主同一进程内（例如 Mario Zechner 的 [Pi](https://pi.dev/) / `pi-agent-core`，用内存回调替代大部分跨进程协议，同时也提供 JSON/RPC 模式）。这条进程内白盒路线与外部异构编排之间的取舍，留到本系列后续篇幅专门展开。

## 参考速查表（核实于 2026 年 12 月 6 日）

### A. 五大真实 ADE 横向对照

| ADE | 核心定位 | 向下控制 | 向上能力 | 跨机方式 |
| :--- | :--- | :--- | :--- | :--- |
| **Rex**（Superlogical） | libghostty Agent 终端 | 持久后台 Server + PTY + OSC 7501 | `rex` CLI（部分命令支持 JSON）+ `rex skill` + Lua `rex.ui` | SSH 与内置 Tailscale |
| **Herdr**（herdrdev/herdr-core） | Rust Apache-2.0 无头 PTY 运行时 | 持久 PTY 守护进程 + OSC 7501 | `hc` CLI 与 Socket *（社区 herdr-mesh 用 MCP 包装 `herdr` CLI）* | `hc machine add` 经 SSH（+ Tailscale） |
| **Orca**（stablyai/orca） | Worktree 优先桌面 ADE | xterm.js WebGL PTY + Claude SDK + Codex app-server + ACP | `orca` CLI + `SKILL.md`（DAG/邮箱）+ `orca mcp connect` *（对外暴露见 #13079，与同名 orca-cli/orca 无关）* | SSH、配对 Remote Orca Server、云 VM |
| **Paseo**（getpaseo/paseo） | Local-First 多端守护进程 | 原生 + ACP 适配器（具名 + 30+ 目录）+ 插件 | Daemon 内置 MCP + 官方可选 Skills（`/paseo-*`） | 出站 `paseo-relay`（`Noise_NK_25519_ChaChaPoly_SHA256` E2EE；旧模式 NaCl `box` 缺少重放保护） |
| **T3 Code**（pingdotgg/t3code） | 事件溯源型控制面 | `effect-codex-app-server` + 原生 Claude + `effect-acp` | HTTP MCP（OAuth，上限可至 Read only）+ 延迟 `tool_search`/`tool_call` | Linked Environments（Labs beta，有向不传递，执行锚定代码库主机）+ LAN/SSH/Tailscale/中继 |

### B. 跨机安全四列矩阵

| 部署形态 | 1. 链路与身份 | 2. 授权与凭证 | 3. 执行与数据隔离 | 4. 审计与撤销 |
| :--- | :--- | :--- | :--- | :--- |
| **SSH / Tailscale PTY** *（Herdr、Rex）* | SSH 密钥 + Tailscale | 默认继承远端宿主隐式凭证 | 宿主 OS（需另套容器/VM） | PTY 日志；吊销密钥 / ACL |
| **出站 E2EE 中继** *（Paseo）* | 出站连接 + `Noise_NK_25519_ChaChaPoly_SHA256` | 宿主机各提供商原生 CLI 本地认证 | Git Worktree + 宿主 OS | Daemon 日志；撤销已配对客户端密钥 |
| **Linked Env + 分层 MCP** *（T3 Code）* | 认证 RPC（LAN/SSH/Tailscale/中继） | 外部 HTTP MCP 上限（Read only）；线程模式 ∩ 链路权限 | 锚定代码库主机 + Worktree *（默认仍为宿主 OS 进程，需另配容器/VM 沙箱）* | Event Log / Outbox；解绑环境或吊销 OAuth |
| **受限 CLI + 凭证代理** *（反例方案）* | mTLS / SSH / 私有网络 | 外置代理托管密钥，注入短效窄权 Token *（需动作与目标校验以防代理滥用）* | 容器 / MicroVM、限目录挂载、禁直连公网 | 代理日志；销毁沙箱 / 受限于令牌 TTL 窗口 |
| **治理型远程 MCP** *（OAuth 2.1）* | HTTPS Streamable HTTP | 服务端密钥托管 + OAuth 2.1、PKCE、RFC 8707、CIMD *（仍需细粒度动作鉴权防 Confused Deputy）* | 服务端隔离运行时 + Schema RBAC 门禁 *（若 Worker 跑本地 Shell 仍需 OS 沙箱）* | 用户主体绑定 JSON-RPC / OTel；吊销 OAuth *（无状态 JWT 存在 TTL 吊销窗口，需配合 Introspection / 吊销检查逼近即时失效）* |

### C. 协议与实现细节快照

| 规范 / 实现 | 状态（2026-12） | 精确技术细节 |
| :--- | :--- | :--- |
| **MCP Core 2026-07-28** | 正式稳定版 | 核心无会话化（移除强制 `initialize`/`Mcp-Session-Id`）；随请求传元数据 + 可选 `server/discover`；保留 Streamable HTTP 与 stdio。 |
| **MCP SEP-2322（MRTR）** | Final（已进核心） | Multi Round-Trip Requests，支持工具调用中途向客户端索要输入并重发。 |
| **MCP SEP-2640（Skills）** | SEP Final / 扩展 Beta | `io.modelcontextprotocol/skills`：`skills/list`、`skills/get`、按需 `resources/read`（`skill://`）；静态清单含 SHA-256（`resources: "dynamic"` 无摘要）。 |
| **MCP SEP-2663（Tasks）** | SEP Final / 扩展 Beta | `io.modelcontextprotocol/tasks`：可选异步句柄（`tasks/get`、`tasks/update`、`tasks/cancel`）。 |
| **MCP 授权体系** | 规范稳定 *（OAuth 2.1 与 CIMD 为 IETF 草案）* | PKCE（`S256`）、RFC 9728 发现、RFC 8707 `resource` 受众校验；客户端注册顺序：预注册 → CIMD → 已弃用 DCR。 |
| **ACP v1 / v2 / 远程 `/acp`** | v1 稳定 / v2 Preview / 远程 RFD Draft | v1 仅本地 stdio NDJSON；远程 `/acp` 提案含 HTTP/2（POST/GET/DELETE + SSE）与 WebSocket Upgrade。 |
| **Codex app-server** | 生产可用 | 官方监听器接受 `stdio://`、`unix://`、`unix://PATH`、`ws://IP:PORT`、`off`；服务端鉴权用 `--ws-auth capability-token` + `--ws-token-file`/`--ws-token-sha256`；客户端经 TLS 代理连 `wss://` 用 `--remote-auth-token-env`。 |
| **Program Status（OSC 7501）** | 已发布（2026-10-06） | 状态枚举：`idle`、`working`、`done`、`blocked`、`error`（加 `clear`）。 |

## Citation

> Ethan. (Dec 2026). How to Actually Drive Coding Agents (如何真正驱动 Coding Agent). *Ethan's Log*. https://ethanslog-66e.pages.dev/zh/posts/2026-12-06-how-to-actually-drive-coding-agents/

```bibtex
@article{ethan2026driveagents_zh,
  title   = "如何真正驱动 Coding Agent (How to Actually Drive Coding Agents)",
  author  = "Ethan",
  journal = "Ethan's Log",
  year    = "2026",
  month   = "Dec",
  url     = "https://ethanslog-66e.pages.dev/zh/posts/2026-12-06-how-to-actually-drive-coding-agents/"
}
```

## References

1. Model Context Protocol：[MCP 2026-07-28 发布公告](https://blog.modelcontextprotocol.io/posts/2026-07-28/)、[传输规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)、[授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)、[安全最佳实践](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)、[扩展总览](https://modelcontextprotocol.io/extensions/overview)。
2. MCP SEPs：[SEP-2640 Skills Extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2640-skills-extension.md)、[SEP-2663 Tasks Extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2663-tasks-extension.md)、[SEP-2322 Multi Round-Trip Requests](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2322-MRTR.md)。
3. IETF 授权：[RFC 8707 Resource Indicators](https://www.rfc-editor.org/rfc/rfc8707)、[OAuth 2.1 Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)、[CIMD Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/)。
4. Agent Client Protocol (ACP)：[治理](https://agentclientprotocol.com/community/governance)、[v1 Transports](https://agentclientprotocol.com/protocol/v1/transports)、[v1 Session Setup](https://agentclientprotocol.com/protocol/v1/session-setup)、[v1 Prompt Turn](https://agentclientprotocol.com/protocol/v1/prompt-turn)、[v2 Preview](https://agentclientprotocol.com/protocol/v2/overview)、[远程传输 RFD](https://agentclientprotocol.com/rfds/streamable-http-websocket-transport)。
5. Anthropic：[Code Execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp)、[Tool Search Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)、[Programmatic Tool Calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling)。
6. Cloudflare：[Code Mode for MCP](https://blog.cloudflare.com/code-mode-mcp) & [Dynamic Workers Code Mode](https://developers.cloudflare.com/dynamic-workers/examples/codemode/)。
7. Invariant Labs：[MCP Security Notification (Tool Poisoning)](https://invariantlabs.ai/blog/mcp-security-notification)。
8. Mitchell Hashimoto / Superlogical（Rex）：[OSC 7501](https://mitchellh.com/writing/program-status-osc7501)、[Rex 概览](https://www.superlogical.com/rex/docs/what-is-rex)、[Program Status 线协议](https://www.superlogical.com/rex/docs/build/program-status)、[远程接入](https://www.superlogical.com/rex/docs/linux/remote-access)。
9. Herdr：[herdrdev/herdr-core](https://github.com/herdrdev/herdr-core)、[Connecting the Machines](https://herdr.dev/blog/connecting-the-machines/)、[RMNGL/herdr-mesh](https://github.com/RMNGL/herdr-mesh)。
10. OpenAI Codex：[app-server-transport](https://github.com/openai/codex/blob/main/codex-rs/app-server-transport/src/transport/mod.rs) & [app-server-client/src/remote.rs](https://github.com/openai/codex/blob/main/codex-rs/app-server-client/src/remote.rs)。
11. Stably Orca（stablyai/orca）：[Orchestration CLI](https://github.com/stablyai/orca/blob/main/docs/site/content/docs/cli/orchestration.mdx)、[Ways to Run](https://github.com/stablyai/orca/blob/main/docs/site/content/docs/ways-to-run.mdx)、[orca mcp（v1.4.294）](https://github.com/stablyai/orca/blob/v1.4.294/src/cli/specs/mcp.ts)、[Issue #13079](https://github.com/stablyai/orca/issues/13079)。
12. Paseo（getpaseo/paseo）：[Providers](https://paseo.sh/docs/providers)、[MCP](https://paseo.sh/docs/mcp)、[Skills](https://paseo.sh/docs/skills)、[安全模型](https://paseo.sh/docs/security)。
13. T3 Code（pingdotgg/t3code）：[Internals Overview](https://github.com/pingdotgg/t3code/blob/main/docs/internals/overview.md)、[Outside Agents](https://t3.codes/docs/outside-agents)、[Permission Modes](https://t3.codes/docs/permission-modes)、[Remote Access & Linked Environments](https://t3.codes/docs/remote-access#linked-environments)。
