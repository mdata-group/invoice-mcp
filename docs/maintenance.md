# 維運說明（給本 repo 維護者）

## 金鑰洩漏處理

使用者在 issue 或 PR 內貼出自己的金鑰（`inv_` 開頭）是**可預期的常見狀況**，不是意外。看到就照以下順序處理，不要拖：

1. **立刻讓該金鑰失效** —— 該使用者的金鑰在 App 內由本人管理，因此需請對方立即自行刪除；同時評估是否需要後端強制撤銷。
2. **編輯掉留言內容**，把金鑰改成 `inv_REDACTED`。GitHub 會保留編輯歷史，因此撤銷必須先做、不能只靠編輯。
3. **回覆對方**說明金鑰已失效，請在 App 內重新建立一把。

## 支援清單同步規則

「支援哪些 client」這件事同時出現在兩個地方：

- 本 repo `README.md` 的 [設定你的 AI 工具](../README.md#2-設定你的-ai-工具)
- App 內的設定教學頁（實作在內部 repo，追蹤見下）

**兩者必須同一個 sprint 內一起改。** 這是本 repo 與 App 內容唯一的重疊項，也是唯一會漂移的地方。

### ⚠️ 不要寫「不支援清單」

2026-08-18 的教訓：README 原本列了一張「不支援的工具」表，其中「ChatGPT 不支援自訂 MCP server」**在文件還沒公開前就已經是錯的** —— ChatGPT Desktop 的「連接到自訂 MCP → 可串流 HTTP」已提供 URL、持有者權杖環境變數與自訂標頭欄位。那句話源自 2026-06 的內部文件，且把「網頁版/App」擴大解釋成整個 ChatGPT。

各家 client 的 MCP 支援每個月都在變，**任何寫死的清單都會過期，而過期的清單就是誤導**。

→ 改為**給判斷條件**：能用 streamable HTTP + 能帶自訂 `Authorization` header，就能連。清單只保留「我們實測過的」，並註明以讀者手上版本為準。

**2026-08-19 更新：連「已知確實連不了的」那張表也砍了。** 原本留的兩列後來都被證實過期 —— Claude Desktop 的自訂 connector 已有 **Request headers** 欄位（[官方文件](https://claude.com/docs/connectors/custom/remote-mcp)，Anthropic 標為 beta、分批放行），Gemini 消費者版也有了 Spark 自訂 app（需 Spark 資格且限美國）。**負面斷言的維護成本最高、危害也最大**，因為它會直接叫使用者不要嘗試。往後只列實測過的，不列連不了的。

**App 內的設定教學頁仍寫著「ChatGPT⋯尚未支援」，這句話已由實測證明為錯**（2026-08-18 實測 ChatGPT Desktop 可用，設定方式已寫入 `README.md`）。**正確處置是把那句話刪掉，不是改成「已支援」** —— 改成後者等於承諾要永久追蹤第三方的支援狀態。該改動不在本 repo，需與 PM 確認文案（追蹤卡在內部 issue tracker）。

### ⚠️ 非必要不列舉 AI 工具名

上一條的另一面，同一個邏輯。判斷標準：**把工具名拿掉之後，讀者還知道這句適用於他嗎？**

- **還知道 → 具名是多餘的，拿掉。** 例：README 開頭原本寫「讓 Claude / Codex / Gemini 直接讀你的發票資料回答」，但同一句前面已經說「用你自己的 AI 工具」—— 列舉純屬重複，而且 Gemini CLI 停服時逼我們回來改了一次。
- **不知道了 → 具名在承載資訊，留著。** 例：「多半是 Claude Code 的資料夾 scope 問題」—— 拿掉會讓其他工具的使用者去找一個不存在的問題。

具名只該出現在兩種地方：**安裝指令**，以及**某工具特有的行為或坑**。其餘一律寫「你的 AI 工具」。

**封閉列舉改成舉例也算。** 隱私條款原本寫「（Anthropic／OpenAI／Google）」，已改為「（例如 Anthropic、OpenAI、Google）」—— 讀者可能用清單外的工具。

## 新 AI 工具相容性檢查

AI 工具推出與改版的速度很快。用下面的檢查清單決定新工具要不要寫進 README，不靠追新聞。

### 什麼時候檢查

- **每月一次**：重跑 README「設定你的 AI 工具」已列出的工具，確認步驟與畫面沒變。
- **觸發時**：連線的 AI 工具出現新名稱或佔比明顯增加，或有大廠 AI 產品在台灣上線。觸發來源是內部監控，不寫進本 repo。

### 檢查清單（每個工具約 30 分鐘）

用測試帳號的金鑰操作，不用個人金鑰。

1. 能不能新增遠端 MCP server？記下入口（網頁、App、桌面版）。
2. 支援哪些認證方式：`Authorization: Bearer` 自訂 header、API key 欄位，或只支援 OAuth。
3. 能不能列出工具，並成功查到一期發票。
4. 記下限制：地區、付費方案、邀請制、帳號類型。
5. 截圖，並在追蹤卡留一列結果：工具名稱、版本或日期、入口、認證方式、結果、限制。

### 決策規則

同時符合以下三項，才寫進 README 的安裝段落：

1. 檢查清單第 1 至 3 項全部通過。
2. 台灣的使用者可以使用。
3. 設定方式與已列出的工具不同，或連線佔比夠高。

不符合的工具不另外寫。使用者依 README 的判斷條件自行嘗試。依上方規則，不寫「不支援清單」。

README 安裝段落的工具有增減時，依「支援清單同步規則」一起更新 App 內的設定教學頁。

## 稱謂規則

對使用者說話一律用「**發票存摺**」或「**我們**」／「**本服務**」，**不要用「麻布」或法人名**。整份文件的讀者是發票存摺的使用者，突然出現另一個品牌名或法人名，讀者連不起來。

2026-08-19 的教訓：`README.md` 的隱私條款原本寫「麻布不經手、也不負擔這段推理費用」，是全 repo 唯一用「麻布」的地方（其餘一律「我們」／「本服務」），已改為「發票存摺不經手」。

例外只有 `LICENSE` 的 Copyright 行 —— 那一行的讀者是要轉載的人與法務，功能是指認權利人，必須寫**法人正式名稱**，不是品牌名。

## 內容 SoT 規則

- 本 repo 的 `README.md` 是安裝說明的**唯一 SoT**。
- 行銷 blog **不得抄錄安裝指令原文**，一律連回本 repo。抄過去就一定會漂移。
- `microservice/invoice_mcp/CLIENT-QUICKSTART.md` 已收斂為一行連結，不要在那裡重新長出內容。

## endpoint 變更

`.github/workflows/endpoint-liveness.yml` 每日檢查 endpoint 是否回 401。CI 轉紅時代表 endpoint URL 變更或服務異常 —— 先確認 URL，再同步更新 `README.md`、`docs/troubleshooting.md`、`server.json` 三處。

### ⚠️ 不要讓 endpoint 廣告 OAuth

2026-08-18 實測：三個 `/.well-known/oauth-*` 路徑都回 **404**，401 回應也**不帶** `WWW-Authenticate`。**這是靜態金鑰體驗正常運作的前提，不要「為了符合 MCP 規格」去補上。**

一旦補了任何一項，client 就會開始探測 OAuth —— Claude Code 會把明明連得上的 server 顯示成「需要認證」並跳出用不到的 OAuth 流程（[claude-code#17152](https://github.com/anthropics/claude-code/issues/17152)），使用者體驗直接退化。

## 關於 `server.json`

`server.json` 是官方 MCP Registry 的發布用 metadata。2026-12-07 已發布 `tw.com.invos/invoice-mcp` 1.0.0。[查詢目前版本](https://registry.modelcontextprotocol.io/v0.1/servers/tw.com.invos%2Finvoice-mcp/versions/latest)。

發布新版本前，先比對服務端 endpoint、認證方式與安裝指南，再用 `mcp-publisher validate server.json` 檢查。現有 namespace 用 `invos.com.tw` 的 apex DNS TXT 驗證。更新驗證時保留同一筆 record set 的其他 TXT 值。簽章私鑰由維護者保管。完成發布後，確認官方 API 顯示預期版本、`active` 及 `isLatest`。[官方網域驗證說明](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/authentication.mdx)。

### 下游目錄

- **Glama** 會同步官方 Registry 的遠端條目。認領 Hosted connector 後，可在 Test Profile 提供獨立測試帳號的唯讀金鑰。Glama 以該帳號執行工具探索及 TDQS 評分。測試帳號使用合成資料，金鑰到期前安排輪替。[Glama FAQ](https://glama.ai/mcp/faq)。
- **GitHub MCP Registry** 首次收錄需要人工審核。已送件。[收錄申請](https://github.com/github/github-mcp-server/discussions/1257#discussioncomment-20196526)。
- **Anthropic Connectors Directory** 有自己的公開目錄審核，需登入的遠端服務須使用 OAuth 2.0。現有 Bearer 金鑰用於相容的自訂連接器。[Anthropic 公開目錄政策](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy)。
- **GitHub topics** 供 GitHub 搜尋及分類。新目錄依當時的匯入或投稿流程推進。[官方 Registry 的下游匯入說明](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/registry-aggregators.mdx)。

## 連結規範

`.github/` 底下的連結**一律用絕對 URL**。issue 與 PR 模板會被渲染在 repo 之外的頁面（issue／PR 本文），相對路徑在那裡是相對 `https://github.com/mdata-group/invoice-mcp/` 解析的，`../../docs/x.md` 會爬到 `https://github.com/mdata-group/docs/x.md`。

2026-08-18 的教訓：`ISSUE_TEMPLATE/install-problem.md` 的「我已經跑過疑難排解的自檢指令」曾用 `../../docs/troubleshooting.md`，導致**每一張用該模板開出來的 issue，那個連結都是死的** —— 而它正是使用者自助分流的唯一入口。同目錄的 `config.yml` 一直是對的（絕對 blob URL），所以同一個目錄裡並存過兩種連結基準。

repo 內的 `README.md`、`docs/`、`skills/` 之間用相對路徑即可，那些檔案只在 repo 內被瀏覽。

## 截圖規格

換圖時照這五條，否則會出現三張尺寸不一的圖：

1. **來源檔寬度 600px**（`sips --resampleWidth 600`）。iPhone @3x 原檔是 1206px，直接放會超出需求三倍。
2. **顯示寬度一律鎖 300px**，用 `<img src="..." alt="..." width="300">`，不要用 `![]()` 語法。300px 是單張的寬度，兩欄表格內並排合計約 600px。
3. **不鎖寬度的後果**：`![]()` 的獨立圖片會撐滿 README 內容寬（約 830px），1:2.17 的手機截圖會渲染成約 1800px 高 —— 一張圖佔兩個螢幕，把安裝指令推到很後面。2026-08-18 的 `03-save-key.png` 就是這樣。
4. **檔名 `NN-用途.png`**，兩位數序號照閱讀順序。
5. **alt 用中文描述操作路徑**（例如「個人設定 › 隱私與通知」），不要用檔名或「screenshot」。

換圖後確認「1. 拿金鑰」末尾的截圖註記仍正確。註記只寫平台，不寫日期與 App 版本：版本號一定會過時，留著反而讓讀者以為畫面不對。

## 刻意不做的事

2026-08-18 對標 34 個熱門專案（高星 MCP server、需自備憑證的 MCP server、面向消費者的開發者工具、非英語專案四層各約 9 個）的實測普及率。下面每一項都**低於 50%**，也就是不是慣例，因此刻意不做。

**看到這節請不要「順手補齊」。** 空目錄、只有 header 的 CHANGELOG、罐頭 CODE_OF_CONDUCT 會讓專案看起來像抄模板；說得出「知道有這些慣例、也知道普及率、並且說得出為什麼不做」才是有人在管。

| 項目 | 普及率 | 不做的理由 |
| --- | --- | --- |
| `CODE_OF_CONDUCT.md` | 8/34 = 24% | 維護者只有內部團隊，且不收外部 PR |
| `CHANGELOG.md` | 12/34 = 35% | 改用 GitHub Release notes |
| `examples/` 目錄 | 3/34 = 9% | 只有兩個工具，範例已全在[範例 Prompt](prompts.md) |
| demo GIF | 7/34 = 21% | 沒有金鑰連 `tools/list` 都回 401，無法錄不含真實發票的公開試玩 |
| 教學影片 | 4/34 = 12% | 同上，且截圖已足夠說明 App 內取金鑰流程 |
| FAQ 章節 | 3/34 = 9% | 內容已落在[疑難排解](troubleshooting.md) |
| `docs/` index | 9/20 = 45% | 只有 4 個檔，README 已直連全部 |

同一批統計裡**確實過半、而我們照做**的：LICENSE 88%、標題層級無跳級 85%、badge 79%、issue template 53%。

### `CONTRIBUTING.md`：唯一過半而我們刻意不做的

普及率 18/34 = 53%，過半。但我們**不收外部 PR** —— 做一份 `CONTRIBUTING.md` 會直接暗示歡迎貢獻，是誤導。

所以只取「協作政策要前置可見」這一半、不取「新增檔案」那一半：政策一行寫在 `README.md` 的「問題回報」章節。

2026-08-19 之前這條政策只寫在 `.github/pull_request_template.md` 的 HTML 註解裡 —— 那只有**已經 fork 完、改完、正要按下開 PR** 的人才看得到，等於把政策放在成本已經付出之後。兩處措辭要一致，改一邊記得改另一邊。

GitHub 的 community profile 會因此永遠顯示 `contributing: ✗`，那是預期的，不要為了那個勾去補檔案。（同一份 profile 的 `issue_template: ✗` 是誤判 —— 它只認舊式的單一 `.github/ISSUE_TEMPLATE.md`，不認我們用的目錄式。）

反過來，我們有兩項是慣例外的自訂風格，留著但知道自己在偏離：**章節編號** 1/34 = 3%（安裝指南用序號幫讀者定位，但交叉引用一律走 anchor、不綁號碼，見上方「連結規範」）、**疑難排解拆檔** 1/34 = 3%（README 維持索引角色）。
