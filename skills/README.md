# 發票查詢 Skill

先依照[官方安裝指南](../README.md#2-設定你的-ai-工具)連接發票存摺 MCP。再依你的 AI 工具說明，載入要用的 Skill 資料夾。

| Skill | 用途 |
| --- | --- |
| [`invoice-mcp`](invoice-mcp/) | 查詢中獎狀態、月支出與消費品項 |
| [`winning-guard`](winning-guard/) | 中獎守門員：檢查有沒有中獎、獎金、領獎期限與領法，並協助判斷中獎通知信的真假 |

完成後可用[查詢範例](../docs/prompts.md)測試。各 Skill 的固定測試題：[`winning-guard`](../docs/skills/winning-guard/tests.md)。查詢會使用你已授權的唯讀連線。
