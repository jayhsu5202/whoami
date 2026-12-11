# whoami

**你跟每個 AI，都從自我介紹開始。**

`whoami` 是一個 Claude skill：用訪談研究你——五個問題起步，題數不限、跳過之後補、做到一半下次接續——寫出一份可攜、滾動更新的 Markdown 個人檔案。之後任何模型讀了它，給的建議就是寫給**你**的：你的時數、你的限制、你的技能能賣什麼、你的盲點。

[English](README.en.md) ｜ [看一份填好的範例](assets/example-profile.md) ｜ [變更紀錄](CHANGELOG.md)

![license](https://img.shields.io/badge/license-MIT-blue)
![version](https://img.shields.io/badge/version-0.2.0-green)
![works with](https://img.shields.io/badge/%E9%81%A9%E7%94%A8-Claude%20Code%20%7C%20Claude.ai%20%7C%20ChatGPT%20%7C%20Gemini-d97757)

---

## 一行裝好

把下面這段複製，貼給你的 AI 代理（Claude Code、Cursor、Codex 都可以），它會自己裝到對的位置：

> 幫我安裝這個 Claude skill：`git clone https://github.com/jayhsu5202/whoami.git ~/.claude/skills/whoami`
> 裝好後確認 `~/.claude/skills/whoami/SKILL.md` 存在，然後告訴我怎麼開始。

連字都不想打，就只丟這一條連結：

```
https://github.com/jayhsu5202/whoami
```

## 問題在哪

你已經跟新的聊天視窗自我介紹過一百次了。而且就算做了，回來的答案還是通用的——因為模型不知道你一週只能擠出八小時、不願意露臉、看到「建立個人品牌」五個字就關掉分頁。

通用建議不是錯，只是寫給別人看的。

## 你會拿到什麼

三個檔案。

**`profile.md`** —— 完整版，真相來源。開頭是判讀摘要，後面九個區塊（現在／目標／資源／能力／資產與變現／工作方式／表達／測驗／未整理素材）加一份證據附錄，每一行都指回你真正說過的話。

```markdown
## 0. 判讀摘要

- **執行完全依賴外部結構，「計劃性」只在意圖層成立。** `#E12` `#E13` `#E16`
  - > 對建議的意義：任何「靠自律」「養成習慣」的方案對他無效；能提供外部截止日的才有效。

## 3. 資源與限制

- **可投入時間**：接案 35 小時／週，自媒體最多再 8 小時 `[確認]` `#E6`
- **硬限制**：不能露臉；不接急件（晚上要顧小孩）`[確認]` `#E10`
```

**`profile.lite.md`** —— 由完整版產生的約 40 行精簡版，沒有證據、沒有真名。這是你平常貼給 AI 用的那份；兩份不一致以完整版為準。

**`profile.private.md`** —— 真名、財務、健康等敏感資料，只放本地，不要外流。

## 怎麼用：貼哪一份

| 情境 | 給什麼 |
|---|---|
| 平常問 AI、要規劃、要建議 | `profile.lite.md`（約 40 行，開頭已寫好怎麼讀它） |
| 要 AI 更精確、你想能核對 | `profile.md`（判讀摘要 + 證據附錄） |
| 只想分享一部分 | 只貼相關區塊，保留開頭那幾行讀法說明 |
| 要 AI 幫你建檔或更新檔案 | 什麼都不用貼，直接叫它用這個技能 |

貼的時候不必加解釋，檔案開頭已經寫好「給讀到這份檔案的 AI」。想更精準，補一句：

> 先告訴我：這份檔案裡哪些資訊你用得上、哪些缺了會影響品質，再開始。

## 安裝

### Claude Code

```bash
git clone https://github.com/jayhsu5202/whoami.git ~/.claude/skills/whoami
```

開一個新的 session，然後打 `/whoami`，或直接說「了解我」。

### Claude.ai、ChatGPT、Gemini

這些平台不載入 `SKILL.md` 格式，但內容是純文字，每個平台都有等價的位置。

| 平台 | 規則放哪 | 檔案放哪 |
|---|---|---|
| Claude.ai | Project instructions（方案有 Skills 就用 Skills） | 上傳成 project 檔案 |
| ChatGPT | Project → Instructions，或做成 Custom GPT | 上傳成 project 檔案 |
| Gemini | Gem 的指示欄位 | 附加到該 Gem |
| 其他 | 貼在對話開頭 | 需要時再貼 |

在 Claude Code 之外分兩種：只貼給 AI 看，用 `profile.lite.md` 就夠；要別的 AI **接續更新**，整包帶走——`SKILL.md`＋`references/`＋`assets/`＋`profile.md`。只給 SKILL.md 規則會殘廢一半，欄位定義與證據制都在 references 裡。

## 怎麼運作

**三種模式。** 動手之前先判斷自己在哪一種：

| 模式 | 何時 | 做什麼 |
|---|---|---|
| `build` | 還沒有檔案 | 引導式訪談 |
| `update` | 任務進行中冒出檔案沒有的資訊 | 就地寫回，一行回報，繼續原本的任務 |
| `apply` | 你要規劃或建議 | 讀檔，再回答 |

**三種深度。** 任何一層都可以停。

```
L0   5 題，約 10 分鐘      → 產出可用的精簡版
L1   各區補齊              → 含資產與變現、MBTI 測驗（可選）；可分多次、跨 session、跨工具接續
L2   單一主題深挖          → 只在有具體任務拉動時做

題數不限、跳過待補、滾動更新：答多少記多少，檔案永遠是目前答到的版本。
```

L0 是整件事的重點。它必須快速產出有用的東西，否則沒有人會填完。

## 讓它不一樣的兩條規則

大多數「關於我」的文件，是模型根據「你看起來像什麼樣的人」幫你寫的。結果就是一段讀起來很順、但完全是編出來的話。

`whoami` 改強制執行兩條規則。

**一、沒有來源的句子不存在。**

每一行都帶證據編號，指向一句原話、一份貼上的文件、或你實際做過的測驗。

```markdown
- **決策**：中等偏慢；要看到 2–3 個案例才敢定 `[確認]` `#E12`
```

指不到 `#E` 的行，直接刪掉——不是軟化、不是標「可能」。就是刪掉。

**二、推論不得從行為層跳到類型層。**

| 允許 | 禁止 |
|---|---|
| 「資訊不足時傾向暫緩」 | 「你是內向型」 |
| 「被要求在資訊不全時表態會不舒服」 | 「你是 INTJ」 |

類型標籤只有在實際施測後才會進檔案——可以貼你做過的結果，也可以讓技能用免費的 OEJTS 量表幫你測（32 題，可分次答）。記錄的是「測驗紀錄」：分數與強弱、施測日期、你自己的準確度評分、支持與矛盾證據。讀到「INTJ」的模型會開始講你的內心世界；讀到「2025-11 做的，自評 6/10，覺得計劃性那項不準」的模型不會。

## 它做不到什麼

誠實的界線，因為整件事的重點就是可信：

- **人格測驗是偏好參考，不是診斷。** 分數接近中間會標不確定，不硬判型；標籤不能拿來推論你沒說過的特質。
- **它會腐壞。** 一年沒更新的檔案比沒有更糟——它會讓下一個模型自信地講錯。有 `update` 模式，但用不用在你自己。
- **無法驗證成效。** 沒有辦法 A/B 測試「建議有沒有變好」。你會感覺有。那不是證據。
- **證據制有成本。** 幫每句話找來源，比自由發揮累。這就是取捨。

## 範例

[`assets/example-profile.md`](assets/example-profile.md) —— 一份填好的完整檔案，主角是虛構的接案設計師。那是驗收標準：你的產出長這樣，代表技能有用；讀起來像星座運勢，代表沒有。

## 檔案結構

| 檔案 | 用途 |
|---|---|
| `SKILL.md` | 入口：模式、規則、訪談協定 |
| `references/schema.md` | 欄位定義與信心標記 |
| `references/evidence.md` | 證據制與寫檔前自檢 |
| `references/interview.md` | 提問腳本與追問規則 |
| `references/mbti.md` | MBTI（OEJTS）施測流程與計分 |
| `references/handoff.md` | 把檔案交給其他 AI、打包搬移 |
| `assets/profile.template.md` | 完整版模板 |
| `assets/profile.lite.template.md` | 40 行精簡版模板 |
| `assets/profile.private.template.md` | 私密版模板（不外流） |
| `assets/example-profile.md` | 填好的範例 |

## 授權

MIT，見 [LICENSE](LICENSE)。例外：OEJTS 測驗題目為 CC BY-NC-SA 4.0，本倉庫不收錄題目全文，只引用來源連結，見 `references/mbti.md`。
