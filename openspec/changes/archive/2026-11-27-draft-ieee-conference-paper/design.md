# Design：draft-ieee-conference-paper

## Context

來源是 DIC3 的 `docs/01`–`06`、`docs/references.md` 與 `openspec/specs/*`。系統尚未實作，因此論文類型定為 **system design + pre-registered evaluation protocol**（設計與預先登錄評估協議），不是實證論文。

## Decisions

1. **版型：** `\documentclass[conference]{IEEEtran}`。IEEEtran 是 Overleaf／TeX Live 內建類別，不需另外上傳 `.cls`。
2. **章節對應：** Introduction 依 DIC3 的 A–F 敘事改寫為英文段落（G–L 不再加標題，論文不顯示課程字母）；Related Work 依 M（方法分類）→ N（本文定位）→ O（比較表）組織；System Design 依八大模組合併為六小節。
3. **圖表只用「設計圖」，不用「結果圖」：** 架構圖以 TikZ 繪製（可在 Overleaf 直接編輯）；表格只放規則、案例與文獻比較，不放任何量測數字。
4. **數字政策：** 只使用 DIC3 `references.md` 中狀態為 ✅／✏️ 的數字；本專題暫定參數（8/2/2 週、P99、90%、10 次呼叫、seed 42）一律稱為 "pre-registered setting"。
5. **引用格式：** BibTeX＋`IEEEtran.bst`；bib key 保留 DIC3 的 A*/D* 編號（如 `A6_zhou2025`），方便回查。
6. **作者欄：** 使用 placeholder，由組員在 Overleaf 填寫，避免 AI 代填身分資訊。

## Risks

- 本機無 LaTeX 編譯器，第一次編譯在 Overleaf 進行；語法風險以保守套件（`cite`、`amsmath`、`graphicx`、`booktabs`、`tikz`、`algorithmic`）降低。
- 頁數：IEEE 研討會常見上限為 6 頁，初稿目標 5–6 頁。
