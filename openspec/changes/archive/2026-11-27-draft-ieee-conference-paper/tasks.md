# Tasks：draft-ieee-conference-paper

## 1. 骨架

- [x] 1.1 建立 `paper/main.tex`（IEEEtran conference）與 `sections/` 分章檔
- [x] 1.2 將 DIC3 `references.md` 已查證項目轉為 `paper/references.bib`

## 2. 內文

- [x] 2.1 Abstract＋Index Terms（承接 DIC3 `docs/06_abstract_ieee.md`）
- [x] 2.2 I Introduction（承接 `docs/03`，含研究問題與貢獻條列）
- [x] 2.3 II Related Work（承接 `docs/04`，含方法比較表）
- [x] 2.4 III System Design（承接八大模組 specs，含架構圖、公式、演算法、規則表）
- [x] 2.5 IV Evaluation Protocol（承接 `offline-evaluation` spec，含 C01–C10 表）
- [x] 2.6 V Expected Outcomes and Limitations、VI Conclusion

## 3. 驗收

- [x] 3.1 撰寫 `docs/01_paper_to_spec_mapping.md`
- [x] 3.2 以 grep 檢查本文無已完成語氣的實驗結果、無 [UNVERIFIED] 數字（見 `docs/validation_log.md`）
- [x] 3.3 `openspec validate draft-ieee-conference-paper --strict` 通過後 archive
- [ ] 3.4 （人工）在 Overleaf 編譯 PDF、確認頁數 ≤ 6、填寫作者
