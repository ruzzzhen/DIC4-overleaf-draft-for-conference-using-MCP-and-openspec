# conference-paper Specification

## Purpose
定義 Energy Detective IEEE 研討會論文初稿的格式與內容契約：IEEEtran 版型、章節順序、單段摘要、proposal 階段不得出現實驗結果、數字與引用可追溯，以及設計章節可對應回系統規格。

## Requirements

### Requirement: IEEE conference template
論文 SHALL 以 `\documentclass[conference]{IEEEtran}` 撰寫，雙欄排版、英文本文，並以 BibTeX 搭配 `IEEEtran` 參考文獻格式輸出。

#### Scenario: Template check
- **WHEN** 審閱者打開 `paper/main.tex`
- **THEN** 第一個指令為 `\documentclass[conference]{IEEEtran}`，且 `\bibliographystyle{IEEEtran}` 存在

### Requirement: Required sections in order
論文 SHALL 依序包含 Title、Abstract、Index Terms、Introduction、Related Work、System Design、Evaluation Protocol、Expected Outcomes and Limitations、Conclusion、References。

#### Scenario: Section order
- **WHEN** 依序讀取 `main.tex` 的 `\input` 指令
- **THEN** 章節順序與本需求一致，沒有缺漏

### Requirement: Single-paragraph abstract without citations
Abstract SHALL 為單段、約 150–250 個英文字，MUST NOT 含有引用或縮寫未定義的數學符號，並緊接 Index Terms。

#### Scenario: Citation in abstract
- **WHEN** Abstract 中出現 `\cite`
- **THEN** 論文不通過驗收

### Requirement: Proposal-stage honesty
由於系統與實驗尚未執行，論文 MUST NOT 以完成式陳述任何實驗結果，MUST NOT 含有量測結果的圖表；所有成效 SHALL 以 expected、target 或 planned 表述，並在 Abstract 與 Conclusion 各明示一次 "no experiments have been conducted"。

#### Scenario: Fabricated result table
- **WHEN** 論文出現 B1 的 MAE 數值或 Agent 成功率數值
- **THEN** 論文不通過驗收，須刪除或改為 target

#### Scenario: Status statement present
- **WHEN** 審閱者讀 Abstract 與 Conclusion
- **THEN** 兩處都看到尚未執行實驗的明示

### Requirement: Traceable numbers and references
本文中每個外部數字 SHALL 有 `\cite` 且對應 DIC3 `docs/references.md` 中已查證（✅／✏️）的條目；[UNVERIFIED] 條目 MUST NOT 出現在本文或 `references.bib`。

#### Scenario: Unverified item excluded
- **WHEN** 檢查 `references.bib`
- **THEN** 不含「商業建築浪費 5–30%」或 ASHRAE Guideline 14 門檻之類未查證來源

### Requirement: Design traceable to specs
System Design 與 Evaluation Protocol 的每一小節 SHALL 對應至少一個 `openspec/specs/` capability，對應關係記錄在 `docs/01_paper_to_spec_mapping.md`。

#### Scenario: Reviewer traces a claim
- **WHEN** 審閱者想確認論文中「單次計畫修正」的出處
- **THEN** 能從對照表找到 `planner-reasoning` 的 "Single plan repair" requirement

### Requirement: No overclaiming
論文 MUST NOT 宣稱設備故障診斷、已驗證節電量、演算法首創或「首個」系統；deviation SHALL 與 savings 明確區分。

#### Scenario: Savings wording
- **WHEN** 本文把相對基準的偏離量稱為 energy savings
- **THEN** 論文不通過驗收
