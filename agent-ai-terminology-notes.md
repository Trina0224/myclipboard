# Agent、Skill、Tool、MCP、App 與 Agent Framework：目前命名整理

**建立日期：2026-07-30**  
**用途：個人技術筆記／Agentic AI 架構名詞對照**  
**注意：產品名稱與平台術語可能持續調整；資料流、責任邊界與控制方式比名稱更重要。**

---

## 1. 為什麼需要這篇筆記

在實作 Agentic AI 時，底層架構通常沒有產品介紹聽起來那麼複雜：

1. LLM 理解使用者目標。
2. LLM 決定下一個動作。
3. 傳統程式執行明確操作。
4. 外部系統回傳結果。
5. LLM 根據新結果繼續判斷。

但目前平台使用許多位於不同抽象層的名稱，例如：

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

- LLM orchestration
- function calling
- deterministic code
- API wrapper
- OAuth
- workflow instructions
- state machine
- package metadata

---

## 2. 最基本的資料流

```text
使用者
  ↓
Agent / LLM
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

## 3. 名詞定義

### 3.1 Agent

Agent 是負責完成目標的執行主體。

典型 Agent 會：

- 理解使用者目標
- 維持必要的任務狀態
- 規劃或選擇下一步
- 呼叫 tools
- 觀察執行結果
- 根據結果修改策略
- 判斷任務是否完成

Agent 的重點不是「有程式正在執行」，而是系統存在由模型參與的判斷與控制迴圈：

```text
目標
 ↓
模型判斷
 ↓
執行動作
 ↓
觀察結果
 ↓
再次判斷
```

可以用以下問題判斷某個元件是否為 Agent：

- 它是否擁有一個要完成的目標？
- 它是否會根據結果決定下一步？
- 它是否可以在多個動作中選擇？
- 它是否維持任務狀態？
- 它是否有 LLM 參與決策？

若答案大多為否，它通常只是 tool、script、service 或 connector，而不是 Agent。

---

### 3.2 Skill

Skill 是提供給 Agent 的一組可重複使用之工作方法。

Skill 可以包含：

- instructions
- workflow
- decision rules
- examples
- reference documents
- templates
- optional scripts

例如 BMC discovery Skill 可以描述：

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

> 告訴模型遇到某類問題時，應該如何使用現有能力可靠地完成工作。

Skill 通常不負責直接實作 Gmail API、Redfish request 或 network scan。這些操作由 tools、scripts 或 connector code 完成。

Skill 是 **soft constraint**。模型即使讀到 Skill，仍可能跳步、重新解釋或偏離流程。因此，需要嚴格順序與驗證 gate 的任務，不能只依賴 Skill。

---

### 3.3 Tool

Tool 是 Agent 或模型可以呼叫的一個明確能力。

例如：

```text
scan_subnet(subnet)
probe_redfish(ip)
verify_ipmi(ip, username, password)
search_messages(query)
read_email_thread(thread_id)
```

Tool 一般具有明確的：

- 名稱
- 說明
- 輸入 schema
- 輸出格式
- 錯誤行為
- 權限與風險描述

模型根據 tool description 與 schema 決定是否呼叫，以及應提供哪些參數。

Tool 不是所有後端程式碼的總稱。`search_messages(query)` 是 tool；背後的 OAuth、pagination、rate limiting、logging 與 API client 則是 implementation 或 supporting infrastructure。

---

### 3.4 Tool definition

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

它定義：

- 能力名稱
- 使用情境
- 輸入格式
- 回傳資料

它類似傳統軟體中的 function signature 或 API contract。

---

### 3.5 Tool implementation

Tool implementation 是實際完成該操作的傳統程式碼。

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

- 接收確定參數
- 執行明確操作
- 處理錯誤
- 回傳結構化結果

這通常是 deterministic code，不應自行猜測使用者目的。

LLM 負責判斷：

```text
現在是否應該 probe Redfish？
應該 probe 哪些 IP？
收到結果後是否需要繼續？
```

Tool implementation 負責：

```text
對指定 IP 發出 Redfish request，並如實回傳結果。
```

---

### 3.6 Script 或 Utility

並不是每個 Python script 都自動成為 tool implementation。

例如 Agent 透過 shell 執行：

```bash
python scripts/discover_bmc.py --subnet 10.1.0.0/24
```

此時：

```text
shell
= Agent 可使用的 tool

discover_bmc.py
= 被 shell 執行的 script / utility
```

架構是：

```text
Agent
  ↓
Shell tool
  ↓
discover_bmc.py
```

只有當 `discover_bmc.py` 被包裝成對 Agent 明確暴露的能力，例如 `discover_bmc(subnet)`，它才可被視為該 tool 的主要 implementation。

```text
Python script
≠ 必然是 Tool

Python script 被結構化暴露給 Agent
≈ Tool implementation
```

---

### 3.7 Connector

Connector 是連接特定外部服務的一整套實作。

例如 Gmail connector 可能包含：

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

其他常見名稱包括：

- connector code
- integration code
- API adapter
- service wrapper

---

### 3.8 MCP

MCP 是 Model Context Protocol。

它提供一套標準，讓 Agent 或 LLM application 可以：

- 發現可用 tools
- 讀取 tool descriptions
- 傳送 tool arguments
- 接收 tool results
- 存取外部資料或 actions
- 配合 authentication 與權限控制

MCP 不負責決定工作流程：

```text
Skill
= 告訴 Agent 應該怎麼做

MCP
= 讓 Agent 能以標準方式呼叫外部能力
```

MCP 也不是外部 API 的替代品：

```text
Agent
  ↓ MCP
Gmail connector
  ↓ Gmail API
Gmail
```

---

### 3.9 MCP server

MCP server 是實作 MCP protocol 並向 Agent 提供 tools 的服務程式。

它通常負責：

- 列出 tools
- 提供 tool definitions
- 接收 tool calls
- 驗證參數
- 執行 tool implementation
- 處理 authentication
- 回傳結果
- 選擇性提供 server instructions 或 UI metadata

範例：

```text
BMC MCP server
├── scan_subnet
├── probe_redfish
├── query_ipmi
└── identify_vendor
```

MCP server 本身通常仍是傳統服務程式。它不一定包含 LLM，也不一定是 Agent。

---

### 3.10 App

在目前 OpenAI 產品語境中，App 表示 ChatGPT 或 Codex 與某個外部工具或資料服務之間的產品化整合。

例如：

- Gmail App
- GitHub App
- Google Drive App
- Slack App

從工程角度看，App 通常不是一個單獨、神秘的新執行元件，而是一個產品與管理層級的集合，可能包含：

```text
App
├── 名稱與圖示
├── 發布者資訊
├── OAuth configuration
├── 使用者 connection
├── 權限範圍
├── MCP server connection
├── tools
├── UI
├── synchronization capability
└── admin policy
```

因此 App 比較接近：

> 某一項外部服務整合的邏輯身分、權限邊界和產品呈現單位。

```text
Agent
= 負責理解目標、判斷與執行工作

App
= Agent 可使用的一組外部資料與操作能力
```

工程上稱為 Integration 或 Service Connector 可能更直觀；App 是產品化名稱。

---

### 3.11 Plugin

Plugin 是更上層的能力封裝、安裝或發布單位。

一個 Plugin 可能組合：

- Skills
- MCP server connections
- Apps
- templates
- supporting resources

例如：

```text
Infrastructure Debug Plugin
├── BMC Discovery Skill
├── Network Validation Skill
├── Report Generation Skill
└── BMC MCP server
    ├── scan_subnet
    ├── probe_redfish
    └── query_ipmi
```

Plugin 主要解決：

- 如何安裝
- 如何發布
- 如何管理一套相關能力
- 如何讓 ChatGPT 或 Codex 發現能力
- 如何控制權限和依賴關係

Plugin 本身不必是一個 Agent，也不必包含 LLM。

---

### 3.12 `AGENTS.md`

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

這一段在語意上是 Skill-like workflow，但在形式上仍是 repository instructions，而不是正式獨立封裝的 Skill。

```text
AGENTS.md 中的特定任務流程
≈ Skill 的雛形

抽取為獨立 SKILL.md 並提供資源
= 正式 Skill
```

---

## 4. LangChain 與 LangGraph 的位置

LangChain 和 LangGraph 不屬於前述產品命名層。它們是用來實作 Agent application 的 framework／runtime。

```text
Agent 架構概念
├── LLM
├── Skills / instructions
├── Tools
├── State
└── Decision loop

實作這套架構可以使用
├── LangChain
├── LangGraph
├── OpenAI Agents SDK
└── 自行撰寫 Python
```

### 4.1 LangChain

LangChain 是較高階的 Agent application framework，可協助組合：

- LLM
- prompts
- tools
- tool calling
- middleware
- message history
- retrieval
- agent loop

它主要替 application 處理：

```text
呼叫 LLM
→ 解析 tool call
→ 執行 tool
→ 把結果放回 context
→ 再呼叫 LLM
→ 直到完成
```

對應關係：

```text
LangChain agent
= 建立並執行 Agent loop

system prompt / middleware
= instructions 或部分 Skill 邏輯

Python functions
= tools 與 tool implementations
```

LangChain 不是必要層；不用它也可以自行實作 Agent。

### 4.2 LangGraph

LangGraph 是較低階、具狀態的 orchestration framework/runtime。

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

LangGraph 最大價值是將「請模型遵守流程」轉換成「系統結構只允許合法流程」。

```text
Skill
= soft workflow instruction

LangGraph / state machine
= hard workflow enforcement
```

### 4.3 LangChain 與 LangGraph 的關係

簡化理解：

```text
LangChain
= 快速建立一般 Agent 與 tool-calling loop

LangGraph
= 精確控制 Agent 的狀態、節點、分支、循環與恢復
```

它們可以分開使用，也可以一起使用。

---

## 5. Lost BMC 專案的舊架構與目前名稱對照

### 5.1 原始架構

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

### 5.2 當時的資料流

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

### 5.3 使用目前術語重新標註

```text
Agent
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
= 可選的標準化工具暴露層

LangChain / LangGraph
= 可選的 Agent loop 或 workflow orchestration framework

Plugin
= 可選的安裝與發布封裝
```

Lost BMC 的本質沒有因命名改變而改變：

> LLM orchestration + deterministic executors + evidence-driven iteration.

---

## 6. 東京照片建築辨識：為何 Skill 不足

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

因此，東京照片專案不應只靠 Skill。核心流程需要 state machine 或 LangGraph 強制執行。

### 建議架構

```text
LangGraph / custom state machine
= 強制順序、條件與完成 gate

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

這是 workflow enforcement，而不是 workflow instruction。

---

## 7. 哪些概念是穩定的

### Reasoning layer

```text
理解目標
規劃
選擇動作
評估證據
決定是否繼續
```

目前通常稱為 Agent 或 LLM orchestration。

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
Agent 可以呼叫哪些能力
每個能力需要哪些參數
會回傳什麼
```

目前稱為 Tool definitions。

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

目前可稱為 tool implementation、script、utility、connector code 或 service code。

### Integration layer

```text
OAuth
API client
permissions
error handling
data normalization
```

目前常稱為 Connector 或 App backend。

### Protocol layer

```text
如何讓 Agent 發現與呼叫外部能力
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

目前可能稱為 App 或 Plugin。

---

## 8. 哪些名稱最容易改變

以下名稱高度受產品策略影響：

- App
- Connector
- Plugin
- Skill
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

## 9. 建議的文件寫法

未來 Agentic AI 報告建議分成兩層。

### 第一層：穩定架構

描述實際資料流：

```text
LLM decision
→ deterministic executor
→ external system
→ structured evidence
→ LLM evaluation
```

### 第二層：目前產品術語

```text
Current terminology as of 2026-07-30:

LLM decision loop       → Agent
Reusable workflow       → Skill
Callable capability     → Tool
Execution code          → Tool implementation
External integration    → Connector / App
Standard tool protocol  → MCP
Workflow runtime        → LangGraph or equivalent
Agent framework         → LangChain / Agents SDK / custom code
Installable package     → Plugin
```

如此平台未來改名時，只需更新術語表，不必重寫整篇系統架構。

---

## 10. 一頁式對照表

| 名稱 | 實際意義 | 是否通常包含 LLM 判斷 |
|---|---|---:|
| Agent | 理解目標、規劃、呼叫工具並根據結果迭代 | 是 |
| Skill | 給 Agent 的可重複工作流程、規則與資源 | 由 Agent 解讀 |
| Tool | Agent 可呼叫的明確能力介面 | 否 |
| Tool definition | Tool 名稱、描述與輸入輸出 schema | 否 |
| Tool implementation | 實際執行 Tool 的傳統程式碼 | 通常否 |
| Script / Utility | 可被 shell 或其他程式執行的程式 | 否 |
| Connector | 連接某外部服務的整套整合程式 | 通常否 |
| MCP | Agent 與外部 tools 溝通的標準協定 | 否 |
| MCP server | 透過 MCP 提供 tools 的服務 | 通常否 |
| App | 外部服務整合的產品與權限管理單位 | 通常否 |
| Plugin | Skills、Apps、MCP connections 等能力的安裝／發布套件 | 不一定 |
| `AGENTS.md` | Repository-level Agent instructions | 由 Agent 解讀 |
| LangChain | 建立 LLM application、tools 與 Agent loop 的框架 | 框架本身否 |
| LangGraph | 管理 state、nodes、edges、分支、迴圈與恢復的 runtime | 視 node 而定 |

---

## 11. 最終心智模型

不需要記住所有產品名稱，只需記住：

```text
LLM / Agent
決定要做什麼
        ↓
Instructions / Skill
告訴它這類工作通常怎麼做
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

若使用 MCP：

```text
LLM / Agent
        ↓
MCP tool call
        ↓
MCP server
        ↓
Traditional implementation
        ↓
External system
```

若使用 LangGraph：

```text
State machine / LangGraph
        ↓
限制合法執行路徑
        ↓
Agent or deterministic node
        ↓
Tool calls
        ↓
External system
```

最核心的一句話是：

> Agent 使用 LLM 做判斷，依照 Skill 或 instructions 選擇 Tools；Tools 背後由確定性的傳統程式執行，MCP 提供標準化連接方式，而 LangGraph 類框架可在需要時強制控制流程與狀態。

---

## 12. 對 Lost BMC 專案的結論

Lost BMC 專案的核心架構並沒有因新名詞出現而失效。

原本：

```text
AGENTS.md + Python scripts + LLM iteration
```

依目前術語可以描述為：

```text
Agent
+ Skill-like repository instructions
+ deterministic scripts / tool implementations
+ evidence-driven execution loop
```

若未來加入 MCP：

```text
Agent
+ formal Skill
+ MCP-exposed tools
+ deterministic connector code
```

若未來加入 LangGraph：

```text
LangGraph-controlled workflow
+ Agent reasoning nodes
+ deterministic execution nodes
+ explicit evidence gates
```

改變的是抽象名稱、封裝形式與流程控制強度，不是系統本質。

Lost BMC 真正實作的核心一直是：

> LLM orchestration + deterministic executors + evidence-driven iteration.
