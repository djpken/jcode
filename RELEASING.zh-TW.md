# 發布 jcode

jcode 有兩種發布途徑：用於緊急修補的快速本地路徑，以及用於完整發布的 CI 路徑。

## 快速發布（本地，約 2.5 分鐘）

適用於緊急修補與急迫更新。在本地建置 Linux + macOS，並先暫存到一個草稿發布版本，同時 CI 完成其餘平台的建置。

```bash
scripts/quick-release.sh v0.5.5                # Build + tag + release
scripts/quick-release.sh v0.5.5 "Fix bug"      # With custom title
scripts/quick-release.sh --dry-run v0.5.5       # Build only, don't publish
```

### 運作方式

1. **平行**原生建置 Linux x86_64，並透過 osxcross 建置 macOS aarch64
2. 驗證兩個執行檔（ELF 與 Mach-O 檢查）
3. 建立 git tag 並推送（這也會觸發 Windows 建置與簽章 job 的 CI）
4. 把兩個執行檔上傳到草稿版的 GitHub Release
5. CI 會獨立發布每一個成功建置的平台，並在 release notes 中列出無法使用的目標平台

### 前置需求

在開發用筆電（xps13）上已完成設定：

- 位於 `~/.osxcross` 的 **osxcross**，含 macOS 14.5 SDK（darwin triple：`aarch64-apple-darwin23.5`）
- 已安裝 `aarch64-apple-darwin` target 的 **rustup**
- **`~/.cargo/config.toml`** 已設定好 osxcross 連結器
- 已通過驗證的 **`gh` CLI**

### 時程

```
0s     Start parallel builds (Linux native + macOS cross-compile)
~90s   Linux build finishes
~150s  macOS build finishes
~153s  Linux + macOS binaries attached to the draft release
~16m   CI finishes platform jobs and checksums
         ✅ Every successful platform becomes public independently
```

## CI 發布（自動化，Linux+macOS 約 11 分鐘，Windows 約 16 分鐘）

當有 `v*` tag 被推送到 GitHub 時自動觸發。

### Workflow：`.github/workflows/release.yml`

```
Tag push (v*)
    │
    ├─► create-release
    │     └─► Create or update a hidden draft release
    │
    ├─► build-linux-macos (parallel)
    │     ├─► Linux x86_64   (ubuntu-latest)     ~8 min
    │     └─► macOS aarch64  (macos-latest)       ~11 min
    │
    ├─► build-windows (parallel)
    │     ├─► Windows x86_64 (windows-latest)     ~16 min
    │     └─► Windows ARM64 (windows-11-arm)      ~16 min
    │
    ├─► publish-windows (after both Windows builds)
    │     ├─► Sign x86_64 + ARM64 with Azure Artifact Signing
    │     ├─► Verify Authenticode signatures
    │     └─► Package and upload final Windows assets
    │
    └─► release (after platform jobs finish)
          ├─► Collect every successful architecture independently
          ├─► Keep failed architectures unavailable without blocking others
          ├─► Generate and upload SHA256SUMS
          ├─► Publish the available release assets
          ├─► Update Homebrew formula (1jehuang/homebrew-jcode)
          └─► Update AUR package (jcode-bin)
```

關鍵設計決策：
- **每個平台與架構彼此獨立。** 某個目標失敗仍會在 CI 與 release notes 中顯示出來，但不會壓制其他目標成功發布的資產。
- **至少要有一個平台的資產成功建置。** 如果所有建置都失敗，該次發布會維持為草稿。
- **Windows 執行檔在公開上傳前必須先簽章。** 簽章對 Windows 資產是必要的。`WINDOWS_SIGNING_REQUIRED=false` 仍然只是一個明確的緊急覆寫選項，不適合用在正式的 Windows 建置上。
- **checksum 精確描述該次發布中實際發布的資產。** 延遲或失敗的選用平台會被省略，而不會阻擋其他無關平台的發布。
- **淺層 clone**（`fetch-depth: 1`）以縮短 checkout 時間。
- CI 使用 **`CARGO_INCREMENTAL=0`**（增量建置在乾淨的 CI 建置上只會增加額外負擔）。
- 使用 **sccache + rust-cache** 在多次執行間快取相依套件。
- 在 Linux 上使用 **mold 連結器** 加快連結速度。

### 套件管理器更新

CI 會自動處理 Homebrew 與 AUR 的更新：

- **Homebrew**：以新的 SHA256 雜湊值更新 `1jehuang/homebrew-jcode` 中的 `Formula/jcode.rb`
- **AUR**：更新 `jcode-bin` AUR repo 中的 `PKGBUILD` 與 `.SRCINFO`

這兩者都是由最後的 `release` job 有條件觸發。Homebrew 只在全部四個 Linux/macOS formula 資產都存在時才會更新；AUR 只要 Linux x86_64 存在就會更新。

### Windows 簽章的前置需求

完整的一次性設定文件在 [docs/WINDOWS.md](docs/WINDOWS.md#enable-authenticode-signing)。發布用的 repository 需要：

- Secrets：`AZURE_CLIENT_ID`、`AZURE_TENANT_ID`、`AZURE_SUBSCRIPTION_ID`
- 變數：`WINDOWS_SIGNING_ENDPOINT`、`WINDOWS_SIGNING_ACCOUNT`、`WINDOWS_SIGNING_CERTIFICATE_PROFILE`
- 僅限緊急情況使用的選用覆寫：`WINDOWS_SIGNING_REQUIRED=false`

在宣布 Defender 或 SmartScreen 問題已解決之前，請從公開發布版本下載兩個 Windows 執行檔，並確認 `Get-AuthenticodeSignature` 回報 `Valid`。

## 該用哪一種

| 情境 | 方式 | 到 Linux+macOS 的時間 | 到 Windows 的時間 |
|----------|--------|-------------------|-----------------|
| 緊急修補／急迫 bug | `scripts/quick-release.sh` | 約 16 分鐘 | Windows 成功時約 16 分鐘 |
| 一般發布 | 推送 `v*` tag | 約 11 分鐘 | 約 16 分鐘 |
| 需要 Homebrew/AUR | 推送 `v*` tag | 約 11 分鐘 | 約 16 分鐘 |

快速發布腳本能降低本地建置延遲，但刻意讓該次發布維持為草稿狀態。由 tag 觸發的 workflow 會在產生 checksum 之後，發布每一個成功建置的架構。套件管理器只有在自己所需的資產都存在時才會更新。

## 交叉編譯設定

macOS 執行檔是使用 [osxcross](https://github.com/tpoechtrager/osxcross) 從 Linux 交叉編譯而成。

### 目前設定

| 元件 | 值 |
|-----------|-------|
| SDK | macOS 14.5 |
| SDK 來源 | [joseluisq/macosx-sdks](https://github.com/joseluisq/macosx-sdks) |
| 安裝位置 | `~/.osxcross/` |
| Darwin triple | `aarch64-apple-darwin23.5` |
| 連結器 | `aarch64-apple-darwin23.5-clang` |

### Cargo 設定（`~/.cargo/config.toml`）

```toml
[target.aarch64-apple-darwin]
linker = "aarch64-apple-darwin23.5-clang"

[env]
CC_aarch64_apple_darwin = "aarch64-apple-darwin23.5-clang"
CXX_aarch64_apple_darwin = "aarch64-apple-darwin23.5-clang++"
```

### 從零開始重建 osxcross

```bash
git clone https://github.com/tpoechtrager/osxcross /tmp/osxcross
curl -L -o /tmp/osxcross/tarballs/MacOSX14.5.sdk.tar.xz \
  https://github.com/joseluisq/macosx-sdks/releases/download/14.5/MacOSX14.5.sdk.tar.xz
cd /tmp/osxcross && UNATTENDED=1 TARGET_DIR=~/.osxcross ./build.sh
rustup target add aarch64-apple-darwin
```

建置大約需要 5 分鐘。需要 `clang`、`cmake`、`libxml2`（在 Arch 上都可透過 pacman 取得）。

### 為什麼用 osxcross（而不是 zigbuild）

`cargo-zigbuild` 可以把純 Rust 程式碼交叉編譯到 macOS，但 jcode 依賴會連結 macOS 系統框架的 crate：
- `arboard`（剪貼簿）——連結 `AppKit`、`Foundation`
- `native-tls` / `security-framework`——連結 `Security`、`SystemConfiguration`
- `objc2`——連結 Objective-C runtime

這些都需要實際的 macOS SDK 標頭檔與框架 stub，而這正是 osxcross 提供的。

## 建置效能

### 目前的建置時間（筆電，8 核 Intel Ultra 7 256V）

| 建置 | 全新建置 | 已快取相依套件 |
|-------|-------|-------------|
| Linux x86_64（原生） | 約 90 秒 | 約 90 秒 |
| macOS aarch64（交叉編譯） | 約 3 分鐘 | 約 2.5 分鐘 |
| 兩者平行進行 | 約 3 分鐘 | 約 2.5 分鐘 |

瓶頸在於編譯 jcode 本身（12 萬行 Rust 程式碼）。相依套件會被快取，不需要重新編譯。`build.rs` 的時間戳記會導致每次建置時主 crate 都被完整重新編譯。

### 為什麼無法更快

- `[profile.release]` 中已經設定了 `opt-level = 1`、`codegen-units = 256`、`incremental = true`
- 8 核心是硬體上限
- 拆分成多個 workspace crate 可以讓小變更做到部分重新編譯（約 1 分鐘）
- 一台區網（而非 Tailscale）上的 20 核以上機器，可以把建置時間縮短到約 40–50 秒
