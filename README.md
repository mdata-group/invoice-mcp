# 發票存摺 MCP

[![endpoint liveness](https://github.com/mdata-group/invoice-mcp/actions/workflows/endpoint-liveness.yml/badge.svg)](https://github.com/mdata-group/invoice-mcp/actions/workflows/endpoint-liveness.yml)

用 AI 唯讀查詢自己已歸戶的台灣電子發票，包括消費金額、品項與中獎狀態。英文名稱為 invos MCP。

> **前提**：你需要一個台灣「**發票存摺**」App 帳號，並在 App 內產生金鑰。沒有帳號無法使用本服務。
>
> **怎麼確認你符合條件**
>
> - 你有**台灣的電子發票載具** —— 註冊發票存摺需要它
> - 你的載具**已完成歸戶** —— 歸戶在 App 內設定，App 裡看得到目前狀態。沒歸戶就查不到發票資料，**那不是這個 MCP 壞掉**
> - 能在 App 內找到 **個人設定 › 隱私與通知 › 我的金鑰** —— 找不到這個入口，代表 App 需要更新
>
> **不符合怎麼辦？** 這道門檻無法繞過，也沒有公開 demo —— 沒有有效金鑰時，連工具清單都列不出來。
>
> - **在台灣、還沒用過發票存摺** → [下載發票存摺 App](https://invos.com.tw)，註冊後回到 [1. 拿金鑰](#1-拿金鑰)
> - **不在台灣** → 發票存摺是台灣專屬的消費者服務，目前沒有替代的取得方式。這個 repo 對你來說只能當作一個唯讀 MCP server 的實作參考。

---

## 1. 拿金鑰

在**發票存摺 App** 裡：**個人設定** › **隱私與通知** › **我的金鑰**

| 入口 | 建立 |
| --- | --- |
| <img src="docs/images/01-settings-entry.png" alt="個人設定 › 隱私與通知" width="300"> | <img src="docs/images/02-keys-list.png" alt="我的金鑰" width="300"> |

點「建立金鑰」後填兩個欄位：

- **名稱** —— 給自己看的標籤，最多 50 字
- **有效期限** —— **30 天 / 90 天 / 180 天** 三選一，建立後會顯示到期日

權限固定是**唯讀**，不能改。

建立完成後會顯示設定指令，選你的工具直接複製：

<img src="docs/images/03-save-key.png" alt="建立完成" width="300">

> ⚠️ **金鑰只會顯示這一次。** 離開這個畫面後就再也看不到，遺失只能重新建立一把。**先複製再關閉。**

- 金鑰以 `inv_` 開頭，**大小寫敏感**，請逐字複製、不要改動大小寫，也不要自行截斷或補字。
- 最多同時持有 **5 把**，可隨時在 App 內刪除；刪除後該金鑰立即失去存取權限，且無法復原。
- 這把金鑰是你發票資料的鑰匙。**不要** commit 進 repo、貼到聊天室、寫進 log。
- ⚠️ **公開外洩的金鑰可能被系統自動停用** —— 這不只是建議，是會實際發生的保護機制。

> 截圖：iOS，2026-08（App v7.43.2）。Android 入口位置相同，介面樣式略有差異。

## 2. 設定你的 AI 工具

### 請 AI 協助設定

把下面這段貼給你的 AI 工具，再依照指引完成設定。

> 請先閱讀 https://github.com/mdata-group/invoice-mcp#2-設定你的-ai-工具，確認我正在使用的 AI 工具和版本，再帶我設定發票存摺 MCP。請告訴我在哪個設定介面或終端機輸入金鑰，請勿要求我把金鑰貼進對話。設定完成後，先確認能列出兩個唯讀工具，再幫我查目前的發票期別。

### Claude Code

```bash
claude mcp add --scope user --transport http invoice-mcp \
  https://mdata-mcp.invos.com.tw/invoice/mcp \
  -H "Authorization: Bearer inv_你的金鑰"
```

> `--scope user` 是刻意加的 —— 不帶它的話，設定只綁在你**執行指令當下的資料夾**，換個資料夾開 Claude Code 就會 `/mcp` 看不到工具。這是最常見的雷。
> 已經踩到 → [`docs/troubleshooting.md`](docs/troubleshooting.md) 有一行自檢指令可以查出設定掛在哪。

### Codex CLI

在 Bash 或 Zsh 終端機貼上下方指令並執行。再貼上金鑰並按 Enter。輸入時畫面不會顯示金鑰。完成設定後，從同一個終端機啟動 Codex。

```bash
read -r -s INVOICE_MCP_TOKEN && export INVOICE_MCP_TOKEN && codex mcp add invoice-mcp --url https://mdata-mcp.invos.com.tw/invoice/mcp --bearer-token-env-var INVOICE_MCP_TOKEN
```

開啟新的終端機時，重新輸入並匯出金鑰即可。已新增的連線設定可從 `codex mcp list` 查看。

### ChatGPT Desktop

新增 MCP server 的入口與操作流程看官方說明 → <https://learn.chatgpt.com/docs/extend/mcp>

在「連接到自訂 MCP」畫面把類型切成**可串流 HTTP**，填這四格：

| 欄位 | 填什麼 |
| --- | --- |
| 名稱 | `invoice-mcp` |
| URL | `https://mdata-mcp.invos.com.tw/invoice/mcp` |
| 標頭 → 金鑰 | `Authorization` |
| 標頭 → 值 | `Bearer inv_你的金鑰` |

「持有者權杖環境變數」留空，存檔後重啟。兩個容易踩的地方：

- **「標頭」是左右兩格。** 左邊填 header 名稱 `Authorization`，右邊才填值。只填右邊會連不上。
- **`Bearer` 後面要有一個半形空格。** 少了空格會回 401。

查詢時 ChatGPT 會開啟 Work 面板執行工具，這是正常的。

> ⚠️ 這筆設定只存在**你這台電腦**，**不會**同步到 ChatGPT 手機版或網頁版。

### 其他工具能不能用？看兩個條件

不必查清單，你的工具只要能做到這兩件事，原則上就能連：

1. 以 **streamable HTTP** 連線到 MCP server
2. 帶上自訂的 **`Authorization: Bearer <你的金鑰>`** header

上面三個是**我們實測過**的。其他工具自行對照這兩個條件即可。

> ⚠️ 各家 client 的 MCP 支援每個月都在變，**我們不維護「支援／不支援」清單** —— 那種清單一定會過期，而過期的清單就是誤導。
>
> **你手上那個版本的實際介面才算數。** 看得到「streamable HTTP + 自訂 header」就試試看；找不到地方填 header，就是還沒支援到你的版本。

**Gemini CLI 使用者請注意**：Google 已於 2026-06-18 讓 Gemini CLI [停止服務個人帳號](https://github.com/google-gemini/gemini-cli/discussions/28017) —— Google AI Pro、Ultra 與免費方案都包含在內，**付費也無法繼續使用**。繼任者是 Antigravity CLI，我們**尚未實測**；若你接通了歡迎[開一張 issue](https://github.com/mdata-group/invoice-mcp/issues/new/choose)告訴我們。

## 3. 能做什麼

接上後你會看到兩個**唯讀**工具：

| 工具 | 用途 |
| --- | --- |
| `get_current_invoice_period` | 今天屬於哪個發票期別 |
| `list_invoices` | 取得某期別的原始發票清單（含品項、店家、中獎狀態） |

直接這樣問就行：

- 「我這期中獎了嗎？」
- 「我今年在便利商店花了多少錢？」
- 「上個月我買最多的是什麼？」

更多範例 → [範例 Prompt](docs/prompts.md)　｜　工具欄位詳表 → [MCP 工具詳表](docs/tools.md)

## 4. 隱私與資料範圍

1. **唯讀** —— 這兩個工具只能讀，**不能**刪除、捐贈或修改你的任何發票資料。建立金鑰時權限固定顯示為「唯讀」，沒有其他選項。
2. **只有你自己的資料** —— 金鑰對應單一帳號，拿不到任何其他人的發票。
3. **資料會送到你選的 AI 廠商** —— 查詢結果會進入你自己的 AI 工具，因此會傳送給該工具的模型供應商（例如 Anthropic、OpenAI、Google）。發票存摺不經手、也不負擔這段推理費用。**不想外流的發票，就別在該對話裡查詢它。**

金鑰的控制權在你手上：上限 5 把、**有效期限最長 180 天**（到期自動失效）、可隨時在 App 內刪除且立即生效。此外，**已公開外洩的金鑰可能被系統自動停用**。

## 5. 連不上？

最常見的三個原因：

1. **`/mcp` 看不到工具** —— 多半是 Claude Code 的資料夾 scope 問題，見 [設定你的 AI 工具](#2-設定你的-ai-工具) 的 scope 警告。
2. **401** —— 金鑰錯誤或已被刪除。注意**整個服務都需要金鑰**，沒有有效金鑰連工具清單都列不出來。
3. **期別被拒** —— 月份只能是偶數月。`11505` 無效，`11506` 才對（民國 115 年 5–6 月）。

完整除錯與一行自檢指令 → [疑難排解](docs/troubleshooting.md)

## 6. 用 Skill 協助查詢

完成 MCP 連線後，如果你的 AI 工具能載入 Agent Skills，可使用[發票查詢 Skill](skills/README.md)。Skill 會引導 AI 確認期別、讀完分頁和依日期篩選。也可以直接使用[查詢範例](docs/prompts.md)。

## 7. 問題回報

- 安裝或使用問題 → [開一張 issue](https://github.com/mdata-group/invoice-mcp/issues/new/choose)
- ⚠️ **回報時絕對不要貼上你的金鑰**（`inv_` 開頭那串）
- 安全性問題 → 見 [SECURITY.md](SECURITY.md)，**請勿**開公開 issue

本 repo 是官方安裝說明文件，**目前不開放外部 PR** —— 發現錯誤或有建議，請改開 issue，不用先 fork。

## 8. 授權

本 repo 的文件、Agent Skill、`server.json` 與設定範例以 [MIT](LICENSE) 授權 —— 歡迎轉載、翻譯、引用，請保留著作權標示。

`docs/images/` 內的截圖是**發票存摺 App 的產品介面**，著作權歸產品方，**不在 MIT 授權範圍內**，轉載請另行取得同意。

本 repo **不含服務端原始碼**。
