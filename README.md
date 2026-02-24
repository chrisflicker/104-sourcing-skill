# 104-sourcing-skill

104 招募管理平台自動化搜尋與篩選候選人 Skill，專為 [Claude Code](https://claude.ai/claude-code) 設計。

## 功能概覽

本 Skill 使用 **agent-browser** CLI 控制瀏覽器，自動登入 104 招募管理平台並搜尋合適人選。

### 主要功能

- **自動登入** 104 招募管理平台
- **API 驅動搜尋**：純 API 操作，速度快 100 倍以上
- **智慧篩選**：依據職位需求自動評分排序
- **深度履歷分析**：批次取得詳細履歷資料
- **批次儲存**：一鍵儲存候選人至指定資料夾
- **近期互動標記**：自動標記一個月內已接觸的候選人
- **CSV 匯出**：完整欄位匯出至 Excel

### 執行流程

```
需求訪談 → 登入 → API 搜尋 → 篩選評分 → 深度分析（選用）→ 儲存/匯出
```

## 安裝需求

### 1. 安裝 agent-browser

```bash
npm install -g agent-browser
agent-browser install
```

### 2. 安裝 Skill

將整個資料夾複製到 Claude Code 的 skills 目錄：

```bash
# macOS / Linux
cp -r 104-sourcing-skill ~/.claude/skills/104-sourcing

# 或直接 clone
cd ~/.claude/skills
git clone https://github.com/chrisflicker/104-sourcing-skill.git 104-sourcing
```

## 使用方式

在 Claude Code 中輸入：

```
/104-sourcing
```

或描述你的招募需求，Claude 會自動調用此 Skill：

```
幫我在 104 搜尋台北市的廣告投手，需要 3 年以上經驗
```

## CSV 匯出欄位

| 欄位 | 說明 |
|------|------|
| 排名 | 依分數排序 |
| idNo | 候選人唯一識別碼 |
| 姓名 | |
| 分數 | 評分結果 |
| 年齡 | |
| 性別 | 男/女 |
| 學歷 | |
| 希望地點 | |
| 希望薪資 | |
| 期望到職 | 兩週內/一個月內等 |
| 現職狀態 | 仍在職/已離職 |
| 求職狀態 | 積極找/觀望中 |
| 總工作年資 | |
| 相關年資 | 依職位計算 |
| 平均任期 | 判斷穩定度 |
| 名校 | 是/否 |
| 電商經驗 | 是/否 |
| 近期互動 | ⚠️ 表示一個月內有紀錄 |
| 最後互動日 | MM/DD 格式 |
| 履歷更新日 | |
| 相關經歷1 | 職稱@公司(年資) |
| 相關經歷2 | |
| 履歷連結 | 點擊開啟 104 頁面 |

## API 端點

| 用途 | 端點 |
|------|------|
| 搜尋候選人 | `GET https://auth.vip.104.com.tw/api/search/searchResult` |
| 取得完整履歷 | `GET https://auth.vip.104.com.tw/vipapi/resume/search/{idNo}` |
| 儲存履歷 | `POST https://auth.vip.104.com.tw/api/resumeTools/saveResume` |
| 轉寄履歷 | ⚠️ 需透過 UI 操作 |

## 檔案結構

```
104-sourcing-skill/
├── README.md           # 本文件
├── SKILL.md            # Claude Code Skill 定義檔
└── references/
    ├── agent-browser.md    # agent-browser 指令參考
    └── area.json           # 104 地區代碼對照表
```

## 版本歷史

| 版本 | 日期 | 變更 |
|------|------|------|
| 5.4 | 2026-02-24 | 新增 CSV 匯出欄位（性別、薪資、到職時間、求職狀態等） |
| 5.3 | 2026-02-24 | 新增近期互動標記功能 |
| 5.2 | 2026-02-24 | 標記 forwardResume API 為不可用 |
| 5.1 | 2026-02-23 | 新增第四階段（轉寄/邀約） |
| 5.0 | 2026-02-23 | 初始版本 |

## 注意事項

- **eval 只能用 ES5**：不可用 `const/let`、arrow function
- **API 必須在主 session 內呼叫**：Subagent 沒有登入 cookie
- **每批最多 50 筆**：saveResume API 限制
- **forwardResume API 不可用**：需透過 UI 操作轉寄

## License

MIT

## 作者

- orangeapple (原作者)
- Claude Code (協作開發)
