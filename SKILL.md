---
name: toeic
description: 加英文單字到使用者的 Anki TOEIC 牌組（自動產 Ava 發音 mp3 + KK音標 + 字根字首拆解 + 例句）。**最常見：使用者打 `/toeic <英文單字>`** — 例如 `/toeic ubiquitous`、`/toeic diligent, resilient, procrastinate`、`/toeic 把 mitigate, advocate 加進去`、`/toeic` + 一段英文文章請你挑生字。也接 natural-language trigger："加單字"、"幫我加 X 到 TOEIC"、"建單字卡"、"新增 anki 卡"、"add to my Anki"、"make a flashcard"。這是 anki-toeic-add skill 的短別名。
argument-hint: <英文單字1, 英文單字2, ...>
---

# /toeic — 加單字到 Anki TOEIC 的快捷指令

這個 skill 是 **`anki-toeic-add`** 的短別名。所有實際的工作邏輯（生 8 個欄位內容、自動產 Ava mp3、查重、推 AnkiConnect）都在 `anki-toeic-add` 那邊。

## 執行方式

讀完這個檔案後，**立刻去讀並執行** `anki-toeic-add` skill 的完整指令：

`C:\Users\bacon\.claude\skills\anki-toeic-add\SKILL.md`

把使用者打在 `/toeic` 後面的字（位於 ARGUMENTS）當作要加的單字列表。

## 解析 ARGUMENTS

- 一個字：`/toeic ubiquitous` → 加 `ubiquitous`
- 多個字（逗號分隔）：`/toeic ubiquitous, diligent, mitigate`
- 多個字（空白分隔）：`/toeic ubiquitous diligent`
- 中文導引混雜：`/toeic 把 mitigate, advocate 加進去` → 抽 `mitigate`、`advocate`
- 一段英文文章（>30 詞）：改為「挑出 5-10 個 TOEIC 等級的關鍵生字」模式，**先列出建議單字請使用者確認**，再批次加
- 空白：請使用者補單字

抽 token：regex `[A-Za-z][A-Za-z\-]*`；過濾常見導引詞（`toeic`、`anki`、`word`、`add`、`card`、`flashcard`、`make`、`create` 等）。

## 不需做的事

- 不要問「現在加嗎？」「先預覽嗎？」 — 給單字就直接做
- 不要 dry-run
- 重複的字會被 `anki-toeic-add` 自動跳過並回報，**不用先確認**
