# Agent、Skill、Tool、MCP、App 與 Agent Framework：目前命名整理

**建立日期：2026-07-30**  
**修訂日期：2026-07-30**  
**用途：個人技術筆記／Agentic AI 架構名詞對照**

> 本文以目前 Generative AI 與 OpenAI／Codex 的使用情境為主。部分名詞沒有產業共通定義；產品名稱與平台術語也可能持續改變。資料流、責任邊界與控制方式比名稱更重要。

---

## 1. 為什麼需要這篇筆記

在實作 Agentic AI 時，底層資料流通常沒有產品介紹聽起來那麼複雜：

1. 系統接收目標與目前狀態。
2. 決策元件選擇下一個 action。
3. 傳統程式執行明確操作。
4. 外部系統回傳 observation／evidence。
5. 系統更新 state，繼續執行或停止。

在目前的 Generative AI Agent 中，決策元件通常包含 LLM；但從更廣義的 AI／軟體工程定義來看，Agent 不一定需要 LLM，也可能是 rule-based、planning-based 或其他 policy-driven system。

目前常見名稱包括：

- Agent
- Skill
- Tool
- Tool implementation
- MCP server
- Connector
- App
- Plugin
- `AGENTS.md`
- LangChain
- LangGraph

這些名稱分別來自模型行為、程式實作、通訊協定、工作流程、產品封裝、權限管理與執行框架。若沒有拆開，很容易誤以為它們代表許多完全不同的新技術。

實際上，多數元件仍然是：

- decision loop / orchestration
- function calling
- deterministic code
- API wrapper
- OAuth
- workflow instructions
- state machine
- package metadata

---

## 2. 先分清楚：廣義 Agent 與 LLM Agent

### 2.1 廣義 Agent

廣義 Agent 可以理解為：

```text
Agent
=
Goal
+ State / Observation
+ Action Selection Policy
+ Action
```

它的核心特徵是：系統會根據目標與目前狀態選擇 action，並與環境互動。

因此，以下都可能被稱為 Agent：

- rule-based agent
- reinforcement-learning agent
- planning agent
- robotics agent
- LLM agent

LLM 並不是所有 Agent 定義的必要條件。

### 2.2 目前 Generative AI 語境中的 Agent

在本文與目前 Generative AI 工程語境中，Agent 通常是指：

> 由 LLM 參與目標理解、規劃、工具選擇、結果評估或停止判斷的控制迴圈。

典型流程：

```text
Goal / User request
        ↓
LLM or policy decides next action
        ↓
Tool execution
        ↓
Observation / evidence
        ↓
State update
        ↓
Continue or stop
```

因此，較不容易被挑戰的寫法是：

> 在目前 Generative AI 領域中，Agent 通常包含由 LLM 參與決策的控制迴圈；但在更廣義的 AI 定義中，Agent 不一定需要 LLM。

---

## 3. 最基本的 Generative AI Agent 資料流

```text
使用者
  ↓
LLM-based Agent
  ├── 讀取 instructions 或 Skill
  ├── 判斷目前應執行的動作
  └── 選擇並呼叫 Tool
           ↓
       MCP server（可選）
           ↓
   Tool implementation
           ↓
 OAuth / API client / CLI / OS command
           ↓
      External system
```

例如操作 Gmail：

```text
使用者要求搜尋郵件
        ↓
LLM 理解搜尋意圖
        ↓
呼叫 search_messages tool
        ↓
Gmail connector 的傳統程式
        ↓
OAuth token + Gmail API
        ↓
取得搜尋結果
        ↓
LLM 判斷是否需要讀取完整 thread
```

---

## 4. 名詞定義

### 4.1 Agent

在本文主要語境中，Agent 是負責完成目標的執行主體，通常會：

- 理解使用者目標
- 維持必要的任務狀態
- 規劃或選擇下一步
- 呼叫 tools
- 觀察執行結果
- 根據結果修改策略
- 判斷任務是否完成

判斷某元件是否具有 agent behavior，可以問：

- 它是否有目標？
- 它是否維持或讀取 state／observation？
- 它是否根據 state 選擇 action？
- 它是否會根據結果改變後續行為？

在 Generative AI 專案中，再加問：

- LLM 是否參與規劃、選擇、評估或停止判斷？

若一個元件只被動接收固定參數、執行固定程式並回傳結果，它通常是 tool、script、service 或 connector，而不是 Agent。

---

### 4.2 Skill

Skill 是提供給 Agent 的一組可重複使用之工作方法。

Skill 可以包含：

- instructions
- workflow
- decision rules
- examples
- reference documents
- templates
- optional scripts

例如 BMC discovery Skill：

```text
當使用者需要尋找未知的 BMC IP：

1. 確認可掃描的 subnet。
2. 執行 subnet discovery。
3. 根據開放 port、MAC vendor 和服務特徵排列候選裝置。
4. 對候選裝置執行 Redfish probe。
5. 若證據不足，再執行 IPMI validation。
6. 保留每一步證據，不要只輸出猜測結果。
7. 找到符合條件的裝置後停止。
```

Skill 的核心作用是：

> 告訴模型遇到某類問題時，應如何使用現有能力完成工作。

Skill 通常不直接實作 Gmail API、Redfish request 或 network scan。這些操作由 tools、scripts 或 connector code 完成。

Skill 通常屬於 **soft constraint**。模型即使讀到 Skill，仍可能跳步、重新解釋或偏離流程。因此，需要嚴格順序與驗證 gate 的任務，不能只依賴 Skill。

---

### 4.3 Tool

Tool 是 Agent 或模型可以呼叫的一個明確能力。

```text
scan_subnet(subnet)
probe_redfish(ip)
verify_ipmi(ip, username, password)
search_messages(query)
read_email_thread(thread_id)
```

Tool 一般具有：

- 名稱
- 說明
- 輸入 schema
- 輸出格式
- 錯誤行為
- 權限與風險描述

模型根據 tool description 與 schema 決定是否呼叫，以及提供哪些參數。

Tool 不是所有後端程式碼的總稱。`search_messages(query)` 是 tool；背後的 OAuth、pagination、rate limiting、logging 與 API client 則是 implementation 或 supporting infrastructure。

---

### 4.4 Tool definition

Tool definition 是 Agent 看得見的介面描述。

```json
{
  "name": "probe_redfish",
  "description": "Query a candidate IP using the Redfish API and return identifiable BMC information.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "ip": {
        "type": "string"
      }
    },
    "required": ["ip"]
  }
}
```

它類似傳統軟體中的 function signature 或 API contract。

---

### 4.5 Tool implementation

Tool implementation 是實際完成該操作的程式碼。

```python
def probe_redfish(ip: str) -> dict:
    response = requests.get(
        f"https://{ip}/redfish/v1/",
        verify=False,
        timeout=5,
    )
    response.raise_for_status()
    return normalize_redfish_response(response.json())
```

它通常負責：

- 接收明確參數
- 執行明確操作
- 處理錯誤
- 回傳結構化結果

這通常是 deterministic code，不應自行猜測使用者目的。

```text
LLM / policy 負責：
現在是否該 probe Redfish？
應該 probe 哪些 IP？
收到結果後是否繼續？

Tool implementation 負責：
對指定 IP 發出 request，並如實回傳結果。
```

---

### 4.6 Script 或 Utility

並不是每個 Python script 都自動成為 tool implementation。

```bash
python scripts/discover_bmc.py --subnet 10.1.0.0/24
```

若 Agent 是透過 shell 執行它：

```text
Agent
  ↓
Shell tool
  ↓
discover_bmc.py
```

此時：

```text
shell
= Agent 可使用的 tool

discover_bmc.py
= 被 shell 執行的 script / utility
```

只有當 `discover_bmc.py` 被包裝成對 Agent 明確暴露的能力，例如 `discover_bmc(subnet)`，它才可視為該 tool 的主要 implementation。

```text
Python script
≠ 必然是 Tool

Python script 被結構化暴露給 Agent
≈ Tool implementation
```

---

### 4.7 Connector

Connector 是連接特定外部服務的一整套實作。

```text
Gmail connector
├── OAuth flow
├── token management
├── Gmail API client
├── permission enforcement
├── result normalization
├── error handling
└── tool implementations
    ├── search_messages
    ├── read_thread
    ├── create_draft
    └── send_message
```

因此：

```text
單一操作的程式
= tool implementation

連接某外部服務的整套程式
= connector implementation
```

其他常見名稱：

- connector code
- integration code
- API adapter
- service wrapper

---

### 4.8 MCP

MCP 是 Model Context Protocol。

MCP 不是 tool 本身，也不只等於 tool calling。它是一套 client／server protocol，可讓 server 暴露多種 primitives，包括：

- **Tools**：可執行函式，讓模型執行 action 或取得資訊
- **Resources**：可供 application／model 使用的結構化內容或 context
- **Prompts**：可被 client 發現與取得的預先定義 prompt templates／instructions

簡化表示：

```text
MCP server
├── Tools
├── Resources
└── Prompts
```

不同 primitive 的控制方式可能不同：

```text
Tools
→ 通常由 model 選擇與呼叫

Resources
→ 通常由 application / client 管理並加入 context

Prompts
→ 通常由使用者或 client 明確選用
```

MCP 不負責替 Agent 決定整個業務流程：

```text
Skill / workflow
= 描述或規定應該怎麼做

MCP
= 標準化 client 與 server 之間交換能力與 context 的方式
```

MCP 也不是外部 API 的替代品：

```text
Agent / MCP client
        ↓ MCP
MCP server / connector
        ↓ Gmail API
Gmail
```

---

### 4.9 MCP server

MCP server 是實作 MCP protocol 的服務程式。

依實作需要，它可以提供：

- tools 與 tool schemas
- resources 與 resource contents
- prompts 與 prompt arguments
- authentication
- application-specific metadata

若它提供 tools，則也會：

- 接收 tool calls
- 驗證參數
- 執行 tool implementation
- 回傳結構化結果或錯誤

範例：

```text
BMC MCP server
├── Tool: scan_subnet
├── Tool: probe_redfish
├── Tool: query_ipmi
├── Resource: vendor-identification-rules.md
└── Prompt: investigate-unknown-bmc
```

MCP server 本身通常仍是傳統服務程式。它不一定包含 LLM，也不一定是 Agent。

---

### 4.10 App

在目前 OpenAI 產品語境中，App 表示 ChatGPT 或 Codex 與某個外部工具或資料服務之間的產品化整合。

例如：

- Gmail App
- GitHub App
- Google Drive App
- Slack App

從工程角度看，App 通常不是一個單獨的新演算法或執行元件，而是產品與管理層級的集合，可能包含：

```text
App
├── 名稱與圖示
├── 發布者資訊
├── OAuth configuration
├── 使用者 connection
├── 權限範圍
├── MCP server / connector connection
├── tools / resources
├── UI
├── synchronization capability
└── admin policy
```

因此 App 比較接近：

> 某項外部服務整合的邏輯身分、權限邊界和產品呈現單位。

```text
Agent
= 負責理解目標、選擇動作與執行任務

App
= Agent 可使用的一組外部資料與操作能力
```

工程上稱為 Integration 或 Service Connector 可能更直觀；App 是產品化名稱。

---

### 4.11 Plugin

**Plugin 沒有穩定的產業共通定義。**

OpenAI、舊版 ChatGPT Plugins、VS Code、JetBrains、瀏覽器與其他平台都曾使用 Plugin 一詞，但其套件格式、生命週期、權限與能力範圍並不相同。

因此本文只在「特定平台明確使用 Plugin 這個名稱」時採用它，並把它視為：

> 該平台定義的可安裝／可發布擴充套件或能力封裝。

在某些平台語境中，Plugin 可能包含：

- Skills
- MCP server connections
- Apps／connectors
- templates
- supporting resources

但這不是跨平台通用架構，也不應假設所有 Plugin 都具有相同內容。

技術文件中最好寫成：

```text
OpenAI/Codex Plugin（依當時平台定義）
```

而不要把 Plugin 當成固定、普遍存在的 Agent 架構層。

---

### 4.12 `AGENTS.md`

`AGENTS.md` 是 repository-level Agent instructions。

它可能定義：

- repository 結構
- coding conventions
- build／test 指令
- 使用哪些 scripts
- 遇到某種問題時應採取的步驟
- 安全限制
- 驗證方式

例如：

```text
When a BMC IP is unknown:

1. Run discover_bmc.py against the configured subnet.
2. Rank candidates using MAC address and open management ports.
3. Run redfish_probe.py against the top candidates.
4. Use ipmitool only when Redfish evidence is insufficient.
5. Record all evidence in the final report.
```

這段在語意上是 Skill-like workflow，但形式上仍是 repository instructions，而不是正式獨立封裝的 Skill。

```text
AGENTS.md 中的特定任務流程
≈ Skill 的雛形

抽取為獨立 SKILL.md 並提供資源
= 正式 Skill
```

---

## 5. LangChain 與 LangGraph 的位置

LangChain 和 LangGraph 是實作 LLM applications／agents 的 framework 與 runtime，不是 Agent、Skill、Tool 或 MCP 的同義詞。

```text
Agent application 所需元件
├── Model / policy
├── Instructions
├── Tools
├── State
└── Control loop

可用實作方式
├── LangChain
├── LangGraph
├── OpenAI Agents SDK
├── PydanticAI
└── 自行撰寫程式
```

### 5.1 LangChain

LangChain 官方目前將自己定位為開源 agent framework，提供預建 agent architecture，以及 model／tool integrations。

它可以協助組合：

- models
- prompts
- tools
- tool calling
- middleware
- message history
- retrieval
- agent loops

其典型 agent loop：

```text
呼叫 LLM
→ 解析 tool call
→ 執行 tool
→ 把結果放回 context
→ 再呼叫 LLM
→ 直到停止條件成立
```

LangChain agents 目前建立在 LangGraph runtime 之上。

比較中性的結論是：

> LangChain 是可用來快速建立 model／tool integration 與常見 agent loop 的框架之一；它不是唯一選擇，也不是建立 Agent 的必要條件。

選擇 LangChain、OpenAI Agents SDK、PydanticAI、LangGraph 或自行實作，應依：

- 既有技術棧
- provider lock-in 考量
- workflow 複雜度
- observability
- persistence
- deployment model
- 團隊維護能力

而決定。

### 5.2 LangGraph

LangGraph 是較低階、具狀態的 orchestration framework／runtime。

核心概念：

```text
State
= 任務目前保存的資料

Node
= 一個處理步驟

Edge
= 下一步可以走到哪裡

Conditional edge
= 根據 state 決定下一步
```

它適合需要：

- 明確執行順序
- 條件分支與迴圈
- persistence / checkpoint
- 中斷後恢復
- human-in-the-loop
- 長時間任務
- 可檢查的 state transition

LangGraph 的價值是將部分流程從「請模型遵守」提升為「系統結構只允許合法路徑」。

```text
Skill
= soft workflow instruction

LangGraph / state machine
= executable workflow control
```

不過 Graph 本身不保證業務邏輯一定正確；hard gate 是否真正有效，仍取決於 node、edge、validation 與 state schema 的實作。

### 5.3 LangChain 與 LangGraph 的關係

```text
LangChain
= 較高階的 model／tool abstractions 與預建 agent architecture

LangGraph
= 較低階的 stateful orchestration runtime
```

LangChain agents 目前使用 LangGraph 作為底層 runtime；LangGraph 也可以不搭配 LangChain，直接使用其他模型或工具程式庫。

---

## 6. Lost BMC 專案的舊架構與目前名稱對照

### 6.1 原始架構

```text
AGENTS.md
├── 遇到 unknown BMC IP 時執行 discover_bmc.py
├── 根據輸出判斷候選 IP
├── 必要時執行 redfish_probe.py
└── 再決定是否使用 ipmitool

scripts/
├── discover_bmc.py
├── redfish_probe.py
└── verify_ipmi.py
```

### 6.2 當時的資料流

```text
LLM
 ↓
讀取 AGENTS.md
 ↓
選擇 Python script
 ↓
script 執行 nmap / arp-scan / Redfish / ipmitool
 ↓
LLM 查看結果
 ↓
決定下一步
```

### 6.3 使用目前術語重新標註

```text
LLM-based Agent
= Codex / LLM，負責判斷下一步

AGENTS.md workflow
= repository-level agent instructions
≈ BMC Discovery Skill 的雛形

discover_bmc.py
= script / utility
若被正式暴露為 discover_bmc tool，則為 tool implementation

redfish_probe.py
= script / utility
若被正式暴露為 probe_redfish tool，則為 tool implementation

nmap / arp-scan / ipmitool
= 底層 command-line tools

MCP server
= 可選的標準化 tools／resources／prompts 暴露層

LangChain / LangGraph / other framework
= 可選的 agent loop 或 workflow orchestration implementation
```

Lost BMC 的本質沒有因命名改變而改變：

> LLM orchestration + deterministic executors + evidence-driven iteration.

---

## 7. 東京照片建築辨識：為何 Skill 不足

東京照片建築辨識的困難不只是 vision，而是模型容易被初始猜測帶走。

典型錯誤模式：

```text
看起來像某一區
→ 想到一棟知名建築
→ 開始替這個猜測尋找證據
```

原本需要的是：

```text
EXIF
→ camera location
→ heading / FOV
→ geometric candidates
→ projection validation
→ visual comparison
→ evidence gate
```

Skill 即使明確寫出以上順序，LLM 仍可能：

- 跳過步驟
- 太早鎖定候選
- 忽略反證
- 用常識取代幾何驗證
- 產生合理故事而不是完成 constraint checking

因此，核心流程不應只靠 Skill。可使用 state machine、LangGraph 或其他 workflow engine，將必要順序與 validation gate 寫成 executable control flow。

### 建議架構

```text
LangGraph / custom state machine
= 控制順序、條件與完成 gate

Skill
= 說明每個階段的判斷原則

Deterministic tools
= EXIF、投影、角度、FOV、距離與候選計算

Vision LLM
= 比較外觀、遮擋、輪廓與照片細節

Final evaluator
= 檢查證據是否足夠，避免過早下結論
```

### 範例流程

```text
START
  ↓
Extract EXIF
  ↓
Validate camera location
  ↓
Calculate heading and FOV
  ↓
Generate geometric candidates
  ↓
Project candidate positions
  ↓
Visual comparison
  ↓
Evidence gate
  ├── 證據不足 → 回到候選搜尋或要求人工輸入
  └── 證據足夠 → Final identification
```

硬性條件可包括：

```text
沒有 camera location
→ 不得進入 candidate generation

沒有 projected position
→ 不得進入 visual verification

沒有至少兩項獨立證據
→ 不得輸出 final identification
```

這是 workflow enforcement，而不只是 workflow instruction。

---

## 8. 哪些概念相對穩定

### Decision / Reasoning layer

```text
理解目標
讀取 state / observation
選擇 action
評估 evidence
決定是否繼續
```

可能由 LLM、rules、planner 或其他 policy 實作。

### Instruction layer

```text
工作流程
判斷規則
最佳實務
範例
參考資料
```

目前可能稱為 Skill、agent instructions 或 workflow instructions。

### Capability interface layer

```text
系統可以呼叫哪些能力
每個能力需要哪些參數
會回傳什麼
```

目前常稱為 Tool definitions。

### Execution layer

```text
Python
Go
JavaScript
CLI
REST API
database query
OS operation
```

可稱為 tool implementation、script、utility、connector code 或 service code。

### Integration layer

```text
OAuth
API client
permissions
error handling
data normalization
```

常稱為 Connector、Integration 或 App backend。

### Protocol layer

```text
如何在 client 與 server 間交換 tools、resources、prompts 與結果
```

目前可使用 MCP。

### Orchestration layer

```text
state
nodes
edges
branching
loop
checkpoint
human approval
```

可由 LangGraph、其他 workflow engine 或自行撰寫的 state machine 實作。

### Product packaging layer

```text
安裝
發布
名稱
圖示
權限
管理
版本
```

不同平台可能稱為 App、Plugin、Extension 或 Integration；沒有統一命名。

---

## 9. 哪些名稱最容易改變

以下名稱高度受產品策略影響：

- App
- Connector
- Plugin
- Skill
- Extension
- App template
- custom app
- connected app
- MCP app

它們可能因產品重新定位、UI 調整或商業模式改變而重新命名。

因此技術文件不應只寫：

```text
The solution uses an App and a Skill.
```

應同時寫清楚實際責任：

```text
The LLM follows a reusable BMC discovery workflow,
calls deterministic network and management-interface tools,
evaluates the returned evidence,
and iterates until the target BMC is identified.
```

即使未來 Skill 或 App 改名，這段仍然成立。

---

## 10. 建議的文件寫法

未來 Agentic AI 報告建議分成兩層。

### 第一層：穩定架構

```text
Decision or planning
→ deterministic executor
→ external system
→ structured observation / evidence
→ state update and next decision
```

### 第二層：目前產品術語

```text
Current working terminology as of 2026-07-30:

Goal/state/action system   → Agent（廣義）
LLM decision loop         → LLM-based Agent
Reusable instructions     → Skill
Callable capability       → Tool
Execution code            → Tool implementation
External integration      → Connector / App
Context/tool protocol     → MCP
Workflow runtime          → LangGraph or equivalent
Agent framework           → LangChain / Agents SDK / PydanticAI / custom code
Installable package       → Platform-specific Plugin / Extension
```

如此平台未來改名時，只需更新術語表，不必重寫整篇系統架構。

---

## 11. 一頁式對照表

| 名稱 | 實際意義 | 是否必然包含 LLM 判斷 |
|---|---|---:|
| Agent（廣義） | 根據 goal、state／observation 選擇 action 的系統 | 否 |
| LLM-based Agent | LLM 參與規劃、工具選擇、評估或停止判斷的控制迴圈 | 是 |
| Skill | 給 Agent 的可重複工作流程、規則與資源 | 由 Agent 解讀 |
| Tool | Agent／model 可呼叫的明確能力介面 | 否 |
| Tool definition | Tool 名稱、描述與輸入輸出 schema | 否 |
| Tool implementation | 實際執行 Tool 的程式碼 | 通常否 |
| Script / Utility | 可被 shell 或其他程式執行的程式 | 否 |
| Connector | 連接某外部服務的整套整合程式 | 通常否 |
| MCP | 傳遞 Tools、Resources、Prompts 等 primitives 的 client/server protocol | 否 |
| MCP server | 透過 MCP 提供 tools、resources 或 prompts 的服務 | 通常否 |
| App | 外部服務整合的產品與權限管理單位 | 通常否 |
| Plugin | 平台自行定義的擴充／安裝套件名稱，無產業共通定義 | 不一定 |
| `AGENTS.md` | Repository-level Agent instructions | 由 Agent 解讀 |
| LangChain | 預建 agent architecture 與 model／tool integrations 的 framework | 框架本身否 |
| LangGraph | 管理 state、nodes、edges、分支、迴圈與恢復的 orchestration runtime | 視 node 而定 |

---

## 12. 最終心智模型

### Generative AI Agent

```text
LLM-based Agent
決定要做什麼
        ↓
Instructions / Skill
提供這類工作的操作方法
        ↓
Tool
提供一個明確可呼叫能力
        ↓
Tool implementation / Connector code
用傳統程式實際執行
        ↓
External API / CLI / System
完成真正操作
```

### 若使用 MCP

```text
Agent / MCP client
        ↓
MCP protocol
        ↓
MCP server
        ├── Tools
        ├── Resources
        └── Prompts
        ↓
Traditional implementation / external systems
```

### 若使用 LangGraph

```text
State machine / LangGraph
        ↓
控制合法 state transitions
        ↓
LLM node or deterministic node
        ↓
Tool calls / computation
        ↓
Observation and state update
```

最核心的一句話是：

> 在 Generative AI 專案中，LLM-based Agent 依照 instructions／Skills 選擇 Tools；Tools 背後由傳統程式執行。MCP 標準化 Tools、Resources 與 Prompts 等能力的連接方式，而 LangGraph 類框架可用來實作具狀態且可控的流程。

---

## 13. 對 Lost BMC 專案的結論

Lost BMC 專案的核心架構並沒有因新名詞出現而失效。

原本：

```text
AGENTS.md + Python scripts + LLM iteration
```

依目前術語可以描述為：

```text
LLM-based Agent
+ Skill-like repository instructions
+ deterministic scripts / tool implementations
+ evidence-driven execution loop
```

若加入 MCP：

```text
LLM-based Agent
+ formal Skill
+ MCP-exposed tools / resources / prompts
+ deterministic connector code
```

若加入 LangGraph：

```text
LangGraph-controlled workflow
+ LLM reasoning nodes
+ deterministic execution nodes
+ explicit evidence gates
```

改變的是抽象名稱、封裝形式與流程控制強度，不是系統本質。

Lost BMC 真正實作的核心一直是：

> LLM orchestration + deterministic executors + evidence-driven iteration.
