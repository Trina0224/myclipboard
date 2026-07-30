# Appendix A — Similar Concepts, Different Product Names

**建立日期：2026-07-30**  
**用途：補充不同 Agent 產品與框架的命名差異**

> The following tables are practical terminology cross-references. They do **not** claim that the listed products have identical architectures or one-to-one equivalent components.

不同產品經常用不同名稱描述相近概念，但這些名稱不一定完全等價。閱讀產品文件時，應先辨識元件的實際責任，再判斷它在該產品中使用什麼名稱。

---

## A.1 穩定概念與常見產品名稱

這張表比特定產品功能矩陣更穩定。

| Stable concept | Possible product terms | 實際責任 |
|---|---|---|
| Persistent project instructions | `AGENTS.md`, `CLAUDE.md`, system instructions, project rules, memory | 保存專案級規則、架構資訊、常用指令與限制 |
| Reusable workflow guidance | Skill, command, workflow, playbook, capability | 描述某類任務的步驟、判斷原則、範例與參考資料 |
| Callable capability | Tool, function, action, command | 提供 Agent 可呼叫的明確操作介面 |
| Tool implementation | Script, function, handler, connector code, API adapter | 執行實際操作的傳統程式碼 |
| External integration | App, connector, integration, MCP server | 連接外部資料、API、系統與權限 |
| Workflow control | Agent loop, graph, runtime, orchestrator, state machine | 管理狀態、分支、迴圈、停止條件與恢復 |
| Packaging unit | Plugin, extension, app, package, capability bundle | 安裝、發布、版本與依賴管理 |

重點：

> 同一個名稱在不同產品中可能代表不同東西；不同名稱也可能指向相近的工程責任。

---

## A.2 產品與框架的近似概念對照

| Product / Framework | Repository or Workflow Instructions | Callable Capabilities | External Integration | Orchestration |
|---|---|---|---|---|
| **Codex** | `AGENTS.md`; Agent Skills (`SKILL.md`) | Built-in tools, shell, connected tools, skills scripts | MCP supported; Apps / connectors may also be available by product surface | Managed by Codex runtime |
| **ChatGPT** | System / GPT instructions; Skills where supported | Built-in tools; App-provided actions | Apps and custom MCP-based integrations | Managed by ChatGPT runtime |
| **Claude Code** | `CLAUDE.md`; project memory; skills / commands where supported | Built-in file, shell and editing tools; MCP tools | MCP supported | Managed by Claude Code runtime |
| **OpenAI Agents SDK** | Agent `instructions`; application code | Hosted tools, local/runtime tools, function tools, agents-as-tools, MCP tools | MCP plus direct SDK integrations | `Runner` and application-defined orchestration |
| **LangChain** | System prompts, middleware, application instructions | LangChain tools and model/tool integrations | MCP or other integrations | Prebuilt agent architecture built on LangGraph |
| **LangGraph** | Node logic, graph rules, prompts inside individual nodes | Any Python/JS callable or tool used by a node | Protocol-agnostic; MCP is optional | Primary purpose: explicit stateful orchestration |
| **PydanticAI** | Agent instructions, dependencies and capabilities | Typed function tools, toolsets and native tools | MCP and direct integrations | Framework-defined Agent run loop; durable-execution integrations are optional |

### 如何閱讀這張表

1. **不是一對一映射。** 例如 `AGENTS.md` 和 `CLAUDE.md` 是 repository/project instructions，不應直接等同正式 Skill。
2. **支援 MCP 不代表內部所有 tool call 都經過 MCP。** 產品也可能使用內建 function calling、shell、hosted tools 或私有 connector protocol。
3. **LangGraph 不必包含 Agent 或 LLM。** 它可以執行 deterministic workflow，也可以混合 deterministic nodes 與 LLM nodes。
4. **Plugin 沒有產業共通定義。** OpenAI、IDE、瀏覽器與其他平台使用同一個詞時，可能代表完全不同的 package 或 extension model。
5. **產品版本會改變。** 這張表是概念導覽，不應當成永久固定的 feature matrix。

---

## A.3 幾個容易誤解的對照

### `AGENTS.md` / `CLAUDE.md` 與 Skill

```text
AGENTS.md 或 CLAUDE.md
= 專案級持久 instructions

其中某一段可重複任務流程
≈ skill-like guidance

獨立封裝、具有觸發描述、instructions、resources 與 optional scripts
= formal Skill
```

因此不要直接寫：

```text
AGENTS.md = Skill
```

較精確的說法是：

```text
AGENTS.md can contain skill-like workflow instructions,
but it is primarily a repository-level instruction file.
```

### MCP 與 Tool

```text
MCP ≠ Tool
```

MCP server 可以暴露三種主要 primitives：

```text
Tools
= 可執行能力

Resources
= 提供 context 的結構化資料或內容

Prompts
= 可重複使用的 prompt templates / interaction templates
```

MCP 是 client 與 server 之間的標準化 protocol，不是單一 tool，也不是 Agent orchestration engine。

### Agent 與 LLM

在廣義軟體與 AI 文獻中，Agent 不一定需要 LLM。Rule-based agent 也可以具有：

```text
Goal
+ State / Observation
+ Action selection policy
+ Actions
```

但在目前 Generative AI 產品語境中，Agent 通常特指具有 LLM 參與決策、規劃或 tool selection 的控制迴圈。技術文件應說明自己使用的是廣義定義還是 LLM-based Agent 定義。

### LangChain 與 LangGraph

```text
LangChain
= 提供 prebuilt agent architecture 與 model/tool integrations 的框架之一

LangGraph
= 低階、具狀態的 orchestration framework/runtime
```

LangChain 的 prebuilt agents 建立在 LangGraph 上；LangGraph 也可以不搭配 LangChain獨立使用。兩者都不是建構 Agent 的唯一選擇。

---

## A.4 建議在報告中採用的寫法

不要只寫產品名詞：

```text
The system uses Skills, Apps and Plugins.
```

改寫成實際責任：

```text
The system stores reusable workflow guidance in project instructions,
exposes deterministic operations as callable tools,
connects external services through authenticated integrations,
and uses an explicit state machine to enforce execution order and evidence gates.
```

再附註目前產品名稱：

```text
Current implementation terms:
- project instructions: AGENTS.md
- reusable workflow package: Skill
- callable operation: Tool
- external tool protocol: MCP
- workflow runtime: LangGraph
```

這樣即使產品未來重新命名，核心架構仍然成立。

---

# References

以下以官方規格、官方產品文件與官方 repository 為主。文件內容可能更新，使用時應確認當前版本。

## Model Context Protocol

1. [MCP Server Overview — Prompts, Resources and Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/index)
2. [MCP Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
3. [MCP Resources](https://modelcontextprotocol.io/specification/2025-06-18/server/resources)

## OpenAI / Codex

4. [OpenAI Agents SDK — Agents](https://openai.github.io/openai-agents-python/agents/)
5. [OpenAI Agents SDK — Tools](https://openai.github.io/openai-agents-python/tools/)
6. [OpenAI Agents SDK — Introduction](https://openai.github.io/openai-agents-python/)
7. [Codex `AGENTS.md` documentation source](https://github.com/openai/codex/blob/main/docs/agents_md.md)
8. [OpenAI Skills Catalog](https://github.com/openai/skills)
9. [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
10. [Plugins in Codex](https://help.openai.com/en/articles/20001256-plugins-in-codex/)

## Anthropic / Claude Code

11. [Claude Code — Manage memory and `CLAUDE.md`](https://docs.anthropic.com/en/docs/claude-code/memory)
12. [Claude Code CLI reference](https://docs.anthropic.com/en/docs/claude-code/cli-usage)
13. [Anthropic — Model Context Protocol](https://docs.anthropic.com/en/docs/mcp)
14. [Claude Code — Connect tools through MCP](https://docs.anthropic.com/en/docs/claude-code/mcp)

## LangChain / LangGraph

15. [LangChain Overview](https://docs.langchain.com/oss/python/langchain/overview)
16. [LangChain Agents](https://docs.langchain.com/oss/python/langchain/agents)
17. [LangGraph Overview](https://docs.langchain.com/oss/python/langgraph/overview)
18. [LangGraph Graph API — State, Nodes and Edges](https://docs.langchain.com/oss/python/langgraph/graph-api)

## PydanticAI

19. [PydanticAI — Agent](https://pydantic.dev/docs/ai/core-concepts/agent/)
20. [PydanticAI — Toolsets](https://pydantic.dev/docs/ai/tools-toolsets/toolsets/)
21. [PydanticAI — MCP Overview](https://pydantic.dev/docs/ai/mcp/overview/)
22. [PydanticAI — MCP Client](https://pydantic.dev/docs/ai/mcp/client/)

---

## Reference snapshot

```text
Reference snapshot date: 2026-07-30
```

此附錄的目的是協助辨識不同產品的名稱差異，而不是建立跨產品永久不變的一對一 mapping。
