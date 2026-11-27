# paper-toolchain Specification

## Purpose
定義論文原始碼在本機、GitHub 與 Overleaf 之間的同步方式，以及 AI agent 透過 MCP 編輯論文時的紀錄與憑證管理規則。

## Requirements

### Requirement: Overleaf-ready project root
`paper/` SHALL 可直接作為 Overleaf 專案根目錄：主檔為 `main.tex`，所有 `\input` 與 `\bibliography` 皆使用相對路徑，且不依賴 Overleaf 未內建的套件或本機檔案。

#### Scenario: Zip upload
- **WHEN** 將 `paper/` 壓縮後以 Overleaf「Upload Project」匯入
- **THEN** Overleaf 自動選定 `main.tex` 為主檔並可編譯，不需額外上傳檔案

### Requirement: Single source of truth for LaTeX
GitHub repo 中的 `paper/` SHALL 為論文原始碼的唯一來源；Overleaf 的修改 SHALL 透過 Git（Overleaf GitHub 同步或 Overleaf Git remote）回寫，MUST NOT 長期維持兩份手動複製的版本。

#### Scenario: Edit made in Overleaf
- **WHEN** 組員在 Overleaf 修改 Introduction
- **THEN** 該修改經由同步進入 GitHub 的 commit 歷史

### Requirement: MCP-mediated editing
AI agent 修改論文時 SHALL 透過 MCP server（Overleaf MCP 或本機檔案系統／Git 工具）以結構化工具呼叫讀寫，並保留 commit 紀錄；每次 AI 修改 SHALL 記錄於 `docs/prompts_log.md`。

#### Scenario: Agent edits a section
- **WHEN** agent 透過 MCP 更新 `sections/related_work.tex`
- **THEN** 產生一個可檢視 diff 的 commit，且 prompts_log 有對應紀錄

### Requirement: No credentials in repository
Overleaf Git token、GitHub token 與專案 ID 以外的帳號資訊 MUST NOT 提交到 repo；MCP 設定 SHALL 以環境變數提供憑證，repo 只保留 `.mcp.json.example`。

#### Scenario: Token leak check
- **WHEN** 執行 `git grep -i token` 檢查已提交內容
- **THEN** 只出現環境變數名稱與文件說明，沒有實際 token 值

### Requirement: Build artifacts excluded
LaTeX 編譯產物（`*.aux`、`*.log`、`*.bbl`、`*.blg`、`*.out`、`*.synctex.gz`）SHALL 被 `.gitignore` 排除；最終 PDF 可由 Overleaf 下載後另行附上。

#### Scenario: Clean commit
- **WHEN** 在本機編譯後執行 `git status`
- **THEN** 編譯產物不出現在未追蹤檔案中
