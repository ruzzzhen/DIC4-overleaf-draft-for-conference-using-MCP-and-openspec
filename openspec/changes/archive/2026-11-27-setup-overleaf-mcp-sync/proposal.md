# Proposal：setup-overleaf-mcp-sync

## Why

DIC4 要求「using MCP」：論文要能讓 AI agent 透過 MCP 讀寫 Overleaf 專案，而不是手動複製貼上。同時 OpenSpec 規格必須放在 GitHub。需要一個可重現、可稽核的工具鏈，讓 Overleaf、GitHub 與本機 OpenSpec 指向同一份 LaTeX 原始碼。

## What Changes

- 新增 `docs/00_mcp_overleaf_workflow.md`：MCP 角色、三條可行同步路徑、設定步驟與安全注意事項。
- 新增 `.mcp.json.example`：Claude Code 的 Overleaf MCP server 設定範本（不含任何憑證）。
- 新增 `.gitignore`：排除 LaTeX 編譯產物與憑證檔。

## Capabilities

### New Capabilities
- `paper-toolchain`：Overleaf／MCP／GitHub 同步與憑證管理的行為契約。

### Modified Capabilities
無。

## Impact

只新增文件與設定範本；不影響論文內容與系統規格。
