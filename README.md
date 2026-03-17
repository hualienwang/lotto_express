# 台灣彩券 539 開獎系統

![Node.js](https://img.shields.io/badge/Node.js-18.x-green)
![Express](https://img.shields.io/badge/Express-4.18.2-blue)
![SQLite](https://img.shields.io/badge/SQLite-3.x-blue)

一個提供台灣彩券 539 開獎結果查詢、號碼分析與預測的網頁應用系統。

## 功能特色

- 📊 **開獎結果查詢** - 瀏覽最新的539開獎號碼
- 🔢 **號碼統計分析** - 統計近30期號碼出現頻率、奇偶比、區間分布
- 🎯 **號碼預測** - 基於歷史資料分析的號碼推薦
- 💾 **資料持久化** - 使用 SQLite 資料庫儲存開獎資料

## 技術架構

| 技術 | 版本 | 說明 |
|------|------|------|
| Node.js | 18.x | 執行環境 |
| Express | 4.18.2 | Web 框架 |
| SQLite3 | 5.1.6 | 資料庫 |
| CORS | 2.8.5 | 跨域支援 |

## 安裝與執行

### 前置需求

- Node.js 18.x 或更高版本
- npm 或 yarn

### 安裝步驟

```bash
# 安裝依賴
npm install
```

### 啟動服務

```bash
# 啟動伺服器
npm start
```

伺服器將在 http://localhost:3000 啟動

## API 接口

### 開獎結果

| Method | Path | 說明 |
|--------|------|------|
| GET | `/api/results` | 取得所有開獎結果（最新100筆） |
| GET | `/api/results/latest` | 取得最新一期開獎號碼 |
| POST | `/api/results` | 新增開獎結果 |

### 預測與統計

| Method | Path | 說明 |
|--------|------|------|
| GET | `/api/prediction` | 取得下一期號碼預測 |
| POST | `/api/prediction` | 儲存預測號碼 |
| GET | `/api/statistics` | 取得號碼統計資料 |

## 資料庫結構

### lottery_results（開獎結果表）

| 欄位 | 類型 | 說明 |
|------|------|------|
| id | INTEGER | 主鍵 |
| period | TEXT | 期號（格式：民國年+月日） |
| numbers | TEXT | 開獎號碼（5個號碼，逗號分隔） |
| draw_date | TEXT | 開獎日期 |
| created_at | TEXT | 創建時間 |

### predictions（預測表）

| 欄位 | 類型 | 說明 |
|------|------|------|
| id | INTEGER | 主鍵 |
| period | TEXT | 期號 |
| numbers | TEXT | 預測號碼 |
| created_at | TEXT | 創建時間 |

## 專案結構

```
lotto_express/
├── public/
│   ├── index.html    # 前端頁面
│   └── style.css     # 樣式表
├── server.js         # 後端伺服器
├── lotto.db          # SQLite 資料庫
├── package.json      # 專案配置
├── .gitignore        # Git 忽略規則
└── README.md         # 專案說明
```

## 環境變數

系統支援以下環境變數（可選）：

| 變數 | 預設值 | 說明 |
|------|--------|------|
| PORT | 3000 | 伺服器連接埠 |

## 授權

MIT License
