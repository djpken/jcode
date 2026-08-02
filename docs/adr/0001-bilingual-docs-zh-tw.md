# ADR 0001: 說明文件的 zh-TW 對應檔翻譯

## 狀態

已採納

## 背景

需要為 jcode 的說明文件提供 zh-TW（繁體中文，標準書面語體）版本。此 repo
沒有 `skills/*/SKILL.md` 結構，翻譯範圍改為根目錄的說明文件。

## 決策

- 每份翻譯文件都是**對應檔**（sibling file），採用 `<file>.zh-TW.md` 命名，
  例如 `README.md` → `README.zh-TW.md`。
- **原始英文檔案永不編輯**，唯一例外是在 `README.md` 開頭加入一行連結指向
  `README.zh-TW.md`。
- `AGENTS.md` 不翻譯，比照 `CLAUDE.md` 的排除規則——它是給 AI agent 讀的
  操作指示，不是給人類讀的說明文件。
- `CLAUDE.md`、`RELEASE-NOTES.md`、plugin manifest 等檔案不在範圍內
  （本 repo 目前沒有這些檔案）。

## 後果

- 對應檔模式讓 `git merge upstream/master` 永遠不會在這些檔案上產生衝突，
  因為原始檔案的內容從未被改動。
- 之後新增其他語系（例如 `ja-JP`）時，重複同樣的對應檔模式即可，不需要
  再寫一份新的 ADR。
