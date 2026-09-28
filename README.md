# 01-環境設定 (AI Agent 環境建置與全域技能管理指南)

本專案彙整 AI Agent（Google Antigravity、Claude Code、OpenCode 等）在教學備課與行政自動化場景下的環境建置、MCP 伺服器連接指南以及全域技能設定。

## 目錄概覽

| 文件 | 說明 |
|---|---|
| [`00-環境建置.md`](./00-環境建置.md) | 基礎開發環境、`uv` 工具配置 |
| [`01-連接-NotebookLM.md`](./01-連接-NotebookLM.md) / [`03-notebooklm .md`](./03-notebooklm%20.md) | Gemini Notebook (NotebookLM) MCP 連接指引 |
| [`02-連接-Canva.md`](./02-連接-Canva.md) | Canva 遠端 MCP 連接與授權 |
| [`02b-連接-GitHub.md`](./02b-連接-GitHub.md) | GitHub CLI 與版本控制設定 |
| [`03-建立第二大腦-Obsidian.md`](./03-建立第二大腦-Obsidian.md) / [`04-第二大腦設定指南.md`](./04-第二大腦設定指南.md) | Obsidian 第二大腦筆記整合 |
| [`05-open-slide簡報工具.md`](./05-open-slide簡報工具.md) | open-slide 簡報工具建立指南 |
| [`05-sheets-gas .md`](./05-sheets-gas%20.md) | Google 試算表 ＋ GAS Web App 零複製後端架構 |
| [`06-安裝瀏覽器控制.md`](./06-安裝瀏覽器控制.md) | Playwright 與桌面/網頁自動化 |
| [`08-安裝生圖技能.md`](./08-安裝生圖技能.md) | AI 圖片生成技能建置 |
| [`09-外部工具連接指南.md`](./09-外部工具連接指南.md) | 外部 API 與服務連接決策地圖 |
| [`10-進階文件處理工具包.md`](./10-進階文件處理工具包.md) | 進階文件處理 Skill（macOS 適性、大表分析與 PDF 表格抽取） |
| [`11-Antigravity繁中套件設定.md`](./11-Antigravity繁中套件設定.md) | Antigravity 2.0 繁體中文本地化套件與 ASAR 注入設定 |
| [`AGENT_SETUP_教學檔案處理工具包.md`](./AGENT_SETUP_教學檔案處理工具包.md) | 教學檔案處理「核心工具包」規範 |

## 快速使用

- **Antigravity 規範**：請參閱 [`AGENTS.md`](./AGENTS.md)。
- **全域技能路徑**：`~/.gemini/config/skills/`
