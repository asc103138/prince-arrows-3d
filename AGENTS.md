# 王子折箭 3D 沉浸式舞台閱讀體驗 - AGENTS.md

## 專案資訊
- 專案名稱：王子折箭 3D 沉浸式舞台閱讀體驗 (`prince-arrows-3d`)
- 專案用途：翰林版國小國語四上第九課《王子折箭》（三幕劇）單檔純 WebGL2 零外部相依 3D 互動閱讀教材
- 主要工作目錄：`/Users/tunyuan/Library/CloudStorage/GoogleDrive-asc103138@st.tc.edu.tw/我的雲端硬碟/115四上教材/王子折箭_3D閱讀`
- GitHub Repo：`https://github.com/asc103138/prince-arrows-3d`
- 線上體驗網址（GitHub Pages）：`https://asc103138.github.io/prince-arrows-3d/`

## Obsidian 關聯筆記
- Vault 路徑：`/Users/tunyuan/Documents/ObsidianVault`
- 專案駕駛艙：`/Users/tunyuan/Documents/ObsidianVault/創作庫/王子折箭3D閱讀專案駕駛艙.md`

## 架構與技術約束
- **單檔零外部請求**：所有程式碼、GLSL Shaders、Loft/Lathe 程序化 3D 幾何網格與 Web Audio API 合成音效皆封裝於單一 `index.html`，禁止引入外部 CDN、圖片、字型或音訊檔，確保教室斷網或受限環境下 100% 可運行。
- **課本逐字與插畫對齊**：角色造型（國王、王后、可強、可忠、可仁、可智）、三幕劇台詞、括號舞台動作提示、生難詞與多音字（惡、散）皆嚴格對齊翰林版四上國語第九課課本原文。

## 工作與安全規則
- 回應使用繁體中文（台灣）。
- 開工時讀本檔、讀 `handoff.md`、讀 Obsidian 駕駛艙、檢查 Git 狀態。
- 收工時進行資安掃描、更新 Obsidian 駕駛艙與 `handoff.md`，檢查 diff 後**精準逐檔提交**（嚴禁無差別 `git add .`）。
- 絕不 commit API Key、Token、密碼、個人隱私資料，亦**嚴禁 commit 出版社教科書／習作 PDF 與 ZIP 檔案**。
- 學生資料僅記錄班級代號與座號，不儲存真名。
- **全域教材審查規範**：凡涉及生成或修改考卷、學習單、教學簡報或教材檢核題，必須嚴格落實 `g4-curriculum-review` 三階漏斗審查（第一階課綱版本門檻、第二階 CLT 認知負荷與退回確認、第三階迷思診斷），通過自我檢測並隨附審查報告後始得輸出交付。
