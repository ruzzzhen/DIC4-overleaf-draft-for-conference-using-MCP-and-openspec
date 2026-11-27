# DIC4: IEEE Conference Draft using MCP and OpenSpec — Energy Detective

**Paper:** *Energy Detective: An Evidence-Grounded, Constrained-Planning AI Agent for Building Electricity Anomaly Investigation*
Ru-Zhen Hou, Chi-Hsun Tsai, Jui-Piao Chen, and Ping-Jung Shih — Department of Computer Science and Engineering, National Chung Hsing University

| File | Description |
|---|---|
| `paper.pdf` | Compiled IEEE conference draft (Overleaf, pdfLaTeX) |
| `main.tex` | Single-file LaTeX source (IEEEtran conference; bibliography embedded via `filecontents*`) |
| `openspec/` | OpenSpec 2.0.0 specs: 10 system capabilities (from DIC3) + `conference-paper` + `paper-toolchain`; archived changes and the open `prepare-camera-ready` change |

Status: proposal-stage paper (system design + pre-registered evaluation protocol). The agent has not been implemented and no experiments have been conducted.

Validate the specs: `openspec validate --all --strict`
