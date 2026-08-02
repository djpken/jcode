<div align="center">

# jcode

[![Latest Release](https://badgen.net/github/release/1jehuang/jcode?icon=github)](https://github.com/1jehuang/jcode/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-blue?style=flat-square)](https://github.com/1jehuang/jcode/releases)
[![Last Commit](https://badgen.net/github/last-commit/1jehuang/jcode/master?icon=github)](https://github.com/1jehuang/jcode/commits/master)
[![GitHub Stars](https://badgen.net/github/stars/1jehuang/jcode?icon=github)](https://github.com/1jehuang/jcode/stargazers)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/nBe9vGyK9a)

最省記憶體的 harness <br>
最聰明的 harness

<a href="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-memory-demo.mp4">
  <img src="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-memory-demo.webp" alt="jcode memory demonstration" width="800">
</a>

<br>

[官網](https://jcode.sh) · [文件](https://jcode.sh/docs) · [效能測試](https://jcode.sh/bench) · [功能特色](#features) · [安裝](#installation) · [快速上手](#quick-start) · [延伸閱讀](#further-reading) · [貢獻指南](CONTRIBUTING.md)

</div>

---

<div align="center">

## 安裝

</div>

```bash
# macOS & Linux
curl -fsSL https://jcode.sh/install | bash
```

```powershell
# Windows 11 (PowerShell 5.1+)
irm https://jcode.sh/install.ps1 | iex
```

需要 Homebrew、原始碼編譯、provider 設定，或想請 agent 幫你設定？
[跳到詳細安裝說明](#detailed-installation)。

---


<div align="center">

## 效能與資源使用效率

</div>

jcode 的設計目標是盡可能兼顧效能與資源使用效率。每一項指標都被最佳化到極致，這對於擴展多 session 工作流程非常重要。以下我們取樣幾項指標來展示差異：記憶體使用量與啟動速度。

### 記憶體使用量比較

<div align="center">

<table>
  <tr>
    <td valign="top" align="center" width="50%">
      <strong>1 個作用中 session</strong>
      <table>
        <thead>
          <tr>
            <th>工具</th>
            <th>PSS</th>
            <th>對比</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>jcode (local embedding off)</strong></td>
            <td align="right"><strong>27.8 MB</strong></td>
            <td align="right">基準</td>
          </tr>
          <tr>
            <td><strong>jcode</strong></td>
            <td align="right"><strong>167.1 MB</strong></td>
            <td align="right"><strong>多 6.0 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>pi</strong></td>
            <td align="right"><strong>144.4 MB</strong></td>
            <td align="right"><strong>多 5.2 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Codex CLI</strong></td>
            <td align="right"><strong>140.0 MB</strong></td>
            <td align="right"><strong>多 5.0 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>OpenCode</strong></td>
            <td align="right"><strong>371.5 MB</strong></td>
            <td align="right"><strong>多 13.4 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>GitHub Copilot CLI</strong></td>
            <td align="right"><strong>333.3 MB</strong></td>
            <td align="right"><strong>多 12.0 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Cursor Agent</strong></td>
            <td align="right"><strong>214.9 MB</strong></td>
            <td align="right"><strong>多 7.7 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Claude Code</strong></td>
            <td align="right"><strong>386.6 MB</strong></td>
            <td align="right"><strong>多 13.9 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Antigravity CLI</strong></td>
            <td align="right"><strong>243.7 MB</strong></td>
            <td align="right"><strong>多 8.8 倍記憶體</strong></td>
          </tr>
        </tbody>
      </table>
    </td>
    <td width="24"></td>
    <td valign="top" align="center" width="50%">
      <strong>10 個作用中 session</strong>
      <table>
        <thead>
          <tr>
            <th>工具</th>
            <th>PSS</th>
            <th>對比</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>jcode (local embedding off)</strong></td>
            <td align="right"><strong>117.0 MB</strong></td>
            <td align="right">基準</td>
          </tr>
          <tr>
            <td><strong>jcode</strong></td>
            <td align="right"><strong>260.8 MB</strong></td>
            <td align="right"><strong>多 2.2 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>pi</strong></td>
            <td align="right"><strong>833.0 MB</strong></td>
            <td align="right"><strong>多 7.1 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Codex CLI</strong></td>
            <td align="right"><strong>334.8 MB</strong></td>
            <td align="right"><strong>多 2.9 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>OpenCode</strong></td>
            <td align="right"><strong>3237.2 MB</strong></td>
            <td align="right"><strong>多 27.7 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>GitHub Copilot CLI</strong></td>
            <td align="right"><strong>1756.5 MB</strong></td>
            <td align="right"><strong>多 15.0 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Cursor Agent</strong></td>
            <td align="right"><strong>1632.4 MB</strong></td>
            <td align="right"><strong>多 14.0 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Claude Code</strong></td>
            <td align="right"><strong>2300.6 MB</strong></td>
            <td align="right"><strong>多 19.7 倍記憶體</strong></td>
          </tr>
          <tr>
            <td><strong>Antigravity CLI</strong></td>
            <td align="right"><strong>1021.2 MB</strong></td>
            <td align="right"><strong>多 8.7 倍記憶體</strong></td>
          </tr>
        </tbody>
      </table>
    </td>
  </tr>
</table>

</div>

### 首幀顯示時間

<div align="center">

| 工具 | 首幀顯示時間 | 範圍 | 對比 |
|---|---:|---:|---:|
| **jcode** | **14.0 ms** | 10.1–19.3 ms | 基準 |
| **Antigravity CLI** | **383.5 ms** | 363.1–415.4 ms | **慢 27.4 倍** |
| **pi** | **590.7 ms** | 369.6–934.8 ms | **慢 42.2 倍** |
| **Codex CLI** | **882.8 ms** | 742.3–1640.9 ms | **慢 63.1 倍** |
| **OpenCode** | **1035.9 ms** | 922.5–1104.4 ms | **慢 74.0 倍** |
| **GitHub Copilot CLI** | **1518.6 ms** | 1357.4–1826.8 ms | **慢 108.5 倍** |
| **Cursor Agent** | **1949.7 ms** | 1711.0–2104.8 ms | **慢 139.3 倍** |
| **Claude Code** | **3436.9 ms** | 2032.7–8927.2 ms | **慢 245.5 倍** |

</div>

在這台 Linux 機器上，經過 10 次互動式 PTY 啟動測得。

### 首次可輸入時間
（指從輸入探測文字到畫面渲染顯示所花的時間；Antigravity 因為登入畫面會抑制探測文字回顯，所以改用它內部的 input-ready log marker。）
<div align="center">

| 工具 | 首次可輸入時間 | 範圍 | 對比 |
|---|---:|---:|---:|
| **jcode** | **48.7 ms** | 30.3–62.7 ms | 基準 |
| **Antigravity CLI** | **383.7 ms** | 363.4–415.7 ms | **慢 7.9 倍** |
| **pi** | **596.4 ms** | 373.9–955.2 ms | **慢 12.2 倍** |
| **Codex CLI** | **905.8 ms** | 760.1–1675.7 ms | **慢 18.6 倍** |
| **OpenCode** | **1047.9 ms** | 931.1–1116.9 ms | **慢 21.5 倍** |
| **GitHub Copilot CLI** | **1583.4 ms** | 1422.8–1880.0 ms | **慢 32.5 倍** |
| **Cursor Agent** | **1978.7 ms** | 1727.3–2130.0 ms | **慢 40.6 倍** |
| **Claude Code** | **3512.8 ms** | 2137.4–9002.0 ms | **慢 72.2 倍** |

</div>

在這台 Linux 機器上，經過 10 次互動式 PTY 啟動測得。此次測試中 Antigravity CLI 處於未登入狀態；其登入畫面正常渲染，並發出內部的 `CLI ready for user input` marker，但沒有回顯輸入的探測文字。

### 額外 client / 記憶體擴展性

<div align="center">

| 工具 | 每新增一個 session 的額外 PSS | 對比 |
|---|---:|---:|
| **jcode (local embedding off)** | **約 9.9 MB** | 基準 |
| **jcode** | **約 10.4 MB** | **多 1.1 倍記憶體** |
| **pi** | **約 76.5 MB** | **多 7.7 倍記憶體** |
| **Codex CLI** | **約 21.6 MB** | **多 2.2 倍記憶體** |
| **OpenCode** | **約 318.4 MB** | **多 32.2 倍記憶體** |
| **GitHub Copilot CLI** | **約 158.1 MB** | **多 16.0 倍記憶體** |
| **Cursor Agent** | **約 157.5 MB** | **多 15.9 倍記憶體** |
| **Claude Code** | **約 212.7 MB** | **多 21.5 倍記憶體** |
| **Antigravity CLI** | **約 86.4 MB** | **多 8.7 倍記憶體** |

</div>
此次修正後的記憶體重測所使用的版本：

- `jcode v0.9.1888-dev (be386f2)`
- `pi 0.62.0`
- `codex-cli 0.120.0`
- `opencode 1.0.203`
- 1-session 重測用 `GitHub Copilot CLI 1.0.24`，10-session 重測用 `GitHub Copilot CLI 1.0.27`
- `Cursor Agent 2026.04.08-a41fba1`
- `Claude Code 2.1.86 (Claude Code)`
- `Antigravity CLI 1.0.0`

<div align="center">

  <a href="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-performance-demo.mp4">
    <img src="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-performance-demo.webp" alt="jcode performance demonstration" width="900">
  </a>

  <p><em>jcode 效能展示</em></p>

</div>


---

## 記憶體（Agent memory）

Jcode 會將每個回合／回應嵌入為語意向量。每個回合都會查詢記憶圖，透過餘弦相似度檢查有效率地找出相關的記憶條目。命中的嵌入結果會被餵入對話中，或者可選擇使用記憶 sideagent 來驗證這些記憶是否相關，並在注入對話前做更多資訊檢索工作。這造就了一個類似人類的記憶系統，讓 agent 能夠自動回想與對話相關的資訊，而不需要主動呼叫記憶工具，也不會浪費大量 token。

要讓記憶能被檢索到，它們也必須先被萃取並儲存。每隔一段時間（語意飄移、距離上次萃取已過 K 個回合、session 結束等情況），記憶會透過記憶 sideagent 被萃取出來，放入記憶圖中。

Harness 也提供明確的記憶工具，讓 agent 可以主動搜尋或儲存記憶，而不必依賴被動的背景程序。Harness 也提供 session 搜尋功能，可對先前的 session 做傳統 RAG。

記憶會透過 ambient mode 每隔一段時間自動整併。這個過程會重新整理記憶、檢查過時與衝突內容等等。

<div align="center">

  <a href="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-memory-demo.mp4">
    <img src="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-memory-demo.webp" alt="jcode memory demonstration" width="900">
  </a>

  <p><em>jcode 記憶功能展示</em></p>

</div>

<!-- Memory demo media is hosted in the readme-assets release. -->

---

## UI：側邊面板、圖表、資訊小工具、渲染、捲動、對齊

側邊面板是用來放置輔助資訊的地方。告訴你的 jcode agent 把檔案載入側邊面板，就能即時看到更新，或是叫 agent 直接寫入側邊面板，或把它當作 diff viewer 使用。側邊面板（以及聊天視窗）都能夠內嵌渲染 mermaid 圖表。
<img width="2877" height="1762" alt="image" src="https://github.com/user-attachments/assets/6c7bec81-ef3f-434d-8a7b-d55f8a54e5cf" />

為了達成這件事，我開發了一套新的 mermaid 渲染函式庫，渲染圖表的速度快了 1800 倍。它不依賴瀏覽器或 Typescript。詳見 https://github.com/1jehuang/mermaid-rs-renderer

為了在不佔用畫面上原本用來顯示回應的空間的前提下，讓你看到重要資訊，我開發了資訊小工具（info widgets）。資訊小工具只會佔用畫面上的負空間來顯示資訊，如果沒有內容需要顯示，就會自動讓開。

Jcode 的渲染速度可以超過每秒一千幀。你的螢幕不會有這麼高的更新率讓你看見，但這代表你不會遇到惱人的閃爍問題。

jcode 客製化的 scrollback 實作讓它能做到比原生 scrollback 更多的事。不過，終端機層級的限制讓我無法在客製化 scrollback 上實現平滑、局部行捲動。為了解決這個問題，我自己開發了一套終端機。Handterm（https://github.com/1jehuang/handterm）實作了原生的捲動 API，而且效能相當好。這仍在開發中。一般終端機的捲動功能目前仍運作良好。

Jcode 預設為靠左對齊。你可以用 `Alt+C` 快捷鍵、`/alignment` 指令，或在設定檔中切換為置中模式。

若要在 TUI 與 CLI 輸出中全域停用 emoji，請在 `~/.jcode/config.toml` 的 `[display]` 底下設定 `emoji = false`，或以 `JCODE_NO_EMOJI=1` 啟動。jcode 會將 emoji 替換為精簡的 ASCII 標記，同時保留其他 Unicode 文字。

---

## Swarm

在同一個 repo 中啟動兩個以上的 agent，它們會自動由伺服器管理，達成原生協作。當 agent A 修改了 agent B 讀取過的檔案（也就是程式碼在 agent B 腳下發生變動）時，伺服器會通知 agent B。agent B 可以判斷這個變動是否相關而選擇忽略，或是檢查 diff 來確認沒有衝突。每個 agent 都具備訊息傳遞能力，可以只私訊單一 agent、廣播給伺服器上所有其他 agent，或只廣播給在同一個 repo 中工作的 agent。這讓你可以在同一個 repo 中啟動多個 session，並讓所有衝突自動被解決。

<div align="center">

  <a href="https://github.com/1jehuang/jcode/releases/download/readme-assets/swarm-demo.mp4">
    <img src="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-swarm-demonstration.webp" alt="jcode swarm demonstration" width="900">
  </a>

  <p><em>jcode swarm 功能展示</em></p>

</div>

Agent 也能夠自主地啟動屬於自己的 swarm。它們擁有一個 swarm 工具，可以啟動自己的隊友來並行完成任務。這麼做會讓主 agent 變成協調者，被啟動的 agent 則成為工作者。agent 群組、它們的訊息頻道、完成狀態等等，全部都會被自動管理。這可以在無頭（headless）或有頭（headed）模式下進行。

---

## OAuth 與 Provider

jcode 支援以訂閱為後盾的 OAuth 流程，以及多種 provider 整合，讓你可以使用已經付費訂閱的模型，並在需要時仍能改用直接的 API provider。

### 支援的內建登入流程

- **Claude**（`jcode login --provider claude`）
- **OpenAI / ChatGPT / Codex**（`jcode login --provider openai`）
- **Google Gemini**（`jcode login --provider gemini`）
- **GitHub Copilot**（`jcode login --provider copilot`）
- **Azure OpenAI**（`jcode login --provider azure`）
- **Alibaba Cloud Coding Plan**（`jcode login --provider alibaba-coding-plan`）
- **Fireworks**（`jcode login --provider fireworks`）
- **MiniMax**（`jcode login --provider minimax`）
- **LM Studio**（`jcode login --provider lmstudio`）
- **Ollama**（`jcode login --provider ollama`）
- **自訂 OpenAI 相容端點**（`jcode login --provider openai-compatible`）

對於自訂的 OpenAI 相容端點，jcode 現在會提示輸入 API base，並支援不需要 API key 的本地 localhost 伺服器。

### 用設定檔設定自架端點與 MCP

如果你偏好透過編輯檔案而非登入 UI 來設定，jcode 同時支援自訂 OpenAI 相容端點設定檔和 MCP 設定檔。

#### OpenAI 相容 provider

許多託管服務都採用標準的 OpenAI `/v1/chat/completions` API。jcode 透過一個共用的 OpenAI 相容 provider 與它們溝通，因此你幾乎可以直接使用任何這類端點，不需要等待專屬整合。

有兩種設定方式：

- **內建的具名 profile** —— jcode 為幾個熱門的 OpenAI 相容服務提供現成的 profile。用 id 登入，jcode 會自動幫你填入 base URL 與 key 的環境變數：

  ```bash
  jcode login --provider <profile-id>
  # for example:
  jcode login --provider openrouter
  jcode login --provider deepseek
  jcode login --provider opencode      # OpenCode Zen
  jcode login --provider moonshotai
  ```

  內建的 OpenAI 相容 profile id 包含：`openrouter`、`deepseek`、`zai`、`kimi`、`moonshotai`、`opencode`（OpenCode Zen）、`opencode-go`、`302ai`、`baseten`、`cortecs`、`huggingface`、`nebius`、`scaleway`、`stackit`、以及 `firmware`。每個 profile 只會設定端點與 key 變數；模型仍需你自己用 `/model`（或 `--model`）選擇。不帶 provider 執行 `jcode login` 可以看到互動式清單。

- **其他任意端點** —— 用 `jcode login --provider openai-compatible` 或下方說明的可腳本化指令 `jcode provider add`，指向任意 OpenAI 相容 API（不論是託管的還是本地的）。

這些端點常用的環境變數覆寫選項：

- `JCODE_STREAM_IDLE_TIMEOUT_SECS` —— 提高基礎串流閒置逾時（預設 180 秒），適用於會先安靜思考一陣子才輸出 token 的慢速推理模型。高推理強度會自動放大此數值（high 2 倍、xhigh 3 倍、max 4 倍）。也可以在 `config.toml` 中以 `[provider] stream_idle_timeout_secs` 設定。
- 在 `[[providers.<name>.models]]` 條目中設定每個模型的 `context_window`（別名 `context_limit`）—— 當端點沒有可用的 `/v1/models` 回應時，用這個設定 context window，避免 jcode 退回到通用的 200k 預設值。
- `extra_body` —— 為需要非標準欄位的後端，在每個 chat/completions 請求本文中注入非標準的頂層欄位。詳見下方的 [額外的請求本文欄位](#extra-request-body-fields-extra_body)。

關於自架架設、本地執行環境，以及確切的設定檔格式，請見下方說明。

#### 自架 OpenAI 相容端點（含 vLLM）

對於 agent 與腳本，建議的做法是使用一鍵式的 provider profile 指令。它會把具名 profile 寫入 `~/.jcode/config.toml`，需要時會把密鑰儲存在 jcode 私有的應用程式設定目錄中，並印出確切的執行／驗證指令：

```bash
# Secret-safe setup for a hosted OpenAI-compatible API.
printf '%s' "$MY_API_KEY" | jcode provider add my-api \
  --base-url https://llm.example.com/v1 \
  --model my-model-id \
  --api-key-stdin \
  --set-default \
  --json

# Smoke test the profile.
jcode --provider-profile my-api auth-test --prompt 'Reply exactly JCODE_PROVIDER_SETUP_OK'

# Use it directly.
jcode --provider-profile my-api run 'hello'
```

對於不需要驗證的本地伺服器：

```bash
jcode provider add local-vllm \
  --base-url http://localhost:8000/v1 \
  --model Qwen/Qwen3-Coder-30B-A3B-Instruct \
  --no-api-key \
  --set-default
```

針對常見的桌面／本地執行環境，jcode 提供內建的本地 profile：

```bash
# Ollama: start the local server and install a model first.
ollama pull llama3.2
jcode login --provider ollama
jcode --provider ollama --model llama3.2 run 'hello'

# LM Studio: start the Local Server, load a chat model, then use the exact
# model identifier shown by LM Studio or by curl http://localhost:1234/v1/models.
jcode login --provider lmstudio
jcode --provider lmstudio --model '<model-id>' run 'hello'
```

Ollama 和 LM Studio 都會提供 OpenAI 相容的 `/v1/models` 與 `/v1/chat/completions` 端點。jcode 對這些支援視覺能力的本地模型使用串流 chat completions、function/tool calling，以及 OpenAI 風格的圖片內容。如果本地伺服器需要 token，可以在 `jcode login` 過程中輸入，或用 `--api-key-stdin` 建立一個具名 profile。

實用旗標：

- `--api-key-env NAME`：參照既有的環境變數，而不是儲存 key。
- `--api-key-stdin`：讀取並儲存 key，不留在 shell history 中。
- `--context-window TOKENS`：持久化模型的 context window，供模型選擇與路由使用。
- `--overwrite`：覆寫同名的既有 profile。
- `--model-catalog`：除了已設定的模型之外，也使用端點的 `/models` 回應。

產生的 profile 也可以在 `~/.jcode/config.toml` 中手動編輯：

```toml
[provider]
default_provider = "my-api"
default_model = "my-model-id"

[providers.my-api]
type = "openai-compatible"
base_url = "https://llm.example.com/v1"
api_key_env = "JCODE_PROVIDER_MY_API_API_KEY"
env_file = "provider-my-api.env"
default_model = "my-model-id"

[[providers.my-api.models]]
id = "my-model-id"
context_window = 128000
```

##### 額外的請求本文欄位（`extra_body`）

有些 OpenAI 相容後端需要非標準的頂層請求欄位。舉例來說，NVIDIA NIM DeepSeek-V4 推理模型（`deepseek-ai/deepseek-v4-flash`、`deepseek-ai/deepseek-v4-pro`）只有在請求中包含 `chat_template_kwargs` 時才會啟用思考功能；沒有它，這些模型會在沒有推理過程的情況下直接回覆（某些部署甚至會卡住）。jcode 提供兩種方式讓你注入任意頂層欄位。

1. 針對具名 profile，在 `config.toml` 中透過 `extra_body`（一個會被逐字合併進 JSON body 的 TOML 表）設定：

   ```toml
   [providers.my-nim]
   type = "openai-compatible"
   base_url = "https://integrate.api.nvidia.com/v1"
   api_key_env = "NVIDIA_API_KEY"
   default_model = "deepseek-ai/deepseek-v4-flash"

   [providers.my-nim.extra_body.chat_template_kwargs]
   thinking = true
   reasoning_effort = "high"
   ```

2. 對於內建 profile（例如 `nvidia-nim`）或任意端點，可以透過 `JCODE_OPENAI_EXTRA_BODY` 環境變數（一個 JSON 物件字串）設定。它可以放在該 provider 的 env 檔案中（`~/.config/jcode/nvidia-nim.env`），和 API key 放在一起：

   ```bash
   JCODE_OPENAI_EXTRA_BODY={"chat_template_kwargs":{"thinking":true,"reasoning_effort":"high"}}
   ```

`extra_body` 中的欄位會最後被合併，並覆寫任何同名的 jcode 產生欄位（`JCODE_OPENAI_EXTRA_BODY` 在鍵值衝突時會勝過設定檔中的 `extra_body`）。無效的值只會被記錄並忽略，不會導致請求失敗。

自訂的 OpenAI 相容 provider 會從環境變數，或是 jcode 應用程式設定目錄中的 env 檔案讀取覆寫值。在 Linux 上這通常是 `~/.config/jcode/`，所以預設檔案通常是：

```text
~/.config/jcode/openai-compatible.env
```

本地或區網 vLLM 伺服器的範例：

```bash
JCODE_OPENAI_COMPAT_API_BASE=http://192.168.1.50:8000/v1
JCODE_OPENAI_COMPAT_DEFAULT_MODEL=Qwen/Qwen3-Coder-30B-A3B-Instruct
# Optional if your server expects auth
OPENAI_COMPAT_API_KEY=your-token-here
```

備註：

- `jcode login --provider openai-compatible` 可以幫你建立或更新這個檔案。
- `localhost` 和私有區網 IP 可以使用純 `http://`。公開的遠端 HTTP 仍會被拒絕。
- HTTPS 端點一如往常正常運作。

#### MCP 設定檔

MCP 設定與 `config.toml` 是分開的。

主要設定檔：

- `~/.jcode/mcp.json` 用於全域 MCP 伺服器
- `.jcode/mcp.json` 用於專案本地的 MCP 伺服器

Claude Code 相容性：

- `~/.claude.json`（Claude Code 的使用者設定）：頂層的 `mcpServers`，以及目前目錄下 `projects.<abs_path>.mcpServers` 底下的逐專案伺服器
- repo 根目錄下的 `.mcp.json`（Claude Code 的專案設定）
- `.claude/mcp.json`（舊版備援）

標準的 `mcpServers` 鍵和 jcode 歷史上使用的 `servers` 鍵都會被接受。jcode 目前只支援 stdio（基於指令）的伺服器；HTTP/SSE 條目（`"type": "http"`/`"sse"`）會被辨識並跳過，並記錄一行 log。

MCP 設定範例：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "/path/to/mcp-server",
      "args": ["--root", "/workspace"],
      "env": {},
      "shared": true
    }
  }
}
```

首次執行時，如果 `~/.jcode/mcp.json` 尚不存在，jcode 也會嘗試從 `~/.claude.json`（若沒有則退回舊版的 `~/.claude/mcp.json`）以及 `~/.codex/config.toml` 匯入 MCP 伺服器。

對於無頭或 SSH session，OAuth 類型的 provider 支援 `jcode login --provider <provider> --no-browser`（別名：`--headless`），讓 jcode 印出驗證 URL/QR code，並改用手動貼上代碼或回呼網址，而不是嘗試啟動本地瀏覽器。

若要更方便腳本化的遠端流程，`claude`、`openai`、`gemini` 和 `antigravity` 也支援兩步驟模式：

```bash
# Step 1: print a resumable auth URL
jcode login --provider openai --print-auth-url --json

# Step 2: complete later with the callback URL or auth code
jcode login --provider openai --callback-url 'http://localhost:1455/auth/callback?...'
jcode login --provider gemini --auth-code '...'
```

其他可腳本化的情境：

```bash
# Copilot device flow: print URL + user code, then complete later
jcode login --provider copilot --print-auth-url --json
jcode login --provider copilot --complete

# Gmail/Google OAuth after credentials are already configured
jcode login --provider google --print-auth-url --google-access-tier readonly
jcode login --provider google --callback-url 'http://127.0.0.1:8456?...'
```

待處理的可腳本化登入狀態會儲存在 `~/.jcode/pending-login/` 底下，會自動過期，且過期的條目會在新的可腳本化登入開始或恢復時被清除。

對於內建的 OpenAI 登入流程，jcode 預設會在
`http://localhost:1455/auth/callback` 開啟一個本地回呼。

<img width="2877" height="1762" alt="Screenshot from 2026-04-02 14-28-51" src="https://github.com/user-attachments/assets/530684c0-9d12-4363-aa0e-1b39a0d4e1be" />
上圖是 provider 登入的第一個畫面

### 支援的 provider

- **原生／第一方風格的 provider：** `claude`、`openai`、`copilot`、`gemini`、`azure`、`alibaba-coding-plan`
- **聚合／相容性 provider：** `openrouter`、`openai-compatible`
- **其他 provider 整合：** `opencode`、`opencode-go`、`zai` / `kimi`、`302ai`、`baseten`、`cortecs`、`deepseek`、`firmware`、`huggingface`、`moonshotai`、`nebius`、`scaleway`、`stackit`、`groq`、`mistral`、`perplexity`、`togetherai`、`deepinfra`、`fireworks`、`minimax`、`xai`、`lmstudio`、`ollama`、`chutes`、`cerebras`、`cursor`、`antigravity`、`google`

Jcode 也支援方便的多帳號切換。第一個 ChatGPT Pro 訂閱的用量用完了？用 /account 快速切換到第二個帳號。

---

## 客製化／自我開發

Jcode 正在打造一種全新形式的客製化能力。這種客製化不會被外掛或擴充功能所能做到的事情侷限住。告訴你的 jcode agent 進入 self dev 模式，它就會開始修改自己的原始碼。Jcode 經過最佳化，能夠對自己進行迭代開發。有一套完整的自我開發基礎設施，讓它能夠編輯、建置、測試自己的原始碼，接著重新載入自己的執行檔，並在你（可能有很多個）的 session 中全自動地繼續工作。

建議使用最先進的模型來做這件事。jcode 的程式碼庫並不簡單，較弱的模型可能會做出細微但會破壞功能的變更。GPT 5.5 或最新可用的最先進模型效果良好。

<!-- Add self-dev demo thumbnail/video and fuller writeup here. -->

---

## 其他

魔鬼藏在細節裡。jcode 實作了許多沒有文件記錄的最佳化與貼心設計。舉幾個例子：

Anthropic 的 Claude 快取在 5 分鐘後就會失效。如果你在這 5 分鐘之後才啟動 Claude，就會發生快取未命中，可能讓你花費大量 token。UI 會在快取失效時提醒你，並在發生非預期的快取未命中時通知你。

jcode 附有設定 Firefox Agent Bridge 的說明。請你的 agent 幫你設定好之後，你就能在 jcode 中使用瀏覽器自動化功能。

Agent grep 是我為 jcode agent 開發的 grep 工具。它會在 grep 的回傳結果中加入檔案結構資訊（也就是函式清單、它們的位置等等），讓 agent 不用真的讀取整個檔案，就能推斷出更多檔案內容資訊。它也實作了一個 harness 層級的整合，會根據 agent 已經看過的內容，自適應地截斷回傳結果。這能大幅節省 context 用量。

輸入預設會與正在工作中的 agent 交錯進行。它會在不破壞 KV cache 的前提下，盡快安全地送出輸入。改用 shift enter 送出，則會改用佇列送出，並等到 agent 完全結束該回合之後才送出。

可以從不同的 harness 恢復 session。Claude code 掛掉了？從 jcode 恢復該 session，接續之前的進度繼續工作。Session 恢復功能支援 codex、claude code、opencode 和 pi。

<img width="2877" height="1762" alt="Screenshot from 2026-04-11 16-28-52" src="https://github.com/user-attachments/assets/c2b383cf-2531-4217-85ae-6a863354dc97" />
codex session 的 /Resume 畫面截圖


並非所有的 skill 都會在啟動時載入。對話內容會被嵌入為語意向量，當有嵌入結果與記憶內容相似命中時，就會自動注入相對應的 skill。Agent 也有一個 skill 工具，讓你可以隨時手動啟用某個 skill。你也可以透過斜線指令來啟用。

---

## iOS 應用程式／原生 OpenClaw

jcode 的原生 iOS 應用程式版本即將推出。這將讓你能透過 Tailscale，從手機上操作你個人電腦環境中的 jcode。這個 iOS 應用程式也會內建類似 Openclaw 的功能。

---

## 其他規劃中的功能

Agent 不喜歡在有未提交變更的髒 git 狀態下進行 commit。git 顯然不是為多 agent 工作流程設計的，而 git worktree 也不是一個好的解法。基於這點，我認為這是一個讓新的、類似 git 的基礎元件誕生的機會。

建置速度改善：在我的機器上，一次啟用快取的增量 debug cargo build 大約需要 1 分鐘。目標是縮短到 5–20 秒。重構與 crate 邊界的調整應該能達成這個目標。

<!-- Add iOS / native OpenClaw preview and fuller writeup here. -->

---

<div align="center">

## 快速上手

</div>

```bash
# Launch the TUI
jcode

# Run a single command non-interactively
jcode run "say hello"

# Resume a previous session by memorable name
jcode --resume fox

# Run as a persistent background server, then attach more clients
jcode serve
jcode connect

# Send voice input from your configured STT command
jcode dictate
```

jcode 支援互動式 TUI 使用、非互動式執行、持久化的 server/client 工作流程，
以及不需要內建語音轉文字堆疊、對快捷鍵友善的口述輸入功能。

<div align="center">

  <a href="https://github.com/1jehuang/jcode/releases/download/readme-assets/workflow.mp4">
    <img src="https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-workflow-demonstration.webp" alt="jcode workflow demonstration" width="900">
  </a>

  <p><em>jcode 工作流程展示</em></p>

</div>

---

## 瀏覽器自動化

jcode 在 agent session 中內建了第一級的 `browser` 工具，用於瀏覽器控制。

目前內建的後端：
- 透過 Firefox Agent Bridge 的 Firefox

目前內建的工具動作包含：
- `status`
- `setup`
- `open`
- `snapshot`
- `get_content`
- `interactables`
- `click`
- `type`
- `fill_form`
- `select`
- `wait`
- `screenshot`
- `eval`
- `scroll`
- `upload`
- `press`

快速設定：

```bash
jcode browser status
jcode browser setup
```

設定完成後，模型就能直接使用內建的 `browser` 工具。UI 也會簡潔地摘要瀏覽器工具呼叫，例如開啟某個 URL、點擊某個選擇器、或在欄位中輸入文字，同時不會回顯敏感的輸入文字。

備註：
- provider/工具架構已就緒，可支援更多後端
- Firefox 是目前已串接的內建後端
- Chrome bridge / 遠端除錯風格的 provider 之後可以在同一個 browser 工具之上加入

---

## 延伸閱讀

- [jcode.sh/docs](https://jcode.sh/docs) —— 安裝、provider、設定、快捷鍵
- [jcode.sh/swarm](https://jcode.sh/swarm) —— 在同一個 repo 中使用多個 coding agent
- [jcode.sh/bench](https://jcode.sh/bench) —— 效能測試方法與結果
- [Ambient Mode / OpenClaw](docs/AMBIENT_MODE.md)
- [瀏覽器 Provider 協定](docs/BROWSER_PROVIDER_PROTOCOL.md)
- [記憶架構](docs/MEMORY_ARCHITECTURE.md)
- [Swarm 架構](docs/SWARM_ARCHITECTURE.md)
- [伺服器架構](docs/SERVER_ARCHITECTURE.md)
- [安全機制](docs/SAFETY_SYSTEM.md)
- [Sponsored Discovery 贊助商導入指南](docs/SPONSORED_DISCOVERY_SPONSOR_ONBOARDING.md)
- [Windows 說明](docs/WINDOWS.md)
- [Wrapper 與 Shell 整合](docs/WRAPPERS.md)
- [重構筆記](docs/REFACTORING.md)

---

## 詳細安裝說明

### 設定

如果你想請另一個 agent 幫你設定 jcode，可以給它這段提示：

```text
Set up jcode on this machine for me.

1. Detect the operating system, available package managers, and shell environment, then install jcode using the best matching command below instead of referring me somewhere else:

   - macOS with Homebrew available:
     brew tap 1jehuang/jcode
     brew install jcode

   - macOS or Linux via install script:
     curl -fsSL https://jcode.sh/install | bash

   - Windows PowerShell:
     irm https://jcode.sh/install.ps1 | iex

   - From source if the above paths are not appropriate:
     git clone https://github.com/1jehuang/jcode.git
     cd jcode
     cargo build --release
     scripts/install_release.sh

   - For local self-dev / refactor work on Linux x86_64, prefer:
     scripts/dev_cargo.sh build --release -p jcode --bin jcode
     scripts/dev_cargo.sh --print-setup
     scripts/install_release.sh

2. Verify that `jcode` is on my `PATH`.
3. Launch `jcode` once in a new terminal window/session to confirm it starts successfully.
4. Before attempting any interactive login flow, assess which providers are already available non-interactively and prefer those first. Check existing local credentials, config files, CLI sessions, and environment variables such as:
   - Claude: `~/.jcode/auth.json`, `~/.claude/.credentials.json`, `~/.local/share/opencode/auth.json`, `ANTHROPIC_API_KEY`
   - OpenAI: `~/.jcode/openai-auth.json`, `~/.codex/auth.json`, `OPENAI_API_KEY`
   - Gemini: `~/.jcode/gemini_oauth.json`, `~/.gemini/oauth_creds.json`
   - GitHub Copilot: existing auth under `~/.config/github-copilot/`
   - Azure OpenAI: `~/.config/jcode/azure-openai.env`, `AZURE_OPENAI_*`, or an existing `az login`
   - OpenRouter: `OPENROUTER_API_KEY`
   - Fireworks: `~/.config/jcode/fireworks.env`, `FIREWORKS_API_KEY`
   - MiniMax: `~/.config/jcode/minimax.env`, `MINIMAX_API_KEY`
   - NVIDIA NIM: `~/.config/jcode/nvidia-nim.env`, `NVIDIA_API_KEY`
   - Alibaba Cloud Coding Plan: existing jcode config/env if present
5. Prefer whichever provider is already configured and verify it with `jcode auth-test --all-configured` or a provider-specific auth test when appropriate.
6. Only if no usable provider is already configured, guide me through the minimal manual step needed:
   - Claude: `jcode login --provider claude`
   - GitHub Copilot: `jcode login --provider copilot`
   - OpenAI: `jcode login --provider openai`
   - Gemini: `jcode login --provider gemini`
   - Azure OpenAI: `jcode login --provider azure`
   - Fireworks: `jcode login --provider fireworks`
   - MiniMax: `jcode login --provider minimax`
   - NVIDIA NIM: `jcode login --provider nvidia-nim`
   - Alibaba Cloud Coding Plan: `jcode login --provider alibaba-coding-plan`
   - OpenRouter: help me set `OPENROUTER_API_KEY`
   - Anthropic direct API: help me set `ANTHROPIC_API_KEY`
7. After setup, run a simple smoke test with `jcode run "say hello"` and confirm it works.
8. If I want browser automation, also check `jcode browser status`. If browser automation is not ready, run `jcode browser setup`, verify the built-in `browser` tool works, and explain any remaining manual step.
9. Explain any manual step that still needs me, especially browser OAuth, device login, API key entry, or browser extension approval.
```

這段提示是設計來讓你直接複製貼上，交給 jcode 本身或任何其他 coding agent 作為啟動流程使用。

### 快速安裝

```bash
# macOS & Linux
curl -fsSL https://jcode.sh/install | bash
```

在 Termux 上，請先安裝 glibc runtime 與 `patchelf`，讓安裝程式能夠
把下載的 Linux 執行檔 patch 成 Termux 的 glibc 動態連結器，並建立一個
避開 Termux `LD_PRELOAD` shim 的啟動器：

```bash
pkg install glibc patchelf
curl -fsSL https://jcode.sh/install | bash
```

```powershell
# Windows 11 x64 or ARM64 (PowerShell 5.1+)
irm https://jcode.sh/install.ps1 | iex
```

Windows 安裝程式會選擇正確的架構，並依照該版本的 `SHA256SUMS`
驗證下載內容。Alacritty 和選用的全域啟動快捷鍵需要明確同意，
預設不會安裝。詳見
[Windows 支援、安全性、Defender 與 SmartScreen 說明](docs/WINDOWS.md)。

如果某個版本沒有對應的 Windows 資產，安裝程式會直接停止，
而不是預期外地開始一次冗長的編譯。你也可以用 `-BuildFromSource`
明確進行原始碼編譯，這需要 Git、Rust，以及安裝了
**Desktop development with C++** workload 的 Visual Studio 2022 Build Tools。

### macOS（透過 Homebrew）

```bash
brew tap 1jehuang/jcode
brew install jcode
```

### 從原始碼編譯（所有平台）

```bash
git clone https://github.com/1jehuang/jcode.git
cd jcode
cargo build --release
```

對於 Linux x86_64 上的本地自我開發／重構工作，建議使用：

```bash
scripts/dev_cargo.sh build --release -p jcode --bin jcode
scripts/dev_cargo.sh --print-setup
```

這個 wrapper 會在可用時自動使用 `sccache`，優先使用可正常運作的
快速本地連結器設定（`clang + lld`），而不是假設每台機器的
`mold` 設定都是有效的，並且可以透過 `--print-setup` 印出目前生效的
連結器／快取設定，方便診斷較慢的編譯路徑。

接著把它連結到你的 PATH：

```bash
scripts/install_release.sh
```

### 解除安裝

會移除已安裝的執行檔與啟動器，但保留你的設定、驗證資訊與
session，讓你重新乾淨安裝後可以從原本的地方繼續：

```bash
curl -fsSL https://raw.githubusercontent.com/1jehuang/jcode/master/scripts/uninstall.sh | bash -s -- --yes
```

如果要完整清除所有東西，包含設定、驗證資訊、session、log
和記憶（適合用來從損毀的安裝中復原）：

```bash
curl -fsSL https://raw.githubusercontent.com/1jehuang/jcode/master/scripts/uninstall.sh | bash -s -- --purge --yes
```

加上 `--dry-run` 可以預覽會被移除的內容，而不會實際刪除任何東西。

### 平台支援

| 平台 | 狀態 |
|---|---|
| **Linux** x86_64 / aarch64 | 完整支援 |
| **macOS** Apple Silicon 與 Intel | 支援 |
| **Windows** x86_64 | 支援（原生 + WSL2） |
| **Termux** aarch64 / x86_64 | 需 `pkg install glibc patchelf` 支援 |

</div>
