# Desktop Commander 提示詞庫 — 繁體中文翻譯版

> 將 [Desktop Commander Prompt Library](https://desktopcommander.app/library/) 完整翻譯為繁體中文的靜態網站。

🔗 **線上瀏覽：** [https://gaskhuang.github.io/dc-library-zh/](https://gaskhuang.github.io/dc-library-zh/)

---

## 這是什麼？

[Desktop Commander](https://desktopcommander.app/) 是一款 AI 自動化工具（MCP Server），能讓 AI 直接操作你的電腦 — 讀寫檔案、執行終端指令、管理專案。官方提供了一個包含 **73 個精選提示詞** 的資料庫，涵蓋開發、運維、檔案管理、資料分析等多種場景。

本專案將這整個提示詞庫 **完整翻譯為繁體中文**，方便中文使用者快速查閱與使用。

---

## 網站內容

| 分類 | 說明 | 範例提示詞 |
|------|------|-----------|
| 整理檔案 | 自動整理、轉換、重新命名檔案 | 整理下載資料夾、合併 PDF、批次轉換圖片 |
| 開發工具 | 程式碼分析、除錯、實作功能 | 清理未使用程式碼、實作 GitHub Issue、評估技術債 |
| 部署設定 | 環境建置、資料庫安裝、CI/CD | 設定 Docker、MySQL、PostgreSQL、GitHub Actions |
| 撰寫文件 | 自動產生專案文件與圖表 | 記錄 API 端點、產生架構圖、建立入職指南 |
| 探索程式庫 | 理解與分析現有程式碼 | 解析程式庫、視覺化架構、比對設定檔 |
| 自動化任務 | 排程任務與流程自動化 | 自動化競品研究、設定 Google Analytics |
| 資料分析 | 擷取與分析資料 | 從 PDF 擷取資料、合併資料檔案、分析資料檔 |
| 最佳化工作流程 | 提升日常工作效率 | 更新履歷、移除照片背景 |
| 建構功能 | 從零建立應用程式與功能 | 建構財務追蹤器、到達頁面、GitHub 儀表板 |

---

## 如何使用

### 線上瀏覽

直接開啟 [https://gaskhuang.github.io/dc-library-zh/](https://gaskhuang.github.io/dc-library-zh/)，即可：

1. **瀏覽提示詞** — 首頁顯示全部 73 個提示詞卡片
2. **分類篩選** — 點擊上方的分類按鈕快速篩選
3. **查看詳情** — 點擊任一卡片進入詳情頁，包含完整的提示詞內容、功能說明、運作方式
4. **複製提示詞** — 點擊「複製」按鈕將提示詞複製到剪貼簿，直接貼到 Desktop Commander 使用

### 本機瀏覽

```bash
git clone https://github.com/gaskhuang/dc-library-zh.git
cd dc-library-zh
open index.html   # macOS
# 或用任何瀏覽器開啟 index.html
```

---

## 專案結構

```
dc-library-zh/
├── index.html              # 主頁（73 個提示詞卡片 + 分類篩選）
├── style.css               # 樣式表（深色主題 + 響應式設計）
├── prompts/                # 73 個提示詞詳情頁面
│   ├── explain-codebase-or-repository.html
│   ├── organise-my-downloads-folder.html
│   ├── build-a-feature-from-scratch.html
│   └── ... （共 73 個）
├── .github/workflows/
│   └── deploy.yml          # GitHub Pages 自動部署
└── README.md
```

---

## 原始來源

- 原站：[https://desktopcommander.app/library/](https://desktopcommander.app/library/)
- Desktop Commander GitHub：[https://github.com/wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP)

本翻譯僅供學習參考用途，所有提示詞內容版權歸原作者所有。
