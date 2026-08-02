# 驗證說明：OAuth + API-key Provider

本文件說明 J-Code 中的身分驗證運作方式。

## 概觀

J-Code 可以偵測既有的本地憑證，也可以執行內建的 OAuth 與 API-key 登入流程。

對於由其他工具／CLI 管理的驗證檔案，jcode 會先詢問你才讀取。如果你
核准某個來源，jcode 會記住對該外部驗證檔案路徑的核准，供未來的 session
使用，並且仍然不會動到原始檔案（不會搬移、改寫或變更權限）。透過符號連結
指向的外部驗證檔案會被拒絕。

憑證儲存在本地：
- J-Code Claude OAuth（若透過 `jcode login --provider claude` 登入）：`~/.jcode/auth.json`
- Claude Code CLI：`~/.claude/.credentials.json`（Linux/Windows），或 **macOS 登入 Keychain** 中的 `Claude Code-credentials` 項目（macOS 上的預設情況，此時 JSON 檔案通常不存在），或 `CLAUDE_CODE_OAUTH_TOKEN` 環境變數（由 `claude setup-token` 設定）
- OpenCode（選用的 provider/OAuth 匯入來源）：`~/.local/share/opencode/auth.json`
- pi（選用的 provider/OAuth 匯入來源）：`~/.pi/agent/auth.json`
- J-Code OpenAI/Codex OAuth：`~/.jcode/openai-auth.json`
- Codex CLI 驗證來源（僅在核准後就地讀取）：`~/.codex/auth.json`
- Gemini 原生 OAuth：`~/.jcode/gemini_oauth.json`
- Gemini CLI 匯入備援：`~/.gemini/oauth_creds.json`
- Copilot CLI 明文備援：`~/.copilot/config.json`
- 舊版 Copilot JSON 來源：`~/.config/github-copilot/hosts.json`、`~/.config/github-copilot/apps.json`

相關程式碼：
- Claude provider：`src/provider/claude.rs`
- OpenAI 登入 + 刷新：`src/auth/oauth.rs`
- OpenAI 憑證解析：`src/auth/codex.rs`
- OpenAI 請求：`src/provider/openai.rs`
- Azure OpenAI 驗證/設定：`src/auth/azure.rs`
- Azure OpenAI 傳輸層：`src/provider/openrouter.rs`
- Gemini 登入 + 刷新：`src/auth/gemini.rs`
- Gemini Code Assist provider：`src/provider/gemini.rs`
- OpenAI 相容 provider 中繼資料/登入描述子：`crates/jcode-provider-metadata/src/lib.rs`

## Claude（Claude Max）

### 登入步驟
1. 執行 `jcode login --provider claude`（建議），或執行 `jcode login` 並選擇 Claude。
   - 無頭／SSH 情境：`jcode login --provider claude --no-browser`
   - 可腳本化的遠端流程：先執行 `jcode login --provider claude --print-auth-url`，稍後再用 `--callback-url` 或 `--auth-code` 完成
2. 替代方案：執行 `claude`（或 `claude setup-token`）。jcode 可以偵測 Claude Code 的憑證，讀取前會先詢問，並記住該次核准供未來 session 使用。無論 Claude Code 把憑證存在 `~/.claude/.credentials.json`（Linux/Windows）、macOS 登入 Keychain（`Claude Code-credentials`），還是 `CLAUDE_CODE_OAUTH_TOKEN` 環境變數中都適用。在 macOS 上，核准 Keychain 來源後，憑證會被複製一次到 `~/.jcode/auth.json`，之後的 session 就不會再次詢問 Keychain。
3. 用 `jcode --provider claude run "Say hello from jcode"` 驗證。

憑證探索順序為：
1. `~/.jcode/auth.json`
2. `~/.claude/.credentials.json`
3. 核准後的 Claude Code 原生憑證（macOS Keychain 中的 `Claude Code-credentials`，或 `CLAUDE_CODE_OAUTH_TOKEN` 環境變數）
4. `~/.local/share/opencode/auth.json`
5. `~/.pi/agent/auth.json`

### 直接使用 Anthropic API（預設）
`--provider claude` 預設使用直接的 Anthropic Messages API。
jcode 自己掌管整個 runtime 路徑：驗證、刷新、請求整形、工具
相容性，以及傳輸層。

#### Claude OAuth 直接呼叫 API 的相容性
Claude Code 的 OAuth token 可以直接用來呼叫 Messages API，但前提是
請求必須符合 Claude Code 的「OAuth contract」。jcode 會在預設的 Claude
runtime 路徑上自動套用這項規則。

必要行為（由 Anthropic provider 套用）：
- 使用帶有 `?beta=true` 的 Messages 端點。
- 傳送 `User-Agent: claude-cli/1.0.0`。
- 傳送 `anthropic-beta: oauth-2025-04-20,claude-code-20250219`。
- 在 system 區塊的最前面加上 Claude Code 身分識別行，作為第一個
  區塊：
  - `You are Claude Code, Anthropic's official CLI for Claude.`

工具名稱允許清單：
Claude OAuth 請求會拒絕某些工具名稱。jcode 會在傳輸層上把一小組
內建工具名稱重新對應為 Claude-Code 的內建名稱，並在回應時對應回來，
讓原生工具能繼續正常運作。其他所有工具都會以原本的名稱轉發，
所以完整的自訂工具集（websearch、webfetch、
browser、codesearch、memory、swarm、multiedit、open……）在 OAuth 下
依然可用。重新對應的名稱如下：
- `bash` → `Bash`
- `read` → `Read`
- `write` → `Write`
- `edit` → `Edit`
- `glob` → `Glob`
- `grep` → `Grep`
- `subagent` → `Agent`
- `schedule` → `ScheduleWakeup`
- `skill_manage` → `Skill`

備註：
- 如果 OAuth token 過期，會透過 Claude OAuth 刷新端點刷新。
- 如果沒有身分識別行，以及允許清單中的工具名稱，即使 token 本身
  仍然有效，API 也會拒絕 OAuth 請求。

### 已淘汰的 Claude CLI 傳輸方式
舊版的 Claude CLI shell-out 路徑已淘汰，僅應用於
舊版相容性需求。

你仍然可以暫時強制使用它：
- `JCODE_USE_CLAUDE_CLI=1`
- 或 `--provider claude-subprocess`（已淘汰的隱藏相容性值）

以下環境變數控制這個已淘汰的 Claude Code CLI 傳輸方式：
- `JCODE_CLAUDE_CLI_PATH`（預設：`claude`）
- `JCODE_CLAUDE_CLI_MODEL`（預設：`claude-opus-4-5-20251101`）
- `JCODE_CLAUDE_CLI_PERMISSION_MODE`（預設：`bypassPermissions`）
- `JCODE_CLAUDE_CLI_PARTIAL`（設為 `0` 可停用部分串流）

## OpenAI / Codex OAuth

### 登入步驟
1. 執行 `jcode login --provider openai`。
   - 無頭／SSH 情境：`jcode login --provider openai --no-browser`
   - 可腳本化的遠端流程：先執行 `jcode login --provider openai --print-auth-url`，稍後再用 `--callback-url` 完成
2. 除非你使用 `--no-browser`，否則你的瀏覽器會開啟 OpenAI OAuth 頁面。本地回呼預設監聽於
   `http://localhost:1455/auth/callback`。
   如果連接埠 `1455` 無法使用，jcode 會退回到手動貼上流程，讓
   你貼上完整的回呼 URL 或 query string。
3. 登入後，token 會儲存到 `~/.jcode/openai-auth.json`。

憑證探索順序為：
1. `~/.jcode/openai-auth.json`
2. `~/.codex/auth.json`
3. `~/.local/share/opencode/auth.json` / `~/.pi/agent/auth.json` 中受信任的 OpenCode/pi OAuth
4. `OPENAI_API_KEY`

如果 jcode 在 `~/.codex/auth.json` 中找到既有憑證，讀取前會先詢問。
一旦核准，會記住這個信任決定供未來的 jcode session 使用，並且仍然
不會搬移、刪除或改寫該 Codex 檔案。

### 請求細節
J-Code 使用 Responses API。如果你有 ChatGPT 訂閱（存在 refresh
token 或 id_token），請求會送往：
- `https://chatgpt.com/backend-api/codex/responses`
並帶有以下標頭：
- `originator: codex_cli_rs`
- `chatgpt-account-id: <from token>`

否則會使用：
- `https://api.openai.com/v1/responses`

若使用 **API key**（沒有 ChatGPT/Codex OAuth），Responses API 的
base URL 是可覆寫的，讓你可以指向本地或透過代理的 Responses API
端點。依以下順序檢查其中一個，設為以 API 版本結尾的絕對
`http(s)://` base，例如 `http://127.0.0.1:8317/v1`：
- `JCODE_OPENAI_API_BASE`
- `OPENAI_BASE_URL`
- `OPENAI_API_BASE`

jcode 會自己補上 `/responses`，並從同一個 base 推導出 WebSocket 與
`/compact` 端點，也會把 `/models` 型錄探測指向該處。
在 ChatGPT/Codex OAuth 模式下這個覆寫會被忽略（該後端是固定的），
格式不正確的值只會被記錄並忽略，不會導致請求中斷。

### 疑難排解
- Claude 401/驗證錯誤：執行 `jcode login --provider claude`。
- 401/403：重新執行 `jcode login --provider openai`。
- 回呼問題：確認連接埠 1455 沒有被佔用，且瀏覽器能連到
  `http://localhost:1455/auth/callback`。

## Azure OpenAI

這是在比較 J-Code 與 OpenCode/Crush 之後才加入的功能。有意義的驗證缺口
並不是另一個瀏覽器 OAuth 流程，而是對 **Azure OpenAI** 的支援，可透過：
- **Microsoft Entra ID** 憑證（透過 Azure 的 `DefaultAzureCredential` 鏈），或
- **Azure OpenAI API key**。

### 登入／設定步驟
1. 執行 `jcode login --provider azure`。
2. 輸入你的 Azure OpenAI 端點，例如：
   - `https://your-resource.openai.azure.com`
3. 輸入你的 Azure 部署／模型名稱。
4. 選擇一種驗證模式：
   - **Entra ID**（建議）
   - **API key**
5. jcode 會把設定存到 `~/.config/jcode/azure-openai.env`。

### 儲存的設定
Azure env 檔案可能包含：
- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_MODEL`
- `AZURE_OPENAI_USE_ENTRA`
- `AZURE_OPENAI_API_KEY`（僅在使用 key 驗證時）

### Runtime 行為
- jcode 會把端點正規化為較新的 Azure OpenAI `/openai/v1` base。
- 在 **Entra ID** 模式下，jcode 使用 `azure_identity::DefaultAzureCredential` 取得 bearer token，scope 為：
  - `https://cognitiveservices.azure.com/.default`
- 在 **API key** 模式下，jcode 會用 Azure 風格的 `api-key` 標頭傳送憑證。
- Azure provider 目前底層仍沿用 J-Code 的 OpenAI 相容傳輸層。
- Azure 預設停用模型型錄擷取，所以你應該明確設定部署／模型。

### Entra ID 憑證來源
`DefaultAzureCredential` 可以從以下來源解析憑證：
- `az login`
- 受管理身分識別（managed identity）
- Azure 環境憑證

### 疑難排解
- 如果 Entra ID 驗證在本地失敗，先試試 `az login`。
- 確認你的身分識別有權存取該 Azure OpenAI 資源。
- 如果請求因部署／模型錯誤而失敗，確認 `AZURE_OPENAI_MODEL` 與你部署的模型名稱一致。
- 如果你偏好使用靜態憑證，重新執行 `jcode login --provider azure` 並選擇 API key 模式。

## Gemini OAuth

### 登入步驟
1. 在 TUI 中執行 `jcode login --provider gemini` 或 `/login gemini`。
   - 無頭／SSH 情境：`jcode login --provider gemini --no-browser`
   - 可腳本化的遠端流程：先執行 `jcode login --provider gemini --print-auth-url`，稍後再用 `--auth-code` 完成
2. 除非你使用 `--no-browser`，否則 jcode 會開啟瀏覽器，走 Gemini Code Assist 使用的 Google OAuth 流程。
3. 如果本地回呼綁定不可用，jcode 會退回到使用 `https://codeassist.google.com/authcode` 的手動貼上流程。
4. Token 會儲存到 `~/.jcode/gemini_oauth.json`。

### 憑證探索順序
1. jcode 原生 Gemini token：`~/.jcode/gemini_oauth.json`
2. Gemini CLI OAuth 來源（僅在核准後讀取）：`~/.gemini/oauth_creds.json`
3. `~/.local/share/opencode/auth.json` / `~/.pi/agent/auth.json` 中受信任的 OpenCode/pi OAuth

### Runtime 備註
- jcode 使用原生 Google OAuth，直接與 Google Code Assist 後端溝通。
- 過期的 token 會使用 Google refresh token 自動刷新。
- 部分學校／Workspace 帳號可能需要 `GOOGLE_CLOUD_PROJECT` 或 `GOOGLE_CLOUD_PROJECT_ID` 才能通過 Code Assist 資格檢查。

### 疑難排解
- 如果瀏覽器無法啟動，改用 `--no-browser` 與貼上回呼／代碼的流程。
- 如果 Workspace 帳號的資格或 onboarding 檢查失敗，設定 `GOOGLE_CLOUD_PROJECT` 後重試。
- 如果登入成功但之後請求失敗，重新執行 `jcode login --provider gemini` 以刷新儲存的 session。

### 驗證檢查
登入後，用內建的驗證檢查工具測試完整的本地驗證/runtime 路徑：

```bash
# Run Gemini login now, then verify token refresh + provider smoke
jcode --provider gemini auth-test --login

# Verify existing Gemini auth without re-running login
jcode --provider gemini auth-test

# Check every currently configured supported auth provider
jcode auth-test --all-configured
```

對於模型 provider，`auth-test` 會依序嘗試：
1. 憑證探索
2. 刷新／驗證探測
3. 一次真正的 provider smoke prompt，預期回應 `AUTH_TEST_OK`
4. 一次啟用工具的 smoke prompt，走和一般聊天相同、帶有工具的請求路徑

如果只想做驗證／簡單 runtime 檢查，使用 `--no-tool-smoke`。

對於 Gmail/Google，它會驗證憑證探索與 token 刷新，但因為它不是模型 provider，會跳過模型 smoke 測試。

## OpenAI 相容 API-key provider

J-Code 也內建了許多 OpenAI 相容 API 的一級 provider 預設值。
這些 provider 使用相同的內建登入流程模式：`jcode login --provider <name>`。

對於任意的 OpenAI 相容 API，尤其是由 agent 進行設定時，優先使用具名 profile 指令，而不是手動編輯設定檔：

```bash
printf '%s' "$MY_API_KEY" | jcode provider add my-api \
  --base-url https://llm.example.com/v1 \
  --model my-model-id \
  --api-key-stdin \
  --set-default \
  --json

jcode --provider-profile my-api auth-test --no-tool-smoke
```

這會在 `~/.jcode/config.toml` 中寫入 `[providers.my-api]`，並把 key 存到 jcode 私有的應用程式設定目錄，例如 `~/.config/jcode/provider-my-api.env`。對於 localhost 伺服器，使用 `--no-api-key`。

兩個值得一提的預設值是：

### Fireworks
- 登入：`jcode login --provider fireworks`
- 儲存的 env 檔案：`~/.config/jcode/fireworks.env`
- API key 環境變數：`FIREWORKS_API_KEY`
- Base URL：`https://api.fireworks.ai/inference/v1`
- 預設模型提示：`accounts/fireworks/routers/kimi-k2p5-turbo`
- 文件：<https://docs.fireworks.ai/tools-sdks/openai-compatibility>

### MiniMax
- 登入：`jcode login --provider minimax`
- 儲存的 env 檔案：`~/.config/jcode/minimax.env`
- API key 環境變數：`OPENAI_API_KEY`
- Base URL：`https://api.minimax.io/v1`
- 預設模型提示：`MiniMax-M2.7`
- 文件：<https://platform.minimax.io/docs/guides/text-generation>

這些是 jcode 一級的 provider 預設值，不只是自訂端點的手動範例。
在沒有內建預設值時，你仍然可以用 `openai-compatible` 設定任意自訂 provider。

如果 jcode 在受信任的 OpenCode/pi 驗證檔案中找到相符的 API key，可以直接為對應的 provider 預設值重複使用，不需要再請你貼一次 key。

## 實驗性 CLI Provider

J-Code 也支援實驗性的、以 CLI 為後盾的 provider，以及具備原生 OAuth 登入的 Antigravity：
- `--provider cursor`
- `--provider copilot`
- `--provider antigravity`

Cursor 使用 jcode 原生的 HTTPS 傳輸層。Copilot 使用 GitHub device-flow 驗證。Antigravity 的登入／驗證儲存由 jcode 原生處理。

### Cursor
- 登入：`jcode login --provider cursor`
  - 把 `CURSOR_API_KEY` 存到 `~/.config/jcode/cursor.env`
- Runtime：
  - jcode 使用原生 HTTPS 請求
  - 如果已設定 Cursor API key，jcode 會直接交換／使用它
- 環境變數：
  - `JCODE_CURSOR_MODEL`（預設：`composer-1.5`）
  - `CURSOR_API_KEY`（選用；覆寫已儲存的 key）

### GitHub Copilot
- 登入：`jcode login --provider copilot`
  - 無頭／SSH：`jcode login --provider copilot --no-browser`
  - 可腳本化的遠端流程：先執行 `jcode login --provider copilot --print-auth-url`，稍後再執行 `jcode login --provider copilot --complete`
  - jcode 使用 GitHub device code 流程，可以印出驗證 URL/QR code，而不需要開啟本地瀏覽器。
- 憑證探索順序：
  1. `COPILOT_GITHUB_TOKEN`
  2. `GH_TOKEN`
  3. `GITHUB_TOKEN`
  4. 受信任的 `~/.copilot/config.json`
  5. 受信任的舊版 `~/.config/github-copilot/hosts.json`
  6. 受信任的舊版 `~/.config/github-copilot/apps.json`
  7. 受信任的 OpenCode/pi OAuth 條目
  8. `gh auth token`
- 環境變數：
  - `JCODE_COPILOT_CLI_PATH`（選用，覆寫 CLI 路徑）
  - `JCODE_COPILOT_MODEL`（預設：`claude-sonnet-4`）

### Antigravity
- 登入：`jcode login --provider antigravity`（原生 Google OAuth 流程；**不**需要安裝 Antigravity）
  - 無頭／SSH：`jcode login --provider antigravity --no-browser`
  - 可腳本化的遠端流程：先執行 `jcode login --provider antigravity --print-auth-url`，稍後再用 `--callback-url` 完成
- Token：`~/.jcode/antigravity_oauth.json`
- 憑證探索順序：
  1. 位於 `~/.jcode/antigravity_oauth.json` 的 jcode 原生 token
  2. 若存在，受信任的 OpenCode/pi OAuth 條目
- Runtime：
  - jcode 直接進行驗證，並自行儲存／刷新 Antigravity OAuth token
  - 如果你選擇 `--provider antigravity`，provider 傳輸層在完成補全時仍會 shell out 到 Antigravity CLI
- 環境變數：
  - `JCODE_ANTIGRAVITY_CLIENT_ID`（選用，覆寫 OAuth client id）
  - `JCODE_ANTIGRAVITY_CLIENT_SECRET`（選用，覆寫 OAuth client secret）
  - `JCODE_ANTIGRAVITY_VERSION`（選用，覆寫 Antigravity 請求指紋／版本）
  - `JCODE_ANTIGRAVITY_CLI_PATH`（預設：`antigravity`，僅限 runtime）
  - `JCODE_ANTIGRAVITY_MODEL`（預設：`default`）
  - `JCODE_ANTIGRAVITY_PROMPT_FLAG`（預設：`-p`）
  - `JCODE_ANTIGRAVITY_MODEL_FLAG`（預設：`--model`）

## Google / Gmail OAuth

### 登入步驟
1. 執行 `jcode login --provider google`。
   - 無頭／SSH 情境：`jcode login --provider google --no-browser`
   - 憑證已設定完成後，若要走可腳本化的遠端流程：`jcode login --provider google --print-auth-url`
2. 如果 Google 憑證尚未設定，jcode 會先引導你儲存 client ID/client secret，或匯入 JSON 憑證檔案。
3. 對於可腳本化的 Google 流程，如果你不想用預設的完整存取層級，可用 `--google-access-tier full|readonly` 選擇 Gmail scope。
4. 稍後用 `jcode login --provider google --callback-url '<full callback url or query>'` 完成印出的流程。

### 備註
- Google/Gmail 可腳本化驗證需要先儲存 OAuth client 憑證。
- 回呼 URL 可能來自在 loopback 重新導向上失敗的遠端瀏覽器 session。從網址列複製最終的 URL，貼上或傳回給 jcode。

## 可腳本化驗證狀態的生命週期

- jcode 把暫時的可腳本化登入狀態儲存在 `~/.jcode/pending-login/*.json`
- 待處理狀態會自動過期
- 過期的待處理條目會在可腳本化登入流程開始或恢復時被清除
- Copilot 的 `--print-auth-url` 會儲存 GitHub device code session，`--complete` 則稍後恢復輪詢
