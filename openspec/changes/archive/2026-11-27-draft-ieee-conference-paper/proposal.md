# Proposal：draft-ieee-conference-paper

## Why

DIC3 把 Energy Detective 提案重構成 OpenSpec 規格與中文提案文件，但它還不是可以投稿的論文格式。DIC4 要求在 Overleaf 上產出 IEEE 研討會論文初稿。本 change 把 DIC3 的 Abstract、Introduction、Related Work、八大模組規格與評估協議，轉寫成一份 IEEEtran conference 格式的英文初稿，並以規格約束「proposal 階段不得出現實驗結果」。

## What Changes

- 新增 `paper/`（Overleaf 專案根目錄）：`main.tex`、`sections/*.tex`、`references.bib`。
- 章節：Abstract＋Index Terms、I Introduction、II Related Work、III System Design、IV Evaluation Protocol、V Expected Outcomes and Limitations、VI Conclusion、References。
- 新增 `docs/01_paper_to_spec_mapping.md`：每一節 ↔ DIC3 來源文件 ↔ OpenSpec capability。

## Capabilities

### New Capabilities
- `conference-paper`：IEEE 研討會論文初稿的內容與格式契約。

### Modified Capabilities
無（10 個系統 capability 只被引用，不修改）。

## Impact

新增 `paper/` 與 `docs/01_paper_to_spec_mapping.md`；不影響 `openspec/specs/` 既有系統規格。
