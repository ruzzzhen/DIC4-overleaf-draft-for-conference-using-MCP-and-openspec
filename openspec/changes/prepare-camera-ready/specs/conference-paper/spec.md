# Spec Delta：conference-paper（camera-ready）

## MODIFIED Requirements

### Requirement: Proposal-stage honesty
論文中的每個實驗結果 SHALL 來自 `outputs/<run_id>/` 已保存的執行紀錄，並在附錄或補充資料標示 run_id；尚未取得的結果 MUST 以 expected 或 target 表述，MUST NOT 以完成式呈現。

#### Scenario: Result without run record
- **WHEN** 結果表中某數字找不到對應 run_id
- **THEN** 論文不通過驗收

#### Scenario: Result with run record
- **WHEN** 結果表的 B1 MAE 對應到已保存的 run_id 與資料版本
- **THEN** 該數字可以完成式呈現

#### Scenario: Fabricated result table
- **WHEN** 論文出現 B1 的 MAE 或 Agent 成功率，但沒有對應的 run_id
- **THEN** 論文不通過驗收，須刪除或改為 target

#### Scenario: Status statement present
- **WHEN** 仍有部分實驗（例如三組比較）尚未完成
- **THEN** Abstract 與 Conclusion 明示哪些結果仍為 expected
