# Proposal：prepare-camera-ready（刻意未封存）

## Why

目前論文是 proposal 階段初稿。完成 DIC3 `implement-mvp-agent` 的實作與實驗後，論文需改寫為含實證結果的 camera-ready 版本。此 change 保持開啟，作為期末任務。

## What Changes

- 以實際實驗結果取代 V 節的 expected outcomes，新增 Results 章節、結果表與圖。
- 移除 "no experiments have been conducted" 聲明，改為實際限制討論。
- 依目標研討會的 CFP 調整頁數、匿名化與版權聲明。

## Capabilities

### New Capabilities
無。

### Modified Capabilities
- `conference-paper`：放寬 "Proposal-stage honesty"，改為「結果必須來自已保存的 run 紀錄」。

## Impact

`paper/sections/*`；依賴 DIC3 `implement-mvp-agent` 完成。
