# SyncGate
結合 Python、Rclone、Systemd 及 pCloud 檔案同步方案說明文件
由於 rClone sync 對接 pCloud 同步數十萬檔案相當慢，要數小時才能完成，故利用 python 寫一個等效功能，排除上傳時間，取得檔案差異列表只需要幾分鐘。

python 程式由 AI 生成的。

---
以下是 AI 生成的

這是一份根據您提供的來源檔案所整理的 **Rclone pCloud 系統同步方案說明文件**。

### 一、 整體功能說明
本系統旨在透過 **Rclone** 工具，自動將本地目錄（`/files`）與 **pCloud** 雲端儲存空間（`my_pcloud_account:/rclone/files_sync`）進行同步。

系統核心採用 **Python 腳本** 處理同步邏輯，並結合 **Linux Systemd** 的服務與定時器功能，實現自動化運行的目標。其主要特點包括：
*   **排除特定檔案**：自動忽略日誌（.log）、備份（.bak）、暫存檔（.tmp）、系統回收筒（.Trash）以及 pCloud 的回收站（.recycle）內容。
*   **自動定時執行**：預設每 12 小時自動執行一次，並具備隨機延遲功能以分散系統負載。
*   **補行機制**：若系統在排定時間處於關機狀態，下次開機後會自動補執行錯過的任務。
*   **安全機制**：腳本支援「模擬執行（dry-run）」模式，防止誤刪檔案，而在 Systemd 正式環境中則會以「正式執行（confirm）」模式運作。

---

### 二、 各檔案功能說明

#### 1. 同步腳本 (`rclone_sync`)
這是系統的核心邏輯檔案，負責處理實際的檔案比對與同步動作。
*   **路徑設定**：定義本地端與雲端遠端的路徑。
*   **排除規則**：透過 `EXCLUDE_PATTERNS` 列表排除不需要同步的檔案樣式，如 `*.tmp` 或 `.Trash/**`。
*   **執行模式**：
    *   若執行時帶有 `confirm` 參數，則進行實際的檔案同步。
    *   若無參數，則預設為 `dry-run` 模擬模式，僅輸出預計執行的內容而不變動檔案。
*   **日誌記錄**：內建 `log` 函數，會在輸出中標註即時的時間戳記以便追蹤。

#### 2. 服務設定檔 (`rclone-sync.service`)
此檔案定義了 Systemd 該如何執行同步任務。
*   **執行命令**：設定執行路徑為 `/usr/local/bin/rclone_sync confirm`，確保每次自動觸發都是正式同步。
*   **依賴關係**：設定在網路連線（`network-online.target`）準備就緒後才啟動.
*   **服務類型**：採用 `oneshot` 模式，適合執行完畢後即結束的排程任務。
*   **執行權限**：預設以 `root` 身分執行。

#### 3. 定時器設定檔 (`rclone-sync.timer`)
此檔案負責控管同步任務的觸發時機。
*   **週期設定**：透過 `OnCalendar` 設定每 12 小時執行一次。
*   **隨機延遲**：`RandomizedDelaySec=30m` 會讓任務在 12 小時的區間內隨機延後最多 30 分鐘啟動，避免多個系統同時對雲端發出請求。
*   **持久性**：`Persistent=true` 確保錯過的排程會在下次開機後立即補執行。

---

### 三、 部署方式

請按照以下步驟完成系統部署：

1.  **部署腳本**：
    *   將 `rclone_sync` 內容存入伺服器的 `/usr/local/bin/rclone_sync`。
    *   賦予腳本執行權限：`chmod +x /usr/local/bin/rclone_sync`。
    *   *註：請確保腳本內的 `REMOTE` 與 `LOCAL` 路徑符合您的實際環境。*

2.  **部署 Systemd 設定檔**：
    *   將 `rclone-sync.service` 內容存入 `/etc/systemd/system/rclone-sync.service`。
    *   將 `rclone-sync.timer` 內容存入 `/etc/systemd/system/rclone-sync.timer`。

3.  **啟用定時器**：
    *   重新載入 Systemd 管理器：`systemctl daemon-reload`。
    *   啟用並啟動定時器：`systemctl enable --now rclone-sync.timer`。

4.  **驗證狀態**：
    *   檢查定時器狀態：`systemctl status rclone-sync.timer`。
    *   手動測試服務是否正常（立即觸發一次同步）：`systemctl start rclone-sync.service`。
    *   查看執行日誌：`journalctl -u rclone-sync.service`。
