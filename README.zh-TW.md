<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <strong>繁體中文</strong> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Antigravity ACP bridge

一個相容 OpenAI Responses 的客戶端與現有 Google Antigravity ACP 安裝之間的本地介面卡。它是一個獨立專案，並非 Google 或 OpenAI 的官方產品。你需要提供上游可執行檔案、你自己的授權登入憑證以及本地生成的橋接令牌；本倉庫不包含可執行檔案、賬戶憑證、訂閱資訊或私有配置。

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

該橋接服務支援流式與非流式響應請求、模型列表、客戶端工具呼叫、影象去重以及上下文壓縮。當 ACP 的文字預算被耗盡時，它會優先處理首個任務、最新的使用者訊息及近期歷史記錄，並標記被省略的內容。它會拒絕過大的最新使用者訊息，而不是將其靜默丟棄。它還能識別特定的 ACP 中斷情況，並可在現有截止時間內重試一次。對於傳輸較慢的流式請求，它會發出 `response.in_progress` 事件以便相容客戶端保持連線；這些事件並不能保證上游傳輸進度。

## 安全邊界

- HTTP 監聽器僅接受迴環地址，模型端點需要 bearer token。持有該 token 的其他程序可以使用它。
- 預期的 SHA-512 會鎖定配置的 `agy` 可執行檔案。雜湊只能確認檔案是否與給定摘要匹配；在設定之前，請使用可信來源驗證可執行檔案和摘要。
- ACP 執行時是隔離的；原生 ACP 工具已禁用，許可權請求已被取消，原生工具呼叫更新會中止請求。客戶端工具仍可在客戶端自身的許可權下執行。
- 賬戶、速率限制、可用性、區域訪問許可權以及可接受使用情況均由上游提供商決定。本專案無法保證這些事項。

在啟用遠端訪問之前，請檢視[安全說明](docs/security.md)以及可選的[SSH與網路設計](docs/ssh-and-network.md)。

## 快速入門

要求：Python 3.9 或更高版本、可正常執行的 Antigravity ACP 可執行檔案以及已授權的原生登入。模型 ID 僅在您的上游賬號提供時可用。該橋接工具無需任何 Python 包。

1. 驗證上游二進位制檔案，並從可信來源獲取其預期的 SHA-512 值。然後建立一個**新的**私有目錄（現有路徑絕不會被覆蓋）：

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

在 Windows 上，使用 `py -3` 和 `agy.exe` 的路徑，在 PowerShell 中執行相應的命令。要選擇新位置，新增 `--root /path/to/new-dir`。該指令碼會列印配置路徑，但從不列印生成的令牌。

2. 使用該路徑驗證並啟動橋接服務：

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

包含空格的引用路徑。預設 URL 為 `http://127.0.0.1:18045`；`GET /health` 為未認證訪問，而 `/v1/models` 和 `/v1/responses` 則需要 `auth_token.txt` 中的令牌。請保持配置目錄私密。

3. 使用 `http://127.0.0.1:18045/v1` 和 bearer 令牌連線 Responses 客戶端。一個隔離的 Codex 示例位於 [docs/codex.md](docs/codex.md)。可選的 CC Switch 輔助工具可以修改本地提供商資料；在使用其啟用命令之前，請審查並備份您的配置。

## 測試

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

測試使用模擬 ACP 可執行檔案和迴環 HTTP 伺服器；無需上游登入。Windows 使用 `py -3 -B -m unittest ...`。可選的路由器守衛在其目錄中設有獨立的、隔離的測試套件。

## 侷限性

該介面卡是子集實現，並非完整的 Responses API。模型可用性和 ACP 行為可能會發生變化。影象歷史在 20 MiB 預算內去重處理，被省略的影象會在上下文中予以標記。請求體限制為 64 MiB。長文字歷史在傳送前會被壓縮，因此對於較舊的細節，模型可能需要新的摘要或檔案引用。記憶體中的 `previous_response_id` 快取是程序區域性的，重啟後不會保留。

上游 ACP 可執行檔案及此橋接工具並不附帶生產支援承諾。在與現有安裝整合之前，請審查更改、保護本地檔案並使用獨立工作區。
