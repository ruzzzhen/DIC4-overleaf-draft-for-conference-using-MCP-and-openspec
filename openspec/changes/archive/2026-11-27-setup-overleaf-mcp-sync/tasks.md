# Tasks：setup-overleaf-mcp-sync

## 1. 文件與範本

- [x] 1.1 撰寫 `docs/00_mcp_overleaf_workflow.md`（MCP 角色、路徑 A/B/C、步驟）
- [x] 1.2 建立 `.mcp.json.example`（只用環境變數占位，不含 token）
- [x] 1.3 建立 `.gitignore`（LaTeX 產物、`.mcp.json`、`.env`）

## 2. 驗收

- [x] 2.1 `openspec validate setup-overleaf-mcp-sync --strict` 通過後 archive
- [ ] 2.2 （人工）擇一路徑把 `paper/` 匯入 Overleaf，並在 README 填上 Overleaf 專案連結
