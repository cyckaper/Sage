# Sage｜研究室執行助理

這是 `labkeeper.healsdesign.org` 的替代版本，核心流程為：

**貼上 Email／訊息 → Sage 判讀 → 回信草稿 → 行事曆 → 任務與派工 → 儲存案件 → 等待追蹤**

## 已完成

- Email、訊息、通知與會議筆記分析
- 需要教授確認的決策清單
- 摘要、寄件者意圖、重要度、期限與案件狀態
- 可直接編輯與複製的回信草稿
- 正式／友善／精簡／中英文快速改寫
- 承諾檢查
- 行事曆建議與 `.ics` 下載
- 後續任務、負責人、期限
- 案件、等待他人、任務三個視圖
- localStorage 自動儲存與 JSON 備份
- 手機版介面

## Netlify 部署

1. 將整個資料夾推送到 GitHub。
2. 在 Netlify 建立或連結網站，Publish directory 設為 `.`。
3. 到 **Site configuration → Environment variables** 新增：
   - `OPENAI_API_KEY`：您的 OpenAI API key
   - `SAGE_MODEL`：選填，預設 `gpt-5-mini`
4. 重新部署。
5. 將 `labkeeper.healsdesign.org` 的自訂網域指向新網站，或覆蓋現有 Netlify 專案。

## 安全原則

- API key 只放在 Netlify 環境變數，不寫入前端。
- Sage 不會自動寄信、建立 Google Calendar 或對外承諾；所有動作均由使用者確認。
- 案件與任務目前儲存在使用者瀏覽器，適合 MVP 驗證；正式多人版應改用登入與後端資料庫。

## 下一階段建議

1. Google OAuth：建立 Gmail 草稿與 Calendar 事件。
2. 團隊成員與派工通知。
3. 「等待他人」的逾期追蹤與 follow-up 草稿。
4. 案件附件及相關郵件串接。
5. 會議前 briefing、會議後紀錄與任務閉環。
