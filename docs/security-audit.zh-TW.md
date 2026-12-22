# Arke 原始碼安全審查（後門檢查）

- 審查日期：2026-12-21
- 審查版本：commit `06c1ea9f`（0.14.1 之後）
- 方法：只讀原始碼，沒有建置或執行專案程式碼。分三個方向平行審查：網路與自動更新、特權與隱藏行為、建置與供應鏈。
- 結論：**三個方向都沒有找到後門、遙測或資料外洩的程式碼。**

## 總表

| 項目 | 結果 |
|---|---|
| 後門、遙測、偷傳資料 | 沒有找到 |
| 自動對外連線 | 只有到 GitHub 檢查更新 |
| 更新安全性 | 強：minisign 簽章，並綁定檔名和版本 |
| 系統修改 | 有限制，大致和 `docs/system-changes.md` 一致 |
| 建置與供應鏈 | 乾淨，防護做得比一般專案仔細 |

## 1. 網路與自動更新

### 對外連線

| 目的地 | 什麼時候 | 送出什麼 | 位置 |
|---|---|---|---|
| `api.github.com/repos/{RELEASES_REPO}/releases` | 自動：官方版預設開啟，啟動後檢查一次，之後約每 50 分鐘一次 | GET，標頭 `User-Agent: Arke/<版本>`，沒有其他資料 | `crates/app/src/update.rs:302-326` |
| `github.com/{repo}/releases.atom` | API 回 403/429 時的備援 | 同上 | `update.rs:320` |
| 發布檔、`.minisig`、`.sha256`、更新說明 | 找到新版時下載 | GET（可續傳） | `update.rs:329-597` |
| 使用者設定的下載途徑（鏡像或 proxy） | 只有使用者自己填寫時 | 同上 | `update_route.rs` |
| `github.com/{repo}/issues/new?...` | 使用者按「回報問題」，開瀏覽器，由使用者自己送出 | 版本、系統版本、整理過的 log 片段 | `workspace/report_page.rs:427-470` |
| SMB 伺服器 TCP 445/139 | 開啟 `\\server` 路徑時 | 只連線測試能不能連上 | `crates/core/src/net.rs:280-345` |
| SFTP / WebDAV / FTP | 使用者自己設定的位置 | 該協定需要的內容 | `crates/remote` |

- 搜尋了 sentry、telemetry、analytics、posthog、mixpanel、bugsnag、opentelemetry、MachineGuid、machine_id：**全部沒有出現**。
- `RELEASES_REPO` 是編譯時由環境變數 `ARKE_RELEASES_REPO` 填入（`crates/app/build.rs:305`），**預設是空字串，代表不檢查更新**。只有發版工具 `tools/xtask/src/main.rs:1246` 會填入。所以自己用 `cargo build` 編譯的版本不會自動更新。

### 更新驗證

- **簽章**：每個更新檔都要通過內建公鑰的 minisign 簽章（`crates/app/src/update_sig.rs:17`）。簽章裡的說明要寫明正確的檔名和版本，不能拿舊版冒充新版（`update_sig.rs:57-70`）。
- **安裝前再驗一次**：安裝或執行前，先鎖住檔案再驗一次簽章，防止驗證完到執行之間檔案被換掉（`update.rs:625-663`）。所有安裝路徑都會經過這一步。
- **SHA-256**：只是輔助檢查，安全性靠的是簽章。
- **伺服器能做什麼**：就算更新伺服器或鏡像被入侵，也沒辦法讓 Arke 執行沒有作者簽章的檔案。

### 監聽與對外介面

- 正式程式碼裡**沒有任何 TCP/UDP 監聽**，只有測試裡有。
- **Windows 的 named pipe**（`app/src/platform/windows/pipe.rs`）：
  - ACL 只允許 SYSTEM 和目前使用者，並拒絕來自其他電腦的連線。
  - 會檢查連線者的 SID。
- **對外介面 integration API**（`app/src/api.rs`）：
  - `run` 不能執行會改動檔案的指令（`api.rs:617`）。
  - Windows 會擋下權限較低的程式（例如瀏覽器沙箱）送來的訊息，所以網頁沒辦法控制 Arke。
- **`arke-indexd` 搜尋服務**：
  - 以 SYSTEM 執行，但除了 `SeChangeNotifyPrivilege` 外的權限都移除了。
  - 協定只有 Hello、Cursor、Follow、List 四種請求，都只能讀資料，沒有能執行東西的指令。

### 帳號密碼

- **儲存**：只存在 Windows 認證管理員（Linux 用 Secret Service），而且只有使用者勾「記住」時才存（`crates/remote/src/creds.rs`）。
- **送到哪**：只會送給當初儲存它的那一台伺服器（同樣的協定、帳號、主機、port）。
- **轉址**：被轉到別台伺服器時，會先移除登入資訊；也不會從 https 轉到 http（`remote/src/redirect.rs`、`remote/src/http.rs:368-395`）。
- **SFTP**：用 Arke 自己的 known_hosts 檢查主機金鑰，不讀 `~/.ssh`。

## 2. 特權與隱藏行為

- **登錄檔**：寫入一律限制在 `Software\Classes`（`platform/src/windows/registry.rs:34-45`），測試確認寫入開機自啟的 `Run` 機碼會被拒絕。
- **沒有的東西**：排程工作、Winlogon/IFEO/AppInit 修改、Defender 排除項目、防火牆修改。
- **沒有注入**：整個 `crates/` 都沒有 `WriteProcessMemory`、`CreateRemoteThread`、`VirtualAllocEx`、`SeDebugPrivilege`。
- **提權**：每次都要使用者同意 UAC，沒有常駐的系統管理員程序。
- **Win+E 鍵盤 hook**（`platform/src/windows/e_hook.rs`）：只記錄 Win、E 和修飾鍵的狀態，不會記錄其他按鍵，不是鍵盤側錄。
- **外部程式**：全都是寫死的系統工具（`wt`、`powershell -NoExit`、`cleanmgr`、`rundll32 url.dll`、`bsdtar`、`systemctl`、`pkexec`）。沒有下載指令、`certutil`、`bitsadmin`、`IEX`。
- **混淆程式碼**：
  - 沒有長 base64 字串或大型位元組陣列。
  - 動態載入只有系統 DLL，而且限定從 System32 載入。
  - 沒有讀取瀏覽器資料、DPAPI 解密、加密貨幣錢包，也沒有監聽剪貼簿。

## 3. 建置與供應鏈

- **建置腳本 `build.rs`**（共 11 個）：
  - 只會執行 `git rev-parse`，加上上游 GPUI 用來編譯 shader 的 `fxc.exe`。
  - 沒有連網，也不會寫到 `OUT_DIR` 以外的地方。
- **`Cargo.lock`**：
  - 共 936 個套件，915 個來自 crates.io，每個都有 checksum；其餘 21 個是專案內的路徑。
  - 沒有從 git 網址或其他套件庫抓的套件。
- **設定檔**：
  - `.cargo/config.toml` 設了 `global-min-publish-age = "7 days"`，新發布的套件版本要放 7 天才採用。
  - `deny.toml` 禁止來源不明的套件庫和 git 相依。
- **`third_party/` 的 patch**：
  - 89 個 patch 的新增程式碼都搜尋過危險呼叫，沒有可疑的地方。
  - `accesskit_windows` 拿原版逐行比對過，差異跟說明一致。
- **二進位檔**：repo 裡沒有 `.exe`、`.dll`、`.so`，只有圖片和 7 個 200 多 bytes 的測試用壓縮檔。
- **發布流程**（`.github/workflows/release.yml`）：
  - 在 GitHub 的機器上從原始碼編譯，簽章私鑰只有發布步驟拿得到。
  - 每個 exe 都附建置來源證明（attestation），第三方 action 都鎖定在 commit SHA。

## 值得留意（不是後門）

1. **官方 exe 不能逐位元組重現（中）**：只能用 `gh attestation verify arke.exe --repo Koimsurai/Arke` 確認它是 GitHub 從這個 commit 編出來的。
2. **作者端被入侵（中）**：官方版預設開自動更新，下次重開時會靜默安裝新版。作者帳號或 minisign 私鑰外洩，就能推送惡意更新。
3. **搜尋服務看得到整顆磁碟的檔名（中，設計取捨）**：開啟後，非管理員帳號也能查到整顆磁碟的檔名，包括沒權限進入的資料夾，只排除其他人的 `C:\Users\*`。多人共用電腦要注意。Linux 版會以使用者身分檢查權限，沒有這個問題。
4. **多人共用電腦的 COM 註冊（低，推論）**：全使用者安裝時，HKLM 的 COM 類別設了 `RunAs=Interactive User`。如果指向使用者自己能寫入的路徑，多人電腦上理論上有跨使用者的風險，但不能提權到系統管理員。
5. **Linux CI 的 rustup 安裝（低）**：用 `curl https://sh.rustup.rs | sh` 安裝，沒有核對雜湊。只影響 Linux 版。
6. **文件缺漏（低）**：`docs/system-changes.md` 沒寫到這兩點：
   - 「取代檔案總管」時，會結束一個短暫的 explorer 啟動程序。
   - SMB「記住」會把帳密寫入認證管理員。

## 沒有審查的範圍

- crates.io 上 915 個相依套件本身的程式碼。
- `gpui-pre*` 副本是不是「原版加上 patch」，沒有逐檔驗證。
- Linux `install.sh --package` 用到的另一個套件來源 repo。

## 建議用法

從自己的 fork 用 `cargo build --release --locked` 編譯，**不要用 `cargo xtask build`**，因為 xtask 會填入原作者的更新來源。這樣編出來的程式就是審查過的原始碼，也不會自動更新，上面第 1、2 點的風險就不存在了。
