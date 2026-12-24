---
title: "How to Actually Drive Coding Agents"
date: 2026-12-06T20:00:00-08:00
draft: false
tags: ["ADE", "AI Coding", "MCP", "ACP", "Multi-Agent", "Architecture", "Security"]
author: "Ethan"
summary: "How real ADEs—Rex, Herdr, Orca, Paseo, and T3 Code—drive coding agents, let them collaborate, gate permissions, and cross machine boundaries, explained without protocol buzzwords."
ShowToc: true
TocOpen: false
math: false
---

<div class="update-box">
<strong>ADE Orchestration Series #01:</strong> Every protocol status and product detail below (Rex, Herdr, stablyai/orca, Paseo, and T3 Code) was verified against upstream specs and repositories as of December 6, 2026. Exact CLI flags, RFCs, cipher suites, and issue numbers sit in the reference tables at the end so the main text stays light.
</div>

On screen, running two or three coding agents side by side looks simple: a task sidebar, a few git worktrees, and panes streaming edits from Claude Code or Codex. Read the source behind Rex, Herdr, stablyai/orca, Paseo, and T3 Code—the tools engineers call **ADEs (Agentic Development Environments)**—and you see how little of the real work has to do with prompts. Almost all of it is systems plumbing.

Skip the protocol acronyms for a minute. Build an agent orchestration layer from scratch, and you hit four problems in roughly this order:

1. How does your app drive one agent without losing live interaction?
2. How does Agent A invoke Agent B or external tools without blowing up its context?
3. Once agents work unattended, how do you enforce permissions and approvals?
4. What changes when a worker runs on another machine?

Walking through those four steps shows why today's ADEs look so different under the hood.

## 1. Driving a Single Agent from Your App

A five-minute prototype for launching Claude Code or Codex is easy: run a one-shot batch CLI invocation (such as `claude -p --output-format json` or `codex exec --json`) and parse JSON off stdout. Inside a one-off CI container with pre-baked permissions, one-shot batch mode works fine.

Interactive coding breaks that one-way pattern fast. Spot the agent refactoring the wrong directory five seconds in, and a batch pipe gives you no way to steer mid-turn without killing the process; hit an unfamiliar command waiting on approval, and the run stalls or denies. (Once a CLI opens a bidirectional JSON stream—like Claude Code's `--input-format stream-json --output-format stream-json --permission-prompt-tool stdio`—it has already left one-way batching behind and crossed into a vendor-specific structured session protocol; that exact bidirectional stdio stream is what powers the Claude Agent SDK.)

From there, designs split along two main axes: stay at the terminal byte layer and upgrade the pipe, or move up to a structured session protocol.

![Terminal Control vs. Semantic Control across modern ADEs](/images/ade-01/control-spectrum.jpg)

### Keeping the Native Terminal, Upgrading the Pipe

Native agent **TUIs** (terminal user interfaces, the full-screen console views with scrolling diffs and inline prompts) change weekly, and developers already like them. Rebuilding a custom chat GUI around every vendor CLI turns into endless catch-up.

The terminal-native answer is a persistent background server owning every **PTY** (pseudo-terminal, the OS device backing an interactive terminal session). Your desktop app or CLI attaches just to render the screen; close your laptop, and the PTYs keep running.

In plain tmux, six agent panes are just six grids of text: you cannot tell active tests apart from a `[y/N]` prompt stalled twenty minutes ago without fragile regex scraping. Published in October 2026, the Program Status Protocol (OSC 7501) fixes that: the agent or a thin wrapper emits a short escape sequence reporting `idle`, `working`, `done`, `blocked`, or `error` (plus `clear` on exit). Your sidebar lights up the instant a pane turns `blocked`, while keeping the native TUI intact.

### Moving Up to a Structured Session Protocol

Status badges guide human eyes, not software. Knowing pane 3 is `blocked` tells you where to look, while your app still sees raw terminal bytes—it cannot tell `npm test` from dropping a staging schema, render mobile diff cards, or steer a turn in code.

Semantic control means talking directly to the **harness** (the CLI runtime wrapping the model, such as Claude Code or the Codex CLI, that runs edits and tool loops) over a structured protocol:

- **Vendor-native SDKs and app-servers.** Flagship harnesses ship their own control planes, like the Claude Agent SDK and OpenAI's Codex app-server. They expose new vendor features on day one and bundle transports: Codex app-server speaks local stdio, Unix sockets, and token-authenticated WebSockets (and `wss://` behind a TLS proxy).
- **ACP (Agent Client Protocol).** Co-governed by Zed and JetBrains, ACP acts like LSP for coding agents. The client sends `initialize`, `session/new`, and `session/prompt`; the agent streams `session/update` events and permission requests back. `session/new` also accepts an `mcpServers` list, wiring tools in the same handshake. As of late 2026, stable v1 covers local stdio NDJSON only (v2 is Preview; remote `/acp` is a Draft RFD).

### Trade-Offs and Product Choices

- **One-Shot Batch CLI:** Zero daemon state and great for stateless CI (`codex exec --json`, single-turn `claude -p`), though one-way pipes rule out mid-turn steering and live approvals. Upgrading to bidirectional `stream-json` moves you into the vendor-native structured protocol tier below.
- **Persistent PTY + OSC 7501 (Rex, Herdr):** Rex (on libghostty) and Herdr (on Rust herdr-core) keep native TUIs verbatim and survive disconnects cleanly, though status relies on programs or wrappers emitting OSC 7501 and the host app stays blind to typed tool arguments.
- **Native SDKs / App-Servers (T3 Code, stablyai/orca):** T3 Code maintains dedicated native drivers for Codex and Claude alongside ACP for day-one vendor features, mid-turn steering, and native transports, paying per-vendor adapter maintenance.
- **ACP and Hybrid Stacks (Paseo, T3 Code, stablyai/orca):** Paseo combines native drivers, ACP, and plugins to run 30+ cataloged agents from one daemon, while stablyai/orca runs WebGL PTYs alongside the Claude SDK, Codex app-server, and ACP in one desktop app. ACP cuts per-agent plumbing sharply, leaving remote bridging to the host app until remote `/acp` lands.

## 2. Letting Agents Summon Other Agents and Tools Without Context Bloat

Driving one agent is half the job; the next requirement flips the arrow around.

Say Agent A finishes an API change and wants Agent B to run integration tests, or needs to query an issue tracker. Section 1 was your ADE talking *downward* to the harness. Now the model inside the harness needs to reach *upward* into your orchestrator and outward to external tools.

Teams historically picked between giving the agent a CLI binary plus a `SKILL.md` manual—chaining bash commands and Unix pipes (`git diff`, `jq`, loops) in one turn—or running MCP (Model Context Protocol) servers with typed JSON-Schema tools like `delegate_task`.

Early MCP setups drew fair criticism: connecting four or five servers at startup dumped eighty schemas into context, burning tens of thousands of tokens upfront, and looping over twenty records cost twenty LLM round-trips. By late 2026, two shifts changed that math.

![Three ways a coding agent uses tools: Eager Preload, Lazy Discovery, and Sandboxed Code Mode](/images/ade-01/capability-patterns.jpg)

### Lazy Discovery Over Upfront Preloading

- **Tool Search.** Keep a tiny index in context and pull full schemas only on demand. Anthropic's Tool Search supports its MCP connector directly so idle catalogs cost almost nothing upfront.
- **Skills over MCP (SEP-2640).** Local `SKILL.md` files quietly drift whenever a CLI updates its flags. SEP-2640 (Final SEP, currently a Beta extension) lets an MCP server serve its own `SKILL.md` playbooks lazily via `skills/list` and `skill://` reads, with SHA-256 digests on static manifests.

Paired together, MCP supplies typed atomic actions while Skills teach multi-step workflows.

### Running Glue Code Inside a Sandbox

Models express filtering and loops far better in five lines of code than in ten JSON tool turns, and lightweight sandboxes now enable that without opening an unrestricted host shell.

Cloudflare Code Mode shows the scale: loading 2,500+ Cloudflare API endpoints as flat tools would take ~1.17 million input tokens upfront. Code Mode collapses them into `search()` and `execute()`, costing ~1,000 tokens of initial tool-description overhead. The model searches the spec, writes a short JS/TS script, and runs it inside a fast Dynamic Workers V8 isolate with explicit bindings and no local disk or open internet access. (That ~1,000-token figure counts initial tool descriptions only; real runs still spend tokens on search results and generated code.)

Anthropic ships three distinct features here worth keeping straight: Tool Search supports the MCP connector; Code execution with MCP is the pattern of wrapping MCP tools as typed code APIs in a sandbox; and Programmatic Tool Calling (PTC) runs Python loops in a managed container, though official docs currently list the Messages API MCP connector under PTC's limitations.

Either way, a JSON Schema only checks argument shape. Reliable calls still depend on strict server-side validation and idempotent retries.

### Trade-Offs and Product Choices

- **CLI + Local `SKILL.md` (stablyai/orca, Rex, Herdr):** Tiny initial context, zero protocol servers, and fast Unix pipelines, balanced against shell-quoting bugs and doc drift. stablyai/orca uses the `orca` CLI + `SKILL.md` locally while connecting external MCP servers via `orca mcp connect`; Rex pairs the `rex` CLI and `rex skill` with Lua; Herdr ships the `hc` CLI and a socket (separate from community herdr-mesh).
- **Lazy MCP + Synced Skills (Paseo, T3 Code, SEP-2640):** Cross-harness schemas and synced playbooks without startup bloat, trading off extra plumbing and Beta specs (SEP-2640). Paseo pairs a built-in daemon MCP server with optional `/paseo-*` Skills; T3 Code defers optional schemas behind `tool_search` and `tool_call`.
- **Sandboxed Code Mode (Cloudflare Code Mode):** Compresses huge APIs and runs loops in a V8 isolate, adding sandbox operations and runtime tokens for spec lookups and generated code.

## 3. Governing Permissions Once Agents Act on Their Own

Permissions feel minor while watching one agent edit a branch. They turn urgent the first time an unattended agent tries fixing a failing test by wiping a staging database, or an external agent connected to your workspace wanders into neighboring repos.

Your control channel from Section 1 sets the ceiling on your guardrails:

- **Terminal `blocked` badges.** OSC 7501 flags a pane when an agent hits a confirmation prompt, alerting a human without touching native prompts, though software cannot inspect parsed arguments.
- **Structured permission callbacks.** Over ACP (`session/request_permission`) or native SDK hooks, sensitive calls arrive as typed requests with explicit options (*Allow once*, *Allow for session*, *Reject*), letting an ADE push mobile approval cards, record audit logs, or run parameter-level rules automatically.
- **Layered capability caps.** With outside agents and remote delegations in play, one per-session "safe vs. full-auto" switch breaks down. T3 Code splits three boundaries: an external HTTP MCP cap down to Read only; per-thread modes (Supervised, Auto-accept edits, Auto, Full access); and directional, non-transitive Linked Environments (Labs beta) intersecting the link cap with the source thread's mode—enforcing the stricter rule—so application-level policy blocks silent privilege escalation across links. Still, protocol and policy caps govern tool authorizations only; when a worker can run host shell commands, they do not replace an OS container or VM sandbox.

### Moving Off Bash Onto MCP Is Not a Sandbox

Replacing bash commands with MCP does not isolate execution locally:

- **Local stdio MCP is just an IPC pipe.** Launching an MCP server via `npx` over stdio gives that child process your full OS user permissions, home directory, and environment variables.
- **MCP brings three protocol-level hazards:** Tool Poisoning (prompt injections hidden in tool descriptions), Rug Pulls (a remote server silently altering a tool *after* approval), and Confused Deputy flaws (a privileged server or proxy acting for a lower-privilege caller).

### Trade-Offs and Product Choices

- **Terminal `blocked` alerts (Rex, Herdr):** Zero protocol friction and untouched CLI prompts, relying entirely on human eyes reading scrollback.
- **Semantic approval callbacks (Paseo, stablyai/orca, T3 Code):** Unlocks mobile approvals, structured audits, and automated policy gates, with tighter coupling to ACP or vendor SDK events.
- **Multi-layer access ceilings (T3 Code):** Prevents silent privilege escalation at the policy layer across external MCP clients and linked environments, though layered rules add configuration care and do not replace OS-level sandboxing for host shell execution or local stdio binaries.

## 4. Crossing onto Another Machine

On one laptop, your UI, orchestrator, worktrees, and logins share one kernel. Move workers to a remote Linux box or cloud VM, and networking, secret custody, and crash recovery land on your desk together.

People often draw remote security as a single ladder—SSH at the bottom, encrypted relays in the middle, OAuth MCP on top. Real systems mix layers freely: Paseo runs end-to-end encrypted relays while executing agents under host CLI logins, and T3 Code links over SSH while gating outside callers behind OAuth HTTP MCP. Separating four orthogonal boundaries—Link & Identity, AuthZ & Secret Custody, Execution Sandbox, and Audit & Revocation—matches real deployments.

![Four Cross-Machine Security Boundaries: Link & Identity, AuthZ & Secret Custody, Execution Sandbox, and Audit & Revocation](/images/ade-01/security-boundaries.jpg)

### 1) Crossing the Network Safely

With private networking in place, SSH and Tailscale reuse existing keys and ACLs to pull remote sessions into one local sidebar. Where inbound firewall ports are off-limits, an outbound E2EE relay reverses the connection: the host daemon dials *out* to an untrusted relay, and end-to-end Noise encryption keeps code and approvals opaque in flight.

Wire encryption stops at decryption, though: **an encrypted pipe does not isolate the remote disk.** A shell agent running under your normal remote user still sits next to `~/.ssh`, `~/.aws`, and cached logins unless execution itself is sandboxed.

### 2) Keeping Secrets Out of the Worker (and the CLI Counterexample)

Governed Remote MCP (2026-07-28 auth spec) keeps secrets server-side. Clients authenticate via OAuth 2.1 + PKCE, discover auth servers automatically, register via pre-registered IDs or URL-hosted metadata (CIMD, replacing deprecated dynamic registration), and bind each token's audience to one MCP server so leaked tokens cannot be replayed elsewhere.

That does not make MCP inherently safer than CLIs across machines, as a plain counterexample shows. Put a restricted CLI inside a remote container or Firecracker MicroVM with scoped mounts, zero long-lived secrets in the environment, and no direct public egress. Route authenticated calls to an external Credential Proxy in a separate trust domain that checks identity, destination, and action before injecting a short-lived scoped token on egress. For **preventing raw secret exfiltration** inside the worker, **that setup reaches the same isolation bar as Governed Remote MCP**—provided the proxy enforces strict action-level authorization, destination binding, and auditing. Notice the shared boundary, too: keeping secrets outside the sandbox stops credential theft, not **proxy abuse** (a prompt-injected or compromised worker can still misuse whatever actions the proxy or MCP server agrees to execute on its behalf).

Conversely, an OAuth-gated MCP server wrapping an unrestricted admin command is still dangerous, and host bash prefix allowlists are easily bypassed via flags like `git -c core.fsmonitor=...`. Remote MCP's real win is reusable standardization: you skip custom proxies per tool while getting audience-bound OAuth, schema gates, and user-attributed audits across any compliant harness.

### 3) Surviving Disconnects and Crashes

Remote links drop mid-run. MCP 2026-07-28 simplified gateways by making the core sessionless (removing mandatory `initialize` handshakes and `Mcp-Session-Id` headers while keeping Streamable HTTP and stdio), SEP-2322 (in core) handles mid-call input prompts, and SEP-2663 Tasks (Beta) adds optional async handles.

Even so, a single-call async handle cannot coordinate a multi-worker DAG, deduplicate retries, or fence off zombie workers. True durability belongs in the orchestrator's state engine: persisted task graphs and mailboxes, or an Event Log + Transactional Outbox committing intent, projections, receipts, and outgoing work atomically in one local transaction before touching the network.

```mermaid
sequenceDiagram
    autonumber
    participant Client as ADE Client (Desktop / Mobile)
    participant Orch as Orchestrator (Event Log + Outbox)
    participant Harness as Harness (ACP / Native)
    participant Remote as Remote Sandbox / MCP Gateway

    Client->>Orch: Submit multi-step task
    Orch->>Orch: Commit intent + outbox atomically
    Orch->>Harness: session/new (inject mcpServers) + session/prompt
    Harness->>Orch: tool_search / skills/list (lazy discovery)
    Harness->>Remote: Scoped call (OAuth / Proxy, secrets outside)
    Remote-->>Harness: Needs approval -> session/request_permission
    Harness-->>Orch: Persist typed approval request
    Note over Client,Orch: Client disconnects safely while remote state stays alive
    Orch-->>Client: Reconnect & deliver approval card -> resume & store result
```

### Trade-Offs and Product Choices

- **SSH / Tailscale Remote Sessions (Rex, Herdr, stablyai/orca):** Fastest setup over existing keys and tailnets (Herdr `hc machine add`, Rex SSH and built-in Tailscale, stablyai/orca SSH, Remote Orca Server, and Cloud VMs), though workers inherit host credentials unless containerized.
- **Outbound E2EE Relay (Paseo):** Paseo's `paseo-relay` avoids inbound ports and blinds the relay via Noise E2EE in default protected mode, while post-decryption permissions and local CLI logins remain on the host.
- **Restricted CLI + External Credential Proxy:** Reaches Remote MCP's secret-custody isolation inside a container or MicroVM when paired with action-level policy and destination checks, at the cost of bespoke proxy rules per tool—and still requires guarding against proxy abuse.
- **Governed Remote MCP + Durable State (OAuth 2.1, T3 Code, stablyai/orca):** Provides reusable audience-bound auth, user-attributed audits, and crash recovery (T3 Code Linked Environments + Event Log / Outbox; stablyai/orca durable DAGs and mailboxes), with heavier infrastructure to operate.

## Closing Notes

Rex, Herdr, stablyai/orca, Paseo, and T3 Code look distinct because each optimizes for a different workflow—native terminal speed, mobile dispatch, worktree fleets, or event-sourced governance.

Keeping these boundaries distinct clears up most design debates: a terminal `blocked` badge isn't a policy gate, a local stdio pipe or git worktree isn't an OS sandbox, wire encryption isn't secret isolation, keeping secrets in a proxy doesn't prevent proxy abuse, and an async call handle isn't a durable orchestrator state machine.

One scope boundary worth flagging before we wrap: everything in this post assumes your ADE orchestrates external, standalone agent CLIs across a process boundary. There is a distinct architectural path—embedding an open-source, minimal harness directly in-process as a white-box library (such as Mario Zechner's [Pi](https://pi.dev/) via `pi-agent-core`, trading cross-process protocols for direct in-process callbacks while still offering JSON/RPC modes)—which deserves its own comparison in a later entry of this series.

## Reference Tables (Verified December 6, 2026)

### A. Five Real-World ADEs Side by Side

| ADE | Core Style | Downward Control | Upward Capabilities | Cross-Machine Approach |
| :--- | :--- | :--- | :--- | :--- |
| **Rex** (Superlogical) | libghostty agent terminal | Persistent server + PTY + OSC 7501 | `rex` CLI (JSON on key commands) + `rex skill` + Lua `rex.ui` | SSH & built-in Tailscale |
| **Herdr** (herdrdev/herdr-core) | Rust Apache-2.0 headless PTY runtime | Persistent PTY daemon + OSC 7501 | `hc` CLI & socket *(community herdr-mesh wraps `herdr` CLI via MCP)* | `hc machine add` over SSH (+ Tailscale) |
| **Orca** (stablyai/orca) | Worktree-first desktop ADE | xterm.js WebGL PTY + Claude SDK + Codex app-server + ACP | `orca` CLI + `SKILL.md` (DAG/mailbox) + `orca mcp connect` *(external exposure #13079; distinct from orca-cli/orca)* | SSH, paired Remote Orca Server, Cloud VMs |
| **Paseo** (getpaseo/paseo) | Local-first multi-device daemon | Native + ACP adapter (named + 30+ catalog) + plugins | Built-in daemon MCP + optional official Skills (`/paseo-*`) | Outbound `paseo-relay` (`Noise_NK_25519_ChaChaPoly_SHA256` E2EE; legacy NaCl `box` fallback lacks replay protection) |
| **T3 Code** (pingdotgg/t3code) | Event-sourced control surface | `effect-codex-app-server` + native Claude + `effect-acp` | HTTP MCP (OAuth, cap down to Read only) + deferred `tool_search`/`tool_call` | Linked Environments (Labs beta; directional, non-transitive; workspace-anchored) + LAN/SSH/Tailscale/Relay |

### B. Cross-Machine Security Matrix

| Deployment Pattern | 1. Link & Identity | 2. AuthZ & Credentials | 3. Execution Isolation | 4. Audit & Revocation |
| :--- | :--- | :--- | :--- | :--- |
| **SSH / Tailscale PTY** *(Herdr, Rex)* | SSH keys + Tailscale | Remote host ambient credentials by default | Host OS unless containerized | PTY logs; revoke SSH key / ACL |
| **Outbound E2EE Relay** *(Paseo)* | Outbound daemon + `Noise_NK_25519_ChaChaPoly_SHA256` | Host daemon's per-provider local CLI auth | Git worktrees + host OS | Daemon logs; revoke paired client key |
| **Linked Env + Layered MCP** *(T3 Code)* | Auth RPC (LAN/SSH/Tailscale/Relay) | External HTTP MCP cap (Read only); thread mode ∩ link cap | Workspace-host anchored + worktree *(host OS process unless containerized)* | Event Log / Outbox; unlink env or revoke OAuth |
| **Restricted CLI + Proxy** *(Counterexample)* | mTLS / SSH / private VPC | External proxy holds secrets, injects short-lived tokens *(requires action & target policy to curb proxy abuse)* | Container / MicroVM, scoped mounts, no direct egress | Proxy logs; kill sandbox / bounded by token TTL |
| **Governed Remote MCP** *(OAuth 2.1)* | HTTPS Streamable HTTP | Server-side secret custody + OAuth 2.1, PKCE, RFC 8707, CIMD *(still needs action-level authz against confused deputy)* | Isolated server runtime + schema RBAC gate *(worker host still needs OS sandbox if running local shell)* | User-attributed JSON-RPC / OTel; OAuth revoke *(bounded by JWT TTL unless paired with introspection / revocation checks)* |

### C. Protocol & Spec Maturity Snapshot

| Spec / Implementation | Status (Dec 2026) | Exact Technical Details |
| :--- | :--- | :--- |
| **MCP Core 2026-07-28** | Stable | Sessionless core (removed `initialize`/`Mcp-Session-Id`); per-request metadata + optional `server/discover`; keeps Streamable HTTP & stdio. |
| **MCP SEP-2322 (MRTR)** | Final (Core) | Multi Round-Trip Requests for mid-call client input elicitation and resend. |
| **MCP SEP-2640 (Skills)** | Final SEP / Beta | `io.modelcontextprotocol/skills`: `skills/list`, `skills/get`, lazy `resources/read` (`skill://`); static SHA-256 digests (`resources: "dynamic"` omits digests). |
| **MCP SEP-2663 (Tasks)** | Final SEP / Beta | `io.modelcontextprotocol/tasks`: optional async handles (`tasks/get`, `tasks/update`, `tasks/cancel`). |
| **MCP Authorization** | Spec Stable *(OAuth 2.1 & CIMD: IETF Drafts)* | PKCE (`S256`), RFC 9728 discovery, RFC 8707 `resource` audience binding; client reg order: pre-registered → CIMD → deprecated DCR. |
| **ACP v1 / v2 / Remote `/acp`** | v1: Stable / v2: Preview / Remote RFD: Draft | v1 is local stdio NDJSON; remote `/acp` proposes HTTP/2 (POST/GET/DELETE + SSE) and WebSocket Upgrade. |
| **Codex app-server** | Production | Official listener accepts `stdio://`, `unix://`, `unix://PATH`, `ws://IP:PORT`, `off`; server auth via `--ws-auth capability-token` + `--ws-token-file`/`--ws-token-sha256`; client connects over `wss://` (via TLS proxy) with `--remote-auth-token-env`. |
| **Program Status (OSC 7501)** | Published (2026-10-06) | States: `idle`, `working`, `done`, `blocked`, `error` (plus `clear`). |

## Citation

> Ethan. (Dec 2026). How to Actually Drive Coding Agents. *Ethan's Log*. https://ethanslog-66e.pages.dev/posts/2026-12-06-how-to-actually-drive-coding-agents/

```bibtex
@article{ethan2026driveagents,
  title   = "How to Actually Drive Coding Agents",
  author  = "Ethan",
  journal = "Ethan's Log",
  year    = "2026",
  month   = "Dec",
  url     = "https://ethanslog-66e.pages.dev/posts/2026-12-06-how-to-actually-drive-coding-agents/"
}
```

## References

1. Model Context Protocol. [MCP 2026-07-28 Release](https://blog.modelcontextprotocol.io/posts/2026-07-28/), [Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports), [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), [Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices), and [Extensions Overview](https://modelcontextprotocol.io/extensions/overview).
2. MCP SEPs: [SEP-2640 Skills Extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2640-skills-extension.md), [SEP-2663 Tasks Extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2663-tasks-extension.md), and [SEP-2322 Multi Round-Trip Requests](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2322-MRTR.md).
3. IETF Authorization: [RFC 8707 Resource Indicators](https://www.rfc-editor.org/rfc/rfc8707), [OAuth 2.1 Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/), and [CIMD Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/).
4. Agent Client Protocol (ACP): [Governance](https://agentclientprotocol.com/community/governance), [v1 Transports](https://agentclientprotocol.com/protocol/v1/transports), [v1 Session Setup](https://agentclientprotocol.com/protocol/v1/session-setup), [v1 Prompt Turn](https://agentclientprotocol.com/protocol/v1/prompt-turn), [v2 Preview](https://agentclientprotocol.com/protocol/v2/overview), and [Remote Transport RFD](https://agentclientprotocol.com/rfds/streamable-http-websocket-transport).
5. Anthropic: [Code Execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp), [Tool Search Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool), and [Programmatic Tool Calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling).
6. Cloudflare: [Code Mode for MCP](https://blog.cloudflare.com/code-mode-mcp) & [Dynamic Workers Code Mode](https://developers.cloudflare.com/dynamic-workers/examples/codemode/).
7. Invariant Labs: [MCP Security Notification (Tool Poisoning)](https://invariantlabs.ai/blog/mcp-security-notification).
8. Mitchell Hashimoto / Superlogical (Rex): [OSC 7501](https://mitchellh.com/writing/program-status-osc7501), [Rex Overview](https://www.superlogical.com/rex/docs/what-is-rex), [Program Status Wire Spec](https://www.superlogical.com/rex/docs/build/program-status), and [Remote Access](https://www.superlogical.com/rex/docs/linux/remote-access).
9. Herdr: [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core), [Connecting the Machines](https://herdr.dev/blog/connecting-the-machines/), and [RMNGL/herdr-mesh](https://github.com/RMNGL/herdr-mesh).
10. OpenAI Codex: [app-server-transport](https://github.com/openai/codex/blob/main/codex-rs/app-server-transport/src/transport/mod.rs) & [app-server-client/src/remote.rs](https://github.com/openai/codex/blob/main/codex-rs/app-server-client/src/remote.rs).
11. Stably Orca (stablyai/orca): [Orchestration CLI](https://github.com/stablyai/orca/blob/main/docs/site/content/docs/cli/orchestration.mdx), [Ways to Run](https://github.com/stablyai/orca/blob/main/docs/site/content/docs/ways-to-run.mdx), [orca mcp (v1.4.294)](https://github.com/stablyai/orca/blob/v1.4.294/src/cli/specs/mcp.ts), and [Issue #13079](https://github.com/stablyai/orca/issues/13079).
12. Paseo (getpaseo/paseo): [Providers](https://paseo.sh/docs/providers), [MCP](https://paseo.sh/docs/mcp), [Skills](https://paseo.sh/docs/skills), and [Security Model](https://paseo.sh/docs/security).
13. T3 Code (pingdotgg/t3code): [Internals Overview](https://github.com/pingdotgg/t3code/blob/main/docs/internals/overview.md), [Outside Agents](https://t3.codes/docs/outside-agents), [Permission Modes](https://t3.codes/docs/permission-modes), and [Remote Access & Linked Environments](https://t3.codes/docs/remote-access#linked-environments).
