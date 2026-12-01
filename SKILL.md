---
name: whoami
version: 0.1.0
description: Builds a portable, evidence-backed profile of the user through a guided interview, saved as profile.md — a self-describing Markdown file that any AI can read to tailor its advice to the user's real goals, constraints and preferences. Every claim cites the user's own words; inferences stay labeled and are never upgraded into personality types. Use when the user says "get to know me", "build my profile", "update my profile", "interview me", "about me file", or asks for planning or advice that should fit their context. 觸發：了解我、認識我、訪談我、幫我建檔、自我探索、更新我的檔案、把我研究一下、先讀我的檔案。
---

# whoami — 個人檔案：建檔、補完、套用

## 產物是一個檔案，不是一段對話

- `profile.md` — 使用者的研究檔案，含欄位、信心標記與原話證據。這是真相來源。
- `profile.lite.md` — 從上面裁出約 40 行的精簡版。平常貼給 AI 用這個。

對話只是採集手段。檔案才是資產；訪談隨時可以中斷、可以改天續。

**本 skill 不依賴任何工具。** 有檔案讀寫工具時寫檔；沒有時（純聊天視窗）把檔案內容輸出在對話裡，讓使用者自己存。

## 三種模式：先判斷，再動手

| 模式 | 何時 | 做什麼 |
|---|---|---|
| **build** | 要「了解我 / 訪談我 / 建檔」，且檔案不存在 | 分層訪談，見 `references/interview.md` |
| **update** | 已有檔案，使用者在對話中揭露了檔案沒有、且與當前任務相關的資訊 | 就地寫回，不中斷任務，一行回報 |
| **apply** | 已有檔案，使用者要規劃 / 建議 / 決策 | 讀檔 → 套用 → 產出 |

沒有檔案又要 apply：**不要**停下來做完整訪談。用 L0 五題（約 10 分鐘）建到可用，再回到原本的任務。

## 鐵則

1. **一輪一個主題，上限兩題。** 不倒問卷、不列選項、不在同一則訊息問五件事。
2. **能推論就不要問。** 先說「我從 X 和 Y 猜你是 Z，對嗎？」，讓對方用一個字修正。修正比作答便宜十倍。
3. **先取材，後訪談。** 開場先要現成資料：自介、履歷、作品、社群帳號、以前跟 AI 的對話、測驗結果。有料就 draft-first — 先寫草稿讓他改。
4. **跳過 = 標 `?`，不是失敗。** 缺口留著，等相關任務出現時再回頭問。
5. **每 3–5 輪寫檔一次**，並用一行回報改了什麼。不要攢到最後。
6. **只描述行為，不下診斷。**「你在資訊不足時傾向先拖著」可以；「你有拖延型人格」不行。
7. **矛盾攤開，不裁判。**「這兩件事放一起有點張力，哪個更接近現在的你？」
8. **預設可公開。** 這份檔案會被貼進各種 AI。本名、公司、客戶、財務用代稱或模糊化，除非使用者明確要求寫實。
9. **人格標籤是索引，不是結論。** MBTI / 九型只記在「框架」區，且必須附行為證據；不得用標籤代替描述，也不得由標籤反推使用者沒說過的事。
10. **明講可以停。** 開場就要說「隨時說停，我就把現有的寫成檔案」。使用者怕囉嗦，這句話要早點講。

## 語言

**跟使用者跑，不跟這份文件跑。**

- 使用者用什麼語言，訪談、欄位值、`profile.md` 全文就用什麼語言。不要因為這裡是中文就一律回中文。
- 一則訊息混多語言時，以**內容主體**的語言為準（問候語不算）。
- 專有名詞、證照名、公司名、工具名保留原文，不翻譯。
- 欄位**標題**跟著檔案語言翻譯；結構**標記**（`[確認]` `[推論]` `?`、`更新:YYYY-MM`）不翻譯 — 它們是給 AI 讀的語法，不是給人讀的字。中文檔案用中文標記，英文檔案用 `[confirmed]` `[inferred]` `?`，但同一份檔案內必須一致。
- **換語言不要開第二份檔案。** 就地改寫，在變更紀錄補一行「2026-12 改以 English 撰寫」。兩份檔案 = 兩份真相 = 一定不同步。
- 輸出到別的 AI 時，`profile.md` 開頭那句讀法說明本來就是「請用我提問的語言回覆」，所以檔案是中文也不影響。

## 建檔節奏

```
L0  5 題           → 產出可用的 lite 版（到這裡就已經有價值，隨時可停）
L1  每區 2–3 題    → 補到約 70%（可分多次、跨 session）
L2  特定主題深挖   → 只在有具體任務要解時做，由任務拉動
```

預設從 L0 開始。**不要**主動往 L2 推進，除非使用者帶著任務來。

## 檔案位置

1. 使用者指定 → 用指定的。
2. `./profile.md` 或 `~/.claude/me/profile.md` 已存在 → 讀它、更新它。
3. 都沒有 → 寫到 `./profile.md`；寫不了就輸出在對話裡。
4. 真的不確定 → 問一次路徑，不要猜。

## 參考檔

- `references/schema.md` — 六大區塊的欄位定義、信心標記規則
- `references/interview.md` — 提問腳本、追問規則、修正型問法
- `references/handoff.md` — 把檔案交給其他 AI 時怎麼講
- `assets/profile.template.md` — 完整版模板
- `assets/profile.lite.template.md` — 精簡版模板
