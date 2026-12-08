# 交接紀錄 (Handoff) - 2026-12-08（含歷史脈絡）

## 1. 近期完成事項
### 2026-12-08
- **全域生圖設定鎖定為 Antigravity 內建生圖**：
  - 排查確認 `~/.openai.env` 之 OpenAI API Key 餘額耗盡（HTTP 429 `credit_balance_exhausted`）。
  - 新增全域強制規則 `~/.gemini/config/rules/image-generation-protocol.md`，明訂所有專案與技能一律使用 Antigravity 內建生圖（`image-generator` / `generate_image`），禁止呼叫 `draw.py` 或 OpenAI Images API。
  - 同步更新 `~/.gemini/config/skills/antigravity-draw/SKILL.md` 與 `~/.gemini/config/skills/html-slide-builder/SKILL.md`。
- **最佳化全域專案生命週期技能 (`antigravity-workflow`)**：
  - 透過 RDQ 需求訪談對齊規格，吸納 `rohitg00/agentmemory` 的記憶紀律，於 `~/.gemini/config/skills/antigravity-workflow/SKILL.md` 新增「開發中即時決策紀錄」與「事實（Fact）vs Lesson 行為教訓（`[xN]`）」雙軌機制。
  - 同步更新本專案 `AGENTS.md` 與 `handoff.md` 作為標準示範模板。
- **完成專案初始化與 GitHub 公開儲存庫關聯**：
  - 建立 Obsidian 駕駛艙：`04-專案/01-環境設定-專案駕駛艙.md`。
  - 關聯遠端公開儲存庫：`https://github.com/asc103138/antigravity-env-setup.git` (`origin`)。

### 2026-10-04（歷史紀錄保留）
- **PDF 解析問題分析與技術選型**：
  - 深度解析 `github/awesome-copilot` 內之 `convert-pdf-to-md`（MarkItDown + PyMuPDF），確認其無法根本解決「圖片文字丟失（無 OCR）」與「圖文錯位（圖片全置於文末）」的問題。
  - 調研評估 `opendatalab/mineru` (MinerU / Magic-PDF v4.0)，確認其具備原生深度學習版面分析、In-line 圖文原位對齊、表格與 LaTeX 公式還原，以及 OCR 模式。
  - 調研評估 `docling-project/docling` (IBM Research)，確認其具備全格式支援（PDF/Word/PPT/Keynote/Pages）、TableFormer 高速表格抽取、輕量化架構與原生 MCP Server 支援。
- **MinerU (v4.0.10) 環境建置與全域設定**：
  - 使用 `uv tool install --python 3.12 mineru` 完成隔離式全域 CLI 安裝（`mineru-kit`、`mineru`）。
  - 配置 `~/.mineru/config.yaml` 啟用 Apple Silicon MPS 硬體加速 (`device-mode: mps`)。
  - 建立全域技能：`~/.gemini/config/skills/antigravity-mineru/SKILL.md`。
- **Docling (v2.133.0) ＆ Docling MCP Server 建置**：
  - 使用 `uv tool install "docling-mcp[local]"` 安裝本地全功能 MCP Server (`docling-mcp-server`)。
  - 使用 `uv tool install docling` 安裝命令列工具 (`docling`)。
  - 於 `~/.gemini/antigravity/mcp_config.json` 註冊 `docling` MCP 伺服器（模式：`stdio conversion`）。
  - 建立全域技能：`~/.gemini/config/skills/antigravity-docling/SKILL.md`。
- **線上版本同步**：
  - 將 `antigravity-mineru` 與 `antigravity-docling` 技能同步至 GitHub 線上庫：
    - `asc103138/dotfiles` (master)
    - `asc103138/teaching-toolkit` (main)
- **專案結構盤點與規則補強**：
  - 同步更新 `10-進階文件處理工具包.md`，納入「Docling（一級主力）＋ MinerU（二級極限）」雙軌解析矩陣。
  - 更新 `AGENTS.md` 與 `README.md`，同步補強全域教材審查規範與雙軌工具索引。

## 2. 即時決策紀錄（Fact：結論＋原因＋檔案）
- [2026-12-08] **全域生圖鎖定使用 Antigravity 內建生圖，停用 OpenAI `draw.py` 路線** — `~/.openai.env` 的 OpenAI API 帳戶預付額度已歸零（`credit_balance_exhausted`），改為全域強制使用免外部金鑰的 Antigravity 內建生圖（影響檔案：`~/.gemini/config/rules/image-generation-protocol.md`、`~/.gemini/config/skills/antigravity-draw/SKILL.md`、`~/.gemini/config/skills/html-slide-builder/SKILL.md`）
- [2026-12-08] **採用純文字零依賴方案最佳化 `antigravity-workflow`** — 本機僅使用 Antigravity 單一工具，無需常駐 `agentmemory` 背景 Daemon 與 MCP，直接將記憶紀律內化進 Markdown 模板維護成本最低（影響檔案：`~/.gemini/config/skills/antigravity-workflow/SKILL.md`、`AGENTS.md`、`handoff.md`）
- [2026-10-04] **文件解析採用「Docling 一級主力＋MinerU 二級極限」雙軌策略** — MarkItDown 無法解決無 OCR 丟字與圖文錯位；Docling 輕量且支援全格式與 MCP，MinerU 則專責複雜公式與掃描件（影響檔案：`10-進階文件處理工具包.md`）

## 3. Lesson 行為教訓（觸發情境＋規則＋後果）
- [x1] **PDF 含圖片文字或複雜排版時**：切勿直接用 `MarkItDown + PyMuPDF` 轉檔，改用 `Docling` 或 `MinerU`（否則會造成圖片文字丟失與圖片全置於文末的圖文錯位）。
- [x1] **執行 Git 收工提交時**：嚴禁無差別執行 `git add .`，必須逐一檢查 `git status` / `git diff` 後精準 Stage（否則易將未追蹤筆記、暫存檔或敏感金鑰誤送進版本庫）。
- [x1] **macOS 下 Agent 執行 `gh` 顯示 `The token in keyring is invalid` 時**：切勿嘗試繞過系統 Keychain，應請使用者於本機終端機重新授權或改用官方 `--insecure-storage`（否則觸犯憑證存取限制）。

## 4. 目前版本控制狀態
- 已存在未追蹤之既有教學設定手冊（`00` 至 `09` 系列 Markdown）。
- 本次異動檔案：
  - `10-進階文件處理工具包.md`
  - `AGENTS.md`
  - `README.md`
  - `handoff.md`

## 5. 下一步建議事項
- 手動重啟 Antigravity 讓全域 MCP 伺服器載入生效（`docling` 工具將出現在 AI Agent 工具箱中）。
- 未來面對任何教學簡報（PPT）、講義（Word）或 PDF，可直接透過 Agent 呼叫 Docling MCP 工具或於終端機執行 `docling` 解析！
