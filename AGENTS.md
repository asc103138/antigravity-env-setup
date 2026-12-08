# 01-環境設定 - AGENTS.md

本檔案為本專案在 Antigravity 2 與各 AI Agent 協作環境下的主要規則與專案導航入口。

## 專案資訊
- **專案名稱**：01-環境設定（AI Agent 環境建置與全域技能管理指南）
- **專案用途**：彙整 Antigravity / Claude Code / AI Agent 各項環境建置指南、懶人包設定、MCP 與全域技能配置
- **主要工作目錄**：`/Users/tunyuan/opencode_0715/01-環境設定`
- **作業系統**：macOS (Apple Silicon / Darwin)
- **套件管理工具**：`uv` (Python 3.12 虛擬環境)、`npm` / `bun`
- **GitHub Repo**：`https://github.com/asc103138/antigravity-env-setup`（Public）

## Obsidian 關聯筆記
- **Vault 路徑**：`/Users/tunyuan/opencode_0715`
- **專案駕駛艙**：`/Users/tunyuan/opencode_0715/04-專案/01-環境設定-專案駕駛艙.md`

## 專案核心文件索引
- `00-環境建置.md`：基礎開發環境與 uv 設置
- `01-連接-NotebookLM.md` / `03-notebooklm .md`：Gemini Notebook (NotebookLM) MCP 連接
- `02-連接-Canva.md`：Canva 遠端 MCP 配置
- `02b-連接-GitHub.md`：GitHub CLI 登入與 Git 流程
- `03-建立第二大腦-Obsidian.md` / `04-第二大腦設定指南.md`：Obsidian 第二大腦與駕駛艙
- `05-open-slide簡報工具.md`：open-slide 現代化簡報產生
- `05-sheets-gas .md`：Google 試算表 ＋ GAS Web App 零複製後端
- `06-安裝瀏覽器控制.md`：Playwright 與瀏覽器控制
- `08-安裝生圖技能.md`：AI 生圖工作流程
- `09-外部工具連接指南.md`：外部工具與 API 連接指南
- `10-進階文件處理工具包.md`：進階文件處理 Skill（macOS 適性、Docling 全格式高速解析、PDF 表格抽取與 MinerU 極限解析）
- `11-Antigravity繁中套件設定.md`：Antigravity 2.0 繁體中文本地化套件與 ASAR 注入設定
- `AGENT_SETUP_教學檔案處理工具包.md`：教學檔案處理核心工具包規格指南

## 工作與安全規則
1. **語言規範**：所有溝通與註解一律使用繁體中文（台灣）。
2. **開工、記憶紀律與收工流程**：
   - **開工**：讀取 `AGENTS.md` 與 `handoff.md`（優先載入 `[x2]` 以上高頻 Lesson 行為教訓），檢查版本控制狀態 (`git status`)。
   - **開發中記憶紀律**：敲定技術選型或解決關鍵問題時，立即於 `handoff.md` 記錄「結論＋原因＋相關檔案」；踩坑或被糾正時，提煉為 `[xN]` Lesson 行為教訓（重複犯錯則累加次數）。
   - **收工**：將決策與教訓彙整至 Obsidian 駕駛艙，檢查 `git diff`，嚴禁無差別 `git add .`，只精準 Stage 本次相關異動。
3. **資安與隱私防線**：
   - 嚴格禁止 commit 或外流任何 API Key、Token、密碼、Firebase 服務憑證或個人隱私資料。
   - 學生資料僅記錄班級代號與座號，絕不儲存學生真實姓名。
4. **Python 環境隔離**：
   - 執行任何 Python 套件安裝或指令時，優先使用本機專用 `.venv` 或 `uv`，避免污染系統全域 Python。
5. **全域教材審查規範**：
   - 凡涉及生成考卷、學習單、教學簡報或教材，必須嚴格落實三階審查（第一階課綱版本門檻、第二階CLT與退回確認、第三階迷思診斷），通過自我檢測並隨附審查報告後始得輸出交付。
