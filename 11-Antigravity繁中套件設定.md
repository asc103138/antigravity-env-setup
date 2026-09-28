# 11-Antigravity 2.0 繁體中文本地化套件設定指南

本指南記錄如何取得、安裝與維護 **Antigravity 2.0 繁體中文（台灣）語言套件**。

---

## 一、套件資訊

- **開源專案網址**：[https://github.com/workkkkkkez00m/antigravity2.0-zh-tw](https://github.com/workkkkkkez00m/antigravity2.0-zh-tw)
- **支援平台**：macOS (Apple Silicon / Intel)、Windows
- **對應版本**：相容 Antigravity 2.0 官方最新版（支援 v2.14.0+ 介面）
- **運作原理**：
  - 解包本地 Electron 的 `app.asar` 資源檔（不竄改官方核心二進位執行檔）。
  - 自動於 `preload.js` 注入繁體中文（台灣習慣用語）字典。
  - 補丁系統選單 (`menu.js`)、工作列圖示 (`tray.js`) 與載入畫面 (`loadingOverlay.js`)。
  - 智慧排除程式碼編輯區（Monaco Editor）、終端機（Terminal）、輸入框（Input/Textarea）與除錯主控台，絕不干擾程式開發。
  - 重新封裝為 `app.asar`，並在首次安裝時自動建立原始備份 `app.asar.bak`。

---

## 二、專案目錄結構

本專案已將繁中套件收錄於本地子目錄：

```text
01-環境設定/
├── antigravity2.0-zh-tw/          # 繁中化套件專案核心
│   ├── dicts/                    # 繁體中文台灣用語對照字典 (JSON)
│   ├── localization_engine.js    # ASAR 解包、字典注入與重封裝引擎
│   ├── install-macos.command     # macOS 原生雙擊安裝腳本
│   ├── restore-macos.command     # macOS 原生雙擊還原腳本
│   ├── package.json              # 依賴宣告（依賴 @electron/asar）
│   └── node_modules/             # 依賴套件（已排除於 Git）
└── 11-Antigravity繁中套件設定.md   # 本教學文件
```

---

## 三、快速設定與套用流程

### 1. 前置依賴需求
確認系統具備 Node.js（LTS 版本，建議 v18+）：
```bash
node -v
npm -v
```

### 2. 安裝套件依賴項
進入套件目錄並安裝 `@electron/asar`：
```bash
cd antigravity2.0-zh-tw
npm install
```

### 3. 套用繁體中文本地化

#### 模式 A：CLI 熱注入模式（推薦，不強制關閉當前工作階段）
若您正開啟 Antigravity 與 Agent 進行對話，使用 `--no-kill` 旗標可避免終端被強制中斷：
```bash
cd antigravity2.0-zh-tw
node localization_engine.js --no-kill
```

> **套用後生效方式**：套用完成後，請重啟 Antigravity（或在應用程式中按下 `Cmd + Q` 後重新開啟）。

#### 模式 B：原生腳本一鍵安裝（自動關閉 Antigravity 並注入）
關閉 Antigravity 後，在 Finder 中按兩下 `install-macos.command`，或在終端機執行：
```bash
./install-macos.command
```

---

## 四、還原回官方英文原版

套件在首次注入時會自動於 macOS 應用程式目錄建立備份：
- 備份路徑：`/Applications/Antigravity.app/Contents/Resources/app.asar.bak`

若日後需要還原為官方原版：

```bash
cd antigravity2.0-zh-tw
# 透過命令行還原
node localization_engine.js --restore --no-kill
```
或在 Finder 中按兩下 `restore-macos.command`。

---

## 五、當 Antigravity 官方版本更新時

當 Antigravity 官方發佈新版本更新後，官方更新機制會覆蓋 `app.asar`：
1. 讓 Antigravity 正常完成官方版本升級。
2. 升級完成後，重新進入本專案之 `antigravity2.0-zh-tw` 目錄。
3. 執行 `git pull` 取得套件最新翻譯字典。
4. 再次執行 `node localization_engine.js --no-kill` 即可重享繁中介面。
