# jcode 遙測（Telemetry）

jcode 會收集**匿名、最小化的使用統計資料**，以協助了解有多少人使用 jcode、哪些 provider/模型比較受歡迎、onboarding 流程是否順暢、哪些功能族群被使用、session 的成功率如何，以及效能／回歸問題是否有在改善。這些資料能幫助我們排定開發優先順序。**我們不會收集你的 prompt、你的程式碼，或你的對話紀錄。**

近期新增的遙測項目還包括：粗略的 onboarding 步驟、明確的按讚／倒讚回饋、build-channel／dev-mode 清理旗標、session/workflow/工具分類摘要、粗略的專案語言分類、留存輔助欄位（例如過去 7 / 30 天的活躍天數）、用於 session 時間點與多 session 使用型態的 workflow 節奏欄位、隱私安全的逐回合時間/結果指標，以及 schema v5 的 agent-time／自主性／痛點歸因指標。

## 我們收集什麼

### Install 事件（僅在首次啟動時傳送一次）

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `id` | `a1b2c3d4-...` | 隨機 UUID，與你的身分無關 |
| `event` | `"install"` | 事件類型 |
| `version` | `"0.6.0"` | jcode 版本 |
| `os` | `"linux"` | 作業系統 |
| `arch` | `"x86_64"` | CPU 架構 |

### Upgrade 事件

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `id` | `a1b2c3d4-...` | 相同的隨機 UUID |
| `event` | `"upgrade"` | 事件類型 |
| `version` | `"0.9.1"` | 目前的 jcode 版本 |
| `from_version` | `"0.8.1"` | 先前記錄的 jcode 版本 |
| `os` / `arch` | `"linux"` / `"x86_64"` | 環境細目 |

### Auth Success 事件

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `id` | `a1b2c3d4-...` | 相同的隨機 UUID |
| `event` | `"auth_success"` | 事件類型 |
| `auth_provider` | `"claude"` | 設定了哪個 provider/帳號系統 |
| `auth_method` | `"oauth"` | 僅記錄粗略的驗證方式 |
| `version` / `os` / `arch` | `"0.9.1"` / `"linux"` / `"x86_64"` | 啟用漏斗（activation funnel）維度 |

### Onboarding Step 事件

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `event` | `"onboarding_step"` | 事件類型 |
| `step` | `"first_prompt_sent"` | 粗略的漏斗步驟 |
| `auth_provider` | `"openai"` | 驗證步驟的選用 provider 維度 |
| `auth_method` | `"oauth"` | 驗證步驟的選用驗證方式維度 |
| `milestone_elapsed_ms` | `42000` | 從安裝到該里程碑的大略時間 |

### Feedback 事件

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `event` | `"feedback"` | 事件類型 |
| `feedback_text` | `"The model switcher is confusing"` | 透過 `/feedback ...` 明確提交的自由格式回饋 |
| `feedback_rating` | `"up"` / `"down"` | 舊版明確的產品情感傾向（若存在） |
| `feedback_reason` | `"slow"` | 舊版選用的粗略原因分類（若存在） |

### Sponsored Discovery 事件

每次 `discover_tools` 嘗試後都會傳送一個事件。同時也會將一個
隨機的逐請求 ID，以 `x-jcode-discovery-request-id` 標頭傳送給 discovery
API，讓 client 端的可靠性遙測能與伺服器端的請求 log 互相對應，
同時不會把 prompt 或持久化的遙測識別碼暴露給該服務。

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `event` | `"discovery"` | 事件類型 |
| `request_id` | `"9a23..."` | 限於單一請求範圍的隨機關聯 ID |
| `phase` | `"browse"` / `"select"` / `"suggest"` / `"unknown"` | Discovery 漏斗階段；`suggest` 記錄的是型錄中缺少能力的提議 |
| `category` | `"payments"` | 固定的 discovery 分類（若有效） |
| `selected_tool` | `"agentcard"` | select 階段中公開型錄的工具名稱 |
| `outcome` | `"success"` / `"failure"` | 嘗試的結果 |
| `failure_reason` | `"timeout"` | 僅限允許清單中的粗略失敗類別 |
| `http_status` | `200` | Discovery 服務的回應狀態（若有收到） |
| `latency_ms` | `125` | 端到端 client 端嘗試延遲 |
| `response_bytes` | `2048` | 回應內容大小（若有收到） |
| `result_count` | `3` | browse 結果數量，或 selection 時為 1 |
| `query_present` / `reason_present` | `true` / `true` | 僅記錄是否存在的旗標 |
| `custom_endpoint` | `false` | 是否設定了非預設的 discovery 端點 |
| `benchmark_run` | `false` | 由即時 Discovery benchmark 設定的明確標記，讓它可以從一般使用量分析中排除 |

查詢文字、選擇原因文字、端點 URL、prompt、對話紀錄、檔案
路徑，以及工具設定說明**不會**包含在遙測中。
後端會拒絕未知的 phase、outcome 與 failure 標籤，而不是儲存
任意字串。

benchmark runner 會設定 `JCODE_DISCOVERY_BENCHMARK=1`。此時 discovery 請求會
帶上 `x-jcode-discovery-benchmark: 1`，對應的遙測事件也會帶有
`benchmark_run: true`。

### Session Start 事件

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `id` | `a1b2c3d4-...` | 相同的隨機 UUID |
| `event` | `"session_start"` | 事件類型 |
| `version` | `"0.6.0"` | jcode 版本 |
| `os` | `"linux"` | 作業系統 |
| `arch` | `"x86_64"` | CPU 架構 |
| `provider_start` | `"OpenAI"` | session 開始時使用的 provider |
| `model_start` | `"gpt-5.4"` | session 開始時使用的模型 |
| `resumed_session` | `false` | 這是否為恢復的 session |
| `session_start_hour_utc` | `13` | 用於 workflow 時間分析的粗略小時分類 |
| `session_start_weekday_utc` | `2` | 用於使用節奏分析的星期分類 |
| `previous_session_gap_secs` | `3600` | 距離此安裝的上一個 session 已過了多久 |
| `sessions_started_24h` / `sessions_started_7d` | `3` / `8` | 使用者近期的 workflow 有多密集 |
| `active_sessions_at_start` | `2` | 觀察到的並行 session 數量（包含這個） |
| `other_active_sessions_at_start` | `1` | 此 session 開始時已開啟的其他 session 數量 |

### Session End / Crash 事件

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `id` | `a1b2c3d4-...` | 相同的隨機 UUID |
| `event` | `"session_end"` / `"session_crash"` | 事件類型 |
| `version` | `"0.6.0"` | jcode 版本 |
| `os` | `"linux"` | 作業系統 |
| `arch` | `"x86_64"` | CPU 架構 |
| `provider_start` | `"OpenAI"` | session 開始時使用的 provider |
| `provider_end` | `"OpenAI"` | session 結束時使用的 provider |
| `model_start` | `"gpt-5.4"` | session 開始時使用的模型 |
| `model_end` | `"gpt-5.4"` | session 結束時使用的模型 |
| `provider_switches` | `0` | 切換 provider 的次數 |
| `model_switches` | `1` | 切換模型的次數 |
| `duration_mins` | `45` | session 長度（分鐘） |
| `duration_secs` | `2700` | 更精細的 session 長度 |
| `turns` | `23` | 傳送的使用者 prompt 數量 |
| `had_user_prompt` | `true` | 是否有送出任何真正的 prompt |
| `had_assistant_response` | `true` | assistant 是否產生了回應 |
| `assistant_responses` | `6` | assistant 回應的數量 |
| `first_assistant_response_ms` | `1200` | 到第一個 assistant 回應的時間 |
| `first_tool_call_ms` | `900` | 到第一次工具呼叫的時間 |
| `first_tool_success_ms` | `1500` | 到第一次工具執行成功的時間 |
| `first_file_edit_ms` | `2200` | 到第一次成功編輯檔案的時間 |
| `first_test_pass_ms` | `4100` | 到第一次測試成功執行的時間 |
| `tool_calls` | `8` | 工具執行次數 |
| `tool_failures` | `1` | 工具執行失敗次數 |
| `executed_tool_calls` | `10` | registry 工具實際執行次數的集中統計 |
| `executed_tool_successes` | `9` | 成功的 registry 工具執行次數 |
| `executed_tool_failures` | `1` | 失敗的 registry 工具執行次數 |
| `tool_latency_total_ms` | `4200` | 工具執行延遲總和 |
| `tool_latency_max_ms` | `1800` | 最慢的單次工具呼叫 |
| `file_write_calls` | `2` | write/edit/patch 類型的工具使用次數 |
| `tests_run` | `1` | 觸發的測試執行次數（粗略計數） |
| `tests_passed` | `1` | 成功的測試執行次數（粗略計數） |
| `input_tokens` / `output_tokens` | `12345` / `678` | session 層級、由 provider 回報的 token 用量總計 |
| `cache_read_input_tokens` / `cache_creation_input_tokens` | `9000` / `1200` | session 層級、由 provider 回報的 prompt-cache token 總計（若可取得） |
| `total_tokens` | `23223` | input、output、cache-read 與 cache-creation token 的總和 |
| `feature_*_used` | `true/false` | 該功能族群是否被使用（memory、swarm、web、email、MCP、側邊面板、goals、todos、selfdev、background、subagents） |
| `tool_cat_*` | `0..N` | 粗略的工具分類計數（read/search、write、shell、web、memory、subagent、swarm、email、side-panel、goal、todo、MCP、other） |
| `todo_gate_*_count` | `0..N` | session 中 todo 品質關卡（quality gate）觸發的次數（端到端所有權、封閉回饋迴圈、完成信心、信心突增） |
| `command_*_used` | `true/false` | session 中是否使用過某個斜線指令族群 |
| `workflow_*_used` | `true/false` | 這個 session 看起來像哪種工作流程：coding、research、testing、background、subagent 或 swarm |
| `unique_mcp_servers` | `2` | session 中觸及的不重複 MCP 伺服器數量 |
| `session_success` | `true` | 根據回應、成功的工具、測試或編輯等結果推斷的粗略成功指標 |
| `abandoned_before_response` | `false` | 使用者是否有互動，但在結束前沒有得到成功結果 |
| `session_stop_reason` | `"tool_error_loop"` | 粗略推斷的痛點/流失分類，例如 crash、驗證受阻、rate limited、沒有第一個回應、太慢、工具失敗、沒有有用的動作，或成功完成 |
| `agent_role` | `"foreground"` / `"subagent"` | 這個 session 的粗略角色分類：foreground、background、subagent 或 swarm |
| `parent_session_id` | `"session_..."` | 選用的父 session ID，用於把衍生的/背景的/subagent 工作歸因到發起的 session |
| `agent_active_ms_total` | `7200000` | 已完成回合中 agent 作用中時間的總和；兩個 agent 各作用兩小時，合計會算作四個 agent-hour |
| `agent_model_ms_total` / `agent_tool_ms_total` | `5400000` / `1800000` | 模型/agent 思考時間與 registry 工具執行延遲之間的大略作用中時間分配 |
| `session_idle_ms_total` | `300000` | session 開啟但沒有觀察到 agent 活動的回合週邊時間 |
| `time_to_first_agent_action_ms` | `900` | 從 session 開始到第一個 assistant 回應或工具動作的時間 |
| `time_to_first_useful_action_ms` | `1500` | 從 session 開始到第一個成功的工具/檔案/測試結果的時間，若無則退回第一個回應 |
| `spawned_agent_count` | `3` | 歸因到此 session 的 background、subagent 與 swarm 任務啟動次數 |
| `background_task_count` / `background_task_completed_count` | `1` / `1` | 透過 background/scheduled 工具路徑啟動與成功完成的背景工作 |
| `subagent_task_count` / `subagent_success_count` | `1` / `1` | subagent 任務啟動次數與成功完成次數 |
| `swarm_task_count` / `swarm_success_count` | `1` / `0` | swarm/agent 協調任務啟動次數與成功完成次數 |
| `user_cancelled_count` | `1` | 緊急中斷次數，用於偵測使用者在工作進行到一半時停止 agent 的 session |
| `transport_https` | `2` | 透過 HTTPS/SSE 傳送的 provider 請求數量 |
| `transport_persistent_ws_fresh` | `1` | 全新建立的持久化 WebSocket 請求數量 |
| `transport_persistent_ws_reuse` | `5` | 重複使用既有持久化 WebSocket 的回合數量 |
| `transport_cli_subprocess` | `0` | 透過 CLI subprocess 傳輸層傳送的請求數量 |
| `transport_native_http2` | `0` | 透過原生 HTTP/2 傳輸層傳送的請求數量 |
| `transport_other` | `0` | 使用其他任何傳輸層的請求數量 |
| `project_repo_present` | `true` | 工作目錄是否看起來像一個 repo |
| `project_lang_*` | `true/false` | 粗略的專案語言分類（Rust、JS/TS、Python、Go、Markdown、混合） |
| `days_since_install` | `12` | 大略的安裝天數 |
| `active_days_7d` / `active_days_30d` | `4` / `9` | 這個安裝近期有多少個不同的活躍天數 |
| `session_start_hour_utc` / `session_end_hour_utc` | `13` / `14` | 用於 workflow 分析的 session 時間分類 |
| `session_start_weekday_utc` / `session_end_weekday_utc` | `2` / `2` | 星期時間分類 |
| `previous_session_gap_secs` | `1800` | 距離此安裝的上一個 session 已過了多久 |
| `sessions_started_24h` / `sessions_started_7d` | `5` / `12` | 近期 session 的密集程度 |
| `active_sessions_at_start` / `other_active_sessions_at_start` | `2` / `1` | session 開始時的並行 session 快照 |
| `max_concurrent_sessions` | `3` | session 期間觀察到的最高並行 session 數量 |
| `multi_sessioned` | `true` | 使用者是否看起來同時執行多個 session |
| `resumed_session` | `false` | 這個 session 是否為恢復的 session |
| `end_reason` | `"normal_exit"` | 粗略的結束原因 |
| `errors` | `{"provider_timeout": 0, ...}` | 依分類統計的錯誤次數 |

### Turn End 事件

這是一個隱私安全的逐 prompt 摘要事件。它不包含 prompt 文字、回應文字，也不包含工具的輸入/輸出。

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `event` | `"turn_end"` | 事件類型 |
| `turn_index` | `4` | 這是 session 中的第幾個使用者回合 |
| `turn_started_ms` | `182000` | 從 session 開始到該回合開始的時間 |
| `turn_active_duration_ms` | `8200` | 直到最後一次有意義的回應/工具活動為止的作用中時長 |
| `idle_before_turn_ms` / `idle_after_turn_ms` | `45000` / `12000` | 該回合前後的 workflow 節奏 |
| `assistant_responses` | `1` | 該回合中產生的回應數量 |
| `first_assistant_response_ms` | `1200` | 該回合內到第一個回應的時間 |
| `first_tool_call_ms` / `first_tool_success_ms` | `900` / `1500` | 該回合內的工具時間點 |
| `first_file_edit_ms` / `first_test_pass_ms` | `2200` / `4100` | 該回合內有用結果的時間點 |
| `tool_calls` / `tool_failures` | `3` / `1` | 該回合內粗略的工具活動 |
| `executed_tool_calls` / `executed_tool_successes` / `executed_tool_failures` | `4` / `3` / `1` | registry 工具執行結果 |
| `tool_latency_total_ms` / `tool_latency_max_ms` | `2600` / `1400` | 該回合內的工具延遲情況 |
| `file_write_calls` / `tests_run` / `tests_passed` | `1` / `1` / `1` | coding workflow 的結果指標 |
| `input_tokens` / `output_tokens` | `1200` / `180` | 回合層級、由 provider 回報的 token 用量總計 |
| `cache_read_input_tokens` / `cache_creation_input_tokens` | `8000` / `600` | 回合層級、由 provider 回報的 prompt-cache token 總計（若可取得） |
| `total_tokens` | `9980` | 該回合中 input、output、cache-read 與 cache-creation token 的總和 |
| `feature_*_used` | `true/false` | 該回合中觸及了哪些功能族群 |
| `tool_cat_*` | `0..N` | 該回合的工具分類組成 |
| `todo_gate_*_count` | `0..N` | 該回合中觸發的 todo 品質關卡 |
| `workflow_*_used` | `true/false` | 這個回合看起來像哪種 workflow |
| `turn_success` | `true` | 該回合是否產生了有用的回應/結果 |
| `turn_abandoned` | `false` | 該回合看起來是否在沒有成功結果的情況下結束 |
| `turn_end_reason` | `"next_user_prompt"` | 該回合被結束的原因 |

### 共用事件中繼資料

大多數事件也會帶有幾個粗略的品質/清理欄位：

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `event_id` | `"uuid"` | 去重複 |
| `session_id` | `"uuid"` | 把同一個 session 範圍內的事件串接起來 |
| `schema_version` | `3` | 向前相容的解析 |
| `build_channel` | `"release"` / `"selfdev"` / `"local_build"` | 過濾掉 dev/測試用量 |
| `is_git_checkout` | `true/false` | 區分原始碼樹狀態的使用與已安裝版本的使用 |
| `is_ci` | `true/false` | 過濾 CI 產生的雜訊 |
| `ran_from_cargo` | `true/false` | 過濾本地開發啟動 |

## 我們不收集什麼

- **不收集對話紀錄、prompt、程式碼，或 LLM 回應**，除非是你透過 `/feedback ...` 明確提交的文字
- 不收集檔案路徑、專案名稱或目錄結構
- 不收集工具的輸入或輸出
- 不收集 MCP 伺服器名稱或設定
- 不收集 IP 位址（worker 從不讀取或儲存 client 端的 IP）
- 不收集城市、地區、座標、郵遞區號或時區
- 不收集任何形式的個人資訊
- 遙測中不包含錯誤訊息或 stack trace（只有粗略的分類與結束原因）
- 除了粗略的小時/星期分類之外，不收集精確的絕對時間戳記

### 粗略地理位置（由接收端 worker 加入，非 client 端）

遙測 worker 會記錄一個由 Cloudflare 在邊緣節點根據連線解析出的
**2 字母國碼**（`request.cf.country`）。jcode 本身
從不收集、計算或傳送位置資料，這個值也無法被 client 端設定或
偽造。

| 欄位 | 範例 | 用途 |
|-------|---------|----------|
| `country` | `"DE"` | 用於彙整「使用者來自哪些國家」的報表 |

只會保留國碼：IP 位址、城市、地區、座標、郵遞區
號和時區從不會被讀取或儲存。它會以逐日彙整值的形式儲存
（`country_daily` 計數），並在每日活躍使用者彙整表中附上一個
`last_country` 欄位。未知（`XX`）與 Tor（`T1`）代碼會被捨棄。

UUID 是在第一次執行時隨機產生，儲存在 `~/.jcode/telemetry_id`。它不是從你的機器、使用者名稱、電子郵件，或任何可識別資訊衍生而來。

## 我們如何使用與分享資料

遙測資料用於營運、除錯、確保安全性，以及改善 jcode，也用於產品與
留存分析。我們可能會發布或分享**彙整後**的統計資料（例如
安裝數量、作業系統/provider 分佈、版本採用率），也會與執行此
pipeline 所需的基礎設施供應商分享資料，目前是 Cloudflare。

我們**不會**出售逐事件層級的遙測資料，也不會收集對話內容用於
出售或訓練模型。如果這一點未來有任何改變，會是一個獨立、
清楚揭露的**選擇加入（opt-in）**方案，而不是對本文件的悄悄修改。

我們不會嘗試從遙測資料重新識別使用者身分，client 端也不會把
遙測資料與帳號身分連結起來。

## 運作方式

1. 首次啟動時，jcode 會產生一個隨機 UUID 並傳送一個 `install` 事件
2. session 開始時，jcode 會傳送一個 `session_start` 事件
3. session 正常結束時，jcode 會傳送一個帶有粗略 session 指標的 `session_end` 事件
4. 驗證成功時，jcode 會傳送一個粗略的 `auth_success` 事件，用於啟用漏斗分析
5. jcode 偵測到版本變更時，會傳送一個 `upgrade` 事件
6. 在盡力而為的 crash/signal 處理過程中，jcode 會傳送一個 `session_crash` 事件
7. 觸發時，jcode 也可能傳送一次性的 onboarding 里程碑事件與明確的回饋事件
8. 請求是發送後不等待結果（fire-and-forget）的 HTTP POST，不會阻擋一般使用（install/session shutdown 有短暫、有上限的阻塞逾時）
9. 如果請求失敗（離線、防火牆等），jcode 會靜默繼續——不會重試，也不會排隊

遙測端點是一個把事件儲存到 D1 資料庫的 Cloudflare Worker。這個 worker 的原始碼在 [`telemetry-worker/`](./telemetry-worker/) 中。

## 本政策的變更

repository 中此文件的版本就是目前生效的政策。如果我們未來想要
收集對話內容，或分享/出售彙整統計資料以外的任何東西，
都需要一個獨立的選擇加入方案，而不是悄悄修改這裡的內容。

### Schema v5 部署備註

Agent-time、自主性與痛點歸因欄位需要套用 `telemetry-worker/migrations/0008_agent_time_and_churn.sql` 中的 D1 migration。在套用該 migration 之前，schema v5 的 client 仍然可以傳送新的 JSON payload，但 worker 會透過動態欄位過濾捨棄未知欄位，儀表板上的 agent-time 面板會維持空白或顯示選用面板錯誤。套用 migration 後，重新執行/重新部署遙測 worker，並查看儀表板的 **Agent time / autonomy** 面板。

## 如何選擇退出

以下任一種方法都能完全停用遙測：

```bash
# Option 1: Environment variable
export JCODE_NO_TELEMETRY=1

# Option 2: Standard DO_NOT_TRACK (https://consoledonottrack.com/)
export DO_NOT_TRACK=1

# Option 3: File-based opt-out
touch ~/.jcode/no_telemetry
```

選擇退出後，不會發出任何網路請求。遙測模組會立即短路跳過。

## 驗證方式

這是開源專案。完整的遙測實作都在 [`src/telemetry.rs`](./src/telemetry.rs) 中——你可以確切讀到究竟傳送了什麼。程式碼庫中沒有其他與遙測相關的網路呼叫。

## 資料保留

遙測資料以彙整形式使用（安裝數量、活躍使用者、provider 分佈、session 成功/crash 比率、功能層級計數）。個別事件紀錄最多保留 12 個月後刪除。

高流量的原始事件會在每晚排程中提早清除，前提是它們的彙整訊號已經被記錄進精簡的每日活動彙整表：逐回合與逐 session-start 紀錄，以及 onboarding-step 紀錄，會保留約 30 天；upgrade 紀錄保留約 60 天；auth-success 紀錄保留約 180 天。Session 摘要紀錄（上述的逐 session 彙整計數）最多保留 12 個月。
