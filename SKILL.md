---
name: 104-sourcing
description: 自動登入 104 招募管理平台，依據人資需求搜尋並篩選合適候選人。使用時機：當人資需要在 104 平台搜尋求職者、篩選條件、查看 Candidate 資料時。
compatibility: 需要 agent-browser 已全域安裝（npm install -g agent-browser && agent-browser install）
metadata:
  author: orangeapple
  version: "5.4"
---

# 104 HR 人才搜尋

## 概覽

本 Skill 使用 **agent-browser** CLI 控制瀏覽器，自動登入 104 招募管理平台並搜尋合適人選。執行流程分三個階段：**需求訪談 → 登入 → 純 API 搜尋篩選**。

> **依賴工具**：本 Skill 需要 `agent-browser` CLI，安裝方式見 frontmatter 的 `compatibility` 欄位。
> **指令參考**：[references/agent-browser.md](references/agent-browser.md)

### 架構原則（重要）

- **登入用 browser，其餘全用 API**：瀏覽器只用來建立 session cookie，搜尋/篩選/評估全部走 API，速度快 100 倍以上
- **所有 fetch 必須在主 session（104-sourcing）內呼叫**：Subagent 的獨立 session 無法共用登入 cookie
- **eval 只能用 ES5 語法**：`var` 不能用 `const/let`，不能用 arrow function，否則 eval 會報錯

---

## 第一階段：需求訪談

在開啟瀏覽器前，**必須先透過訪談了解招募需求**，不得假設或跳過。

### 訪談問題清單

#### A. 基本條件（硬性篩選）

| # | 問題 | 說明 | 用途 |
|---|------|------|------|
| 1 | **職位名稱** | 要搜尋什麼職務？ | API `kws` 參數 |
| 2 | **工作地點** | 候選人可接受的工作地點？ | API `city` 參數 |
| 3 | **薪資預算** | 這個職位的月薪範圍？（例：4~6萬） | 篩選希望薪資超出預算者 |
| 4 | **相關年資** | 需要多少年相關經驗？（例：至少2年） | JS 篩選 |
| 5 | **學歷要求** | 最低學歷？（不限/大學/碩士） | JS 篩選 |
| 6 | **待業狀況** | 是否只看特定狀態？ | API `empStatus` 參數 |
|   | - 不限 | `empStatus=0` | |
|   | - 在職中（想跳槽） | `empStatus=1` | |
|   | - 待業中（即可上班） | `empStatus=2` | |

#### B. 進階條件（選填）

| # | 問題 | 說明 | 預設 |
|---|------|------|------|
| 7 | **期望到職時間** | 急徵（2週內）/ 一般（1個月）/ 可等 | 一般 |
| 8 | **年齡範圍** | 是否有年齡偏好？（例：25-40歲） | 不限 |
| 9 | **管理職需求** | 是否需要帶人經驗？ | 不需要 |
| 10 | **語言能力** | 是否需要英文或其他語言？ | 不限 |
| 11 | **產業限制** | 偏好或排除特定產業？（例：只要代理商背景） | 不限 |

#### C. 質性條件（評估打分用）

| # | 問題 | 說明 |
|---|------|------|
| 12 | **理想候選人樣貌** | 這個職位最重視什麼特質或背景？ |
| 13 | **地雷** | 有哪些狀況要排除？（例：頻繁換工作、空窗過長） |
| 14 | **加分項目** | 其他 nice-to-have？ |

### 訪談技巧

- **基本條件 (1-6)** 必問，**進階條件 (7-11)** 可快速帶過（「有沒有年齡或語言的特別要求？」）
- 若用戶回答「不限」或「沒有特別要求」，直接跳過即可
- 訪談結束後，整理成「**搜尋策略確認**」表格：

```
## 搜尋策略確認

| 項目 | 設定 |
|------|------|
| 搜尋關鍵字 | {職位} |
| 地點 | {城市} |
| 薪資預算 | {範圍} |
| 相關年資 | ≥ {N} 年 |
| 待業狀況 | {狀態} |
| 其他條件 | {進階條件摘要} |

### 評分標準
| 項目 | 加/扣分 |
|------|---------|
| {加分項1} | +1 |
| {加分項2} | +0.5 |
| {地雷} | -1.5 |
```

用戶確認後，再進入第二階段。

---

## 第二階段：啟動瀏覽器並確認登入狀態

瀏覽器**只需登入**，不需要用 UI 操作搜尋或篩選條件。

### 步驟

1. **直接開啟招募管理平台**（帶現有 session，看是否已登入）
   ```bash
   agent-browser --session-name 104-sourcing open https://vip.104.com.tw/rms/index
   ```

2. **取得目前狀態**
   ```bash
   agent-browser --session-name 104-sourcing snapshot -i
   ```
   解讀 snapshot 輸出，判斷目前頁面狀態：

3. **若已在 vip.104.com.tw**（招募管理平台）→ 直接進入第三階段，不需要登入

4. **若被導向登入頁** → 向用戶索取帳號密碼，注意兩種情況：
   - **完整登入**（snapshot 有 email + password 兩個輸入欄）：輸入帳號與密碼
   - **密碼重新驗證**（snapshot 只有 password 輸入欄，無 email 欄）：104 在 session 過期時有時只要求再輸入密碼，不需重新輸入 email
   ```bash
   agent-browser --session-name 104-sourcing fill @eX "{用戶提供的 email}"  # 僅完整登入時
   agent-browser --session-name 104-sourcing fill @eX "{用戶提供的密碼}"
   agent-browser --session-name 104-sourcing click @eX   # 登入按鈕
   agent-browser --session-name 104-sourcing snapshot -i
   ```

5. **若出現 MFA**（snapshot 中有 OTP 輸入）
   - 向用戶索取 6 位數 Email 驗證碼
   - `agent-browser --session-name 104-sourcing fill @eX "驗證碼"`
   - `agent-browser --session-name 104-sourcing press Enter`

6. **確認已進入 vip.104.com.tw**
   - 若出現重複登入對話框：snapshot 找「將目前帳號登出」→ click
   - 若出現廣告彈窗（screenshot 中看到「加強曝光」等促銷文字）：snapshot 找關閉按鈕 → click

---

## 第三階段：純 API 搜尋與篩選

登入完成後，**全程用 eval + fetch API**，不再操作瀏覽器 UI。

### 已知 API 端點

| 用途 | 端點 |
|------|------|
| 搜尋候選人列表（含工作經歷） | `GET https://auth.vip.104.com.tw/api/search/searchResult` |
| 取得單一候選人完整履歷 | `GET https://auth.vip.104.com.tw/vipapi/resume/search/{idNo}?path_for_log=list_search` |
| 取得儲存資料夾列表（含 folderNo） | `GET https://auth.vip.104.com.tw/api/resumeTools/getFolderList?source=search&ec=105` |
| 儲存候選人到資料夾（支援批次） | `POST https://auth.vip.104.com.tw/api/resumeTools/saveResume` |
| 轉寄履歷到 Email | ⚠️ **API 不可用** - 需透過 UI 操作（見第四階段） |

### 就業狀態代碼（empStatus 參數）

| 值 | 說明 |
|----|------|
| `0` | 不限 |
| `1` | 在職中（想跳槽；`expJobArr[0].expEndDesc` 通常為「仍在職」） |
| `2` | 待業中（已離職，即可上班；`expEndDesc` 顯示離職時長） |

### 城市代碼

完整代碼清單見 [references/area.json](references/area.json)，支援台灣、大陸、海外地區。縣市層代碼末三位為 `000`，行政區層末三位為流水號。

常用縣市快查：

| 地點 | city 參數值 |
|------|------------|
| 台北市 | `6001001000` |
| 新北市 | `6001002000` |
| 基隆市 | `6001004000` |
| 桃園市 | `6001005000` |
| 新竹縣市 | `6001006000` |
| 台中市 | `6001008000` |
| 台南市 | `6001014000` |
| 高雄市 | `6001016000` |

### 步驟 1：呼叫搜尋 API 第 1 頁，取得總頁數與 fixedUpdateDate

```bash
agent-browser --session-name 104-sourcing eval "
fetch('https://auth.vip.104.com.tw/api/search/searchResult?contactPrivacy=0&kws=%E9%9B%BB%E9%8A%B7%E4%BA%BA%E6%89%8D&city=6001001000&workExpTimeType=all&sex=2&empStatus={0|1|2}&updateDateType=1&sortType=RANK&readStatus=all&plastActionDateType=1&page=1&ec=105', {credentials:'include'})
  .then(function(r){return r.json()})
  .then(function(d){
    window._fixedDate = d.result.fixedUpdateDate;
    window._totalPages = d.result.pageInfo.total_page;
    window._allCandidates = d.result.data;
    window._p1done = true;
  });
'fetching page 1...'
"
```

等待後確認：
```bash
sleep 3 && agent-browser --session-name 104-sourcing eval "JSON.stringify({done:window._p1done, fixedDate:window._fixedDate, totalPages:window._totalPages, count:window._allCandidates&&window._allCandidates.length})"
```

> **重要**：`fixedUpdateDate` 必須從第 1 頁回應取得，後續所有分頁都要帶這個值，確保結果一致性。

### 步驟 2：並發抓取所有剩餘頁

```bash
agent-browser --session-name 104-sourcing eval "
var baseUrl = 'https://auth.vip.104.com.tw/api/search/searchResult?contactPrivacy=0&kws=%E9%9B%BB%E9%8A%B7%E4%BA%BA%E6%89%8D&city=6001001000&workExpTimeType=all&sex=2&empStatus={0|1|2}&updateDateType=1&sortType=RANK&readStatus=all&plastActionDateType=1&ec=105&fixed_update_date=';
var pages = [];
for(var i=2; i<=window._totalPages; i++) pages.push(i);
Promise.all(pages.map(function(p){
  return fetch(baseUrl+window._fixedDate+'&page='+p, {credentials:'include'})
    .then(function(r){return r.json()})
    .then(function(d){ window._allCandidates = window._allCandidates.concat(d.result.data); });
})).then(function(){ window._allDone = true; });
'fetching remaining pages...'
"
```

等待後確認：
```bash
sleep 8 && agent-browser --session-name 104-sourcing eval "JSON.stringify({done:window._allDone, total:window._allCandidates.length})"
```

### 步驟 3：在 JS 中直接篩選，不需要呼叫個別履歷 API

搜尋結果的每筆資料已包含完整 `expJobArr`，可直接在記憶體中篩選：

```bash
agent-browser --session-name 104-sourcing eval "
# 範例：篩選職稱含「電銷」且年資 >= 1 年的候選人
var qualified = window._allCandidates.filter(function(c){
  return c.expJobArr && c.expJobArr.some(function(e){
    if((e.expTitle||'').indexOf('電銷') === -1) return false;
    var desc = e.expEndDesc || '';
    if(desc.indexOf('仍在職') > -1) return true;
    var yr = desc.match(/(\d+)年/);
    return yr && parseInt(yr[1]) >= 1;
  });
});
window._qualified = qualified;
JSON.stringify({
  totalSearched: window._allCandidates.length,
  qualified: qualified.length,
  list: qualified.map(function(c){
    return {
      idNo: c.idNo,
      name: c.userName,
      age: c.age,
      edu: c.eduDesc.split(' ')[0],
      city: c.wcityNoDesc,
      totalExp: c.expPeriodDesc,
      teleSalesJobs: c.expJobArr.filter(function(e){
        return (e.expTitle||'').indexOf('電銷')>-1;
      }).map(function(e){ return e.expTitle+'@'+e.expFirm+'('+e.expEndDesc+')'; })
    };
  })
})"
```

### 搜尋 API 回傳的候選人欄位參考

| 欄位 | 說明 |
|------|------|
| `idNo` | 候選人 ID（用於呼叫個別履歷 API 及組合履歷連結） |
| `userName` | 姓名 |
| `age` | 年齡 |
| `sexDesc` | 性別 |
| `eduDesc` | 學歷（含學校名，可用 `.split(' ')[0]` 取簡稱） |
| `wcityNoDesc` | 希望工作地點（多個以「、」分隔） |
| `expPeriodDesc` | 總工作年資描述 |
| `titleCatDesc` | 希望職稱類別 |
| `updateDate` | 履歷更新時間（格式：`2024/01/15`） |
| `expJobArr` | 工作經歷陣列（見下表） |

#### expJobArr 工作經歷欄位

| 欄位 | 說明 |
|------|------|
| `expTitle` | 職稱 |
| `expFirm` | 公司名稱 |
| `expIndDesc` | 產業類別 |
| `expJobNote` | 工作內容（含 HTML，需清除標籤） |
| `expEndDesc` | 任職時長（「仍在職」或「X年Y個月」） |
| `expPeriod` | 任職期間（`2020/01~2023/06`） |
| `coSizeDesc` | 公司規模（例：「100~500人」） |

#### 個別履歷 API 額外欄位（需另外呼叫）

| 欄位 | 說明 |
|------|------|
| `hopeSalaryDesc` | 希望薪資（例：「50,000~60,000」） |
| `intro` | 自我介紹（含 HTML） |
| `expCatTimeDesc` | 各產業年資（例：`[{expCatDesc:"資訊業", expTimeDesc:"3年"}]`） |
| `languageArr` | 語言能力（例：`[{langDesc:"英文", levelDesc:"精通"}]`） |

#### 104 履歷連結格式

```
https://vip.104.com.tw/search/resume?idNo={idNo}
```

例如：`https://vip.104.com.tw/search/resume?idNo=20000001078981`

### 步驟 4：批次儲存合格候選人到資料夾

篩選完成後，**一次 API 呼叫**即可批次儲存所有合格候選人，不需要 UI 操作。

#### 4.1 儲存前確認（重要）

在儲存前，**必須先讓用戶確認要儲存的名單**：

```
## 即將儲存的候選人（共 N 位）

| # | 姓名 | 分數 | 年齡 | 希望薪資 | 儲存 |
|---|------|------|------|----------|------|
| 1 | 王小明 | ★5 | 35 | 5~6萬 | ✓ |
| 2 | 李小華 | ★4 | 28 | 4~5萬 | ✓ |
| 3 | 張大明 | ★3 | 42 | 8~10萬 | ✗ (薪資超出) |
...

請確認：
1. **全部儲存**（N 位）
2. **只存高分**（分數 ≥ 4.5，共 M 位）
3. **只存 Top 30**
4. **排除特定人選**後儲存（請輸入要排除的編號）
5. **取消**
```

用戶確認後，再執行儲存。

#### 4.2 取得資料夾列表，讓用戶選擇

```bash
agent-browser --session-name 104-sourcing eval "fetch('https://auth.vip.104.com.tw/api/resumeTools/getFolderList?source=search&ec=105',{credentials:'include'}).then(function(r){return r.json()}).then(function(d){window._folders=JSON.stringify(d.result.folderList.map(function(f){return {name:f.name,folderNo:f.folderNo}}))});'fetching'"
sleep 2 && agent-browser --session-name 104-sourcing eval "window._folders"
```

取得結果後，以表格呈現給用戶：

| # | 資料夾名稱 | folderNo |
|---|------------|----------|
| 1 | （依 API 回應填入） | ... |

**詢問用戶**：「請問要將 N 位候選人存入哪個資料夾？」，等用戶選擇後，以選定的 `folderNo` 執行下一步。

#### 4.3 批次儲存候選人

> **重要**：每次 API 呼叫最多成功儲存 **50 筆**，超過的會靜默失敗（在 `params.fail` 中）。
> 必須以 50 筆為單位分批送出，並使用**同步 XHR** 取得即時結果（async fetch + window 變數在頁面導航後會消失）。

```bash
# 以每批 50 筆為單位，用同步 XHR 儲存，直接取得結果
agent-browser --session-name 104-sourcing eval "
var folderNo = '{用戶選擇的 folderNo}';
var batch = window._qualified.slice(0, 50).map(function(c){return c.idNo});
var body = 'rc=11012313&docNo='+folderNo+'&pageSource=search&isDuplicate=0&contentInfo%5Bsnapshot%5D=&contentInfo%5BsearchEngine%5D='+batch.join('%2C');
var xhr = new XMLHttpRequest();
xhr.open('POST','https://auth.vip.104.com.tw/api/resumeTools/saveResume',false);
xhr.setRequestHeader('Content-Type','application/x-www-form-urlencoded');
xhr.withCredentials = true;
xhr.send(body);
xhr.responseText;
"
```

將 `slice(0, 50)` 改為 `slice(50, 100)`、`slice(100, 150)`... 依此類推完成所有批次。

**回應格式說明：**
- `code: 0` → 全部儲存成功
- `code: 6, type: dataDuplicated` → **使用 isDuplicate=-1 時才會出現**；`params.id` 是成功儲存的 ID（非重複），其餘全被帳號層級的重複檢查跳過
- `code: 7, type: partialFail` → 部分失敗；`params.success.searchEngine[]` 是成功的，`params.fail.searchEngine[]` 是失敗的
- `code: 4, type: overStorage` → 資料夾已滿（上限 300 筆）
- `code: 5, type: overView` → 單次請求候選人數量超過平台上限

**saveResume POST 參數說明：**

| 參數 | 值 | 說明 |
|------|-----|------|
| `rc` | `11012313` | 操作類型碼（搜尋頁儲存，固定值） |
| `docNo` | `{folderNo}` | 目標資料夾 ID |
| `pageSource` | `search` | 來源頁面（固定值） |
| `isDuplicate` | `0` | **務必用 0**；`-1` 會跳過帳號內任何資料夾已存過的候選人，導致大量漏存 |
| `contentInfo[searchEngine]` | `{idNo1},{idNo2},...` | 候選人 idNo，逗號分隔，**每批最多 50 筆** |
| `contentInfo[snapshot]` | 空 | 快照 ID（搜尋頁固定留空） |

### 候選人評估報告格式（基本版）

```
## 篩選結果（共 N 位符合條件）

| # | 姓名 | 分數 | 年齡 | 希望薪資 | 狀態 | 更新時間 | 相關經歷 | 履歷連結 |
|---|------|------|------|----------|------|----------|----------|----------|
| 1 | 王小明 | ★5 | 35 | 5~6萬 | 待業 | 3天前 | 電銷主管@XX(3年) | [查看](https://vip.104.com.tw/search/resume?idNo=XXX) |
...

### 評估摘要
- **強力推薦**（分數 ≥ 4.5）：#1 王小明、#3 ...
- **建議聯絡**（分數 3.5-4）：#5 ...
- **暫不考慮**（分數 < 3 或有地雷）：#2 ...（原因：薪資超出預算）
```

### 報告欄位說明

| 欄位 | 資料來源 | 說明 |
|------|----------|------|
| 希望薪資 | `hopeSalaryDesc` | 需呼叫個別履歷 API 取得 |
| 狀態 | `expJobArr[0].expEndDesc` | 「仍在職」或「已離職 X 個月」 |
| 更新時間 | `updateDate` | 履歷最近更新日期 |
| 履歷連結 | 組合 | `https://vip.104.com.tw/search/resume?idNo={idNo}` |

> **注意**：希望薪資需要額外呼叫個別履歷 API 才能取得，建議在篩選出合格名單後，僅對 Top 30~50 人抓取詳細資料。

### 步驟 3.5（選用）：深度履歷分析

顯示基本篩選結果後，**詢問用戶是否進行深度分析**：

> 「目前根據搜尋列表資料篩出 N 位候選人。是否進行**深度履歷分析**？（額外讀取自我介紹、希望薪資、產業年資，耗時較長但評估更精準）」

用戶選擇「是」後，依序執行：

#### 分批 fetch 個別履歷（每批 50 筆）

以 50 筆為一批，批次間 sleep 5 秒，避免 rate limit。主 session 收集每批 JSON：

```bash
# 第 1 批（idNo 0~49）
agent-browser --session-name 104-sourcing eval "
// 檢查是否有近一個月內的甄試歷程
function hasRecentContact(remark) {
  if (!remark || remark.length === 0) return false;
  var latest = remark[0];
  var match = latest.match(/^(\\d{4})\\/(\\d{2})\\/(\\d{2})/);
  if (!match) return false;
  var recordDate = new Date(parseInt(match[1]), parseInt(match[2])-1, parseInt(match[3]));
  var oneMonthAgo = new Date();
  oneMonthAgo.setMonth(oneMonthAgo.getMonth() - 1);
  return recordDate > oneMonthAgo;
}

var ids = window._qualified.slice(0, 50).map(function(c){return c.idNo});
var results = {};
Promise.all(ids.map(function(id){
  return fetch('https://auth.vip.104.com.tw/vipapi/resume/search/'+id+'?path_for_log=list_search',{credentials:'include'})
    .then(function(r){return r.json()})
    .then(function(d){
      var res = d.data ? d.data.resume : null;
      if(!res) return;
      results[id] = {
        intro: res.intro ? res.intro.replace(/<[^>]+>/g,'') : '',
        hopeSalary: res.hopeSalaryDesc || '',
        expCats: res.expCatTimeDesc ? res.expCatTimeDesc.map(function(e){return e.expCatDesc+':'+e.expTimeDesc}).join(', ') : '',
        sex: res.sexDesc || '',
        startDate: res.startDateOptionDesc || '',
        currentJobStatus: (res.expJobArr && res.expJobArr[0]) ? res.expJobArr[0].expEndDesc : '',
        switchStatus: res.switchStatus === '1' ? '積極找' : (res.switchStatus === '2' ? '觀望中' : ''),
        updateDate: res.updateDayDesc || '',
        recentContact: hasRecentContact(res.remark),
        lastContactDate: (res.remark && res.remark[0]) ? res.remark[0].match(/^\\d{4}\\/\\d{2}\\/\\d{2}/)[0] : null
      };
    });
})).then(function(){ window._resumeBatch = JSON.stringify(results); });
'fetching batch 1...'
"
sleep 10 && agent-browser --session-name 104-sourcing eval "window._resumeBatch"
```

> **近期互動標記**：`recentContact: true` 表示該候選人在過去一個月內有甄試歷程紀錄（如儲存、轉寄、邀約等），可能已被其他同事接觸過。

每批取回 JSON 後，累積到主 session 的物件中（`let allDetails = {...allDetails, ...JSON.parse(batchJson)}`）。
將 `slice(0,50)` 改為 `slice(50,100)`, `slice(100,150)` ... 完成所有批次。

> 批次數量 = `Math.ceil(qualified.length / 50)`，每批 sleep 10 秒。

#### 合併資料並寫入暫存檔

所有批次完成後，將 `window._qualified`（基本資料）與累積的個別履歷合併，寫入暫存檔：

```bash
# 主 session 中取出 _qualified 基本資料
agent-browser --session-name 104-sourcing eval "JSON.stringify(window._qualified)"
```

將兩份資料合併為：
```json
[
  {
    "idNo": "20000001803376",
    "name": "王小明",
    "age": 28,
    "sex": "男",
    "expJobArr": [...],
    "intro": "...",
    "hopeSalary": "50000~60000",
    "startDate": "錄取後兩週可上班",
    "currentJobStatus": "仍在職",
    "switchStatus": "積極找",
    "updateDate": "2026/02/21",
    "expCats": "教育業:2年, 金融業:1年",
    "recentContact": false,
    "lastContactDate": null
  },
  ...
]
```

> **新增欄位說明**：
> - `sex`: 性別
> - `hopeSalary`: 希望薪資
> - `startDate`: 期望到職時間
> - `currentJobStatus`: 現職狀態（仍在職/已離職）
> - `switchStatus`: 求職狀態（積極找/觀望中）
> - `updateDate`: 履歷更新日期
> - `recentContact`: 一個月內是否有甄試歷程（`true`/`false`）
> - `lastContactDate`: 最後互動日期（若無則為 `null`）

寫入 `/tmp/104_resumes.json`。

#### 並發啟動 Sub-agents 分析

將候選人分組，每組 50 筆，用 Task tool **同時**啟動多個 sub-agents（subagent_type: `general-purpose`）：

```
Task prompt 範例（每個 sub-agent）：

請讀取 /tmp/104_resumes.json，分析第 {start} 到第 {end} 筆候選人（0-indexed）。

招募條件：
- 職位：{職位}
- 硬性要求：{條件}
- 理想候選人：{描述}
- 地雷：{排除條件}
- 加分：{nice-to-have}

請針對每位候選人：
1. 評分（1-5）
2. 推薦原因（一句話）
3. 疑慮（若有）

回傳格式（JSON array）：
[{"idNo":"...","score":4,"reason":"...","concern":"..."}]
```

主 session 等所有 sub-agents 回傳後，彙整所有評分結果，以分數排序後呈現深度版評估報告：

```
## 深度篩選結果（共 N 位，按推薦分數排序）

| # | 姓名 | 評分 | 年齡 | 希望薪資 | 產業背景 | 近期互動 | 推薦原因 | 疑慮 |
|---|------|------|------|----------|----------|----------|----------|------|
| 1 | 王小明 | ★★★★★ | 28 | 4~5萬 | 教育業2年 | - | 符合理想背景 | 無 |
| 2 | 李小華 | ★★★★☆ | 32 | 5~6萬 | 金融業3年 | ⚠️ 02/15 | 經驗豐富 | 近期已接觸 |
...
```

#### CSV 匯出格式

用戶要求匯出時，產生 CSV 檔案至 `~/Desktop/104_{職位}_Top{N}.csv`：

```csv
排名,idNo,姓名,分數,年齡,性別,學歷,希望地點,希望薪資,期望到職,現職狀態,求職狀態,總工作年資,相關年資,平均任期,名校,電商經驗,近期互動,最後互動日,履歷更新日,相關經歷1,相關經歷2,履歷連結
1,20000001803376,王小明,5,28,男,碩士畢業,台北市,50000~60000,兩週內,仍在職,積極找,5~6年,4.8,1.6,是,是,-,-,02/21,數位行銷@某公司(2年),廣告優化@某公司(1年),https://vip.104.com.tw/search/resume?idNo=20000001803376
2,1676381200855,李小華,4.5,32,女,大學畢業,新北市,面議,一個月內,已離職,觀望中,7~8年,6.2,2.1,否,是,⚠️,02/15,02/20,媒體企劃@某公司(3年),廣告投放@某公司(2年),https://vip.104.com.tw/search/resume?idNo=1676381200855
```

| 欄位 | API 來源 | 說明 |
|------|----------|------|
| idNo | `idNo` | 候選人唯一識別碼 |
| 性別 | `sexDesc` | 男/女 |
| 希望薪資 | `hopeSalaryDesc` | 需詳細履歷 API |
| 期望到職 | `startDateOptionDesc` | 「兩週內」「一個月內」等 |
| 現職狀態 | `expJobArr[0].expEndDesc` | 「仍在職」或「已離職」 |
| 求職狀態 | `switchStatus` | 1=積極找, 2=觀望中 |
| 近期互動 | `remark` 解析 | `⚠️` 表示一個月內有甄試歷程 |
| 最後互動日 | `remark[0]` 解析 | MM/DD 格式，無則 `-` |
| 履歷更新日 | `updateDayDesc` | MM/DD 格式 |
| 履歷連結 | 組合 | 點擊可直接開啟 104 履歷頁 |

---

## 注意事項

- **eval 只能用 ES5**：不可用 `const/let`、arrow function、template literal，否則報 SyntaxError
- **API fetch 必須在主 session（104-sourcing）內呼叫**：Subagent 的獨立 session 沒有登入 cookie
- `expJobNote` 含 HTML 標籤，分析前用 `.replace(/<[^>]+>/g, '')` 清除
- `fixedUpdateDate` 必須從第 1 頁回應取得後，用於所有後續分頁請求
- 若 session 失效（fetch 回傳「尚未登入」），重新執行第二階段登入流程
- **搜尋關鍵字不要加「人才」兩字**：104 搜尋機制不夠精準，加了「人才」後容易搜到「人才專員」「人才顧問」等人資職缺，反而干擾結果。直接用職位名稱即可（例如：電銷、業務、工程師）
- **saveResume 必須用 isDuplicate=0**：`-1` 是帳號層級的重複檢查（只要曾存過任何資料夾就算重複），會導致大量候選人被靜默跳過；`0` 才會強制儲存到目標資料夾
- **每批最多 50 筆**：saveResume 每次請求實際成功儲存上限為 50 筆，超過的會列在 `params.fail` 但不報錯，務必以 50 為單位分批
- **saveResume 用同步 XHR，不用 async fetch**：async fetch 需要額外的 sleep + 讀取 window 變數，一旦中間導航頁面就會遺失；同步 XHR 直接回傳結果，更可靠
- **頁面導航會清空所有 window 變數**：只要執行 `open` 切換頁面，`window._qualified`、`window._allCandidates` 等全部消失，需重新抓取篩選

---

## 第四階段：後續動作（選用）

篩選並儲存候選人後，可選擇執行以下動作：

### 4A. 轉寄履歷到指定 Email

> **⚠️ 重要警告**：`forwardResume` API 雖然回傳 `SUCCESS`，但**實際上不會發送郵件**。經測試確認，API 為驗證用途，真正的轉寄功能需透過 UI 操作。

#### 正確的轉寄流程（透過 UI）

由於 API 不可用，必須透過 UI 自動化來完成轉寄：

```bash
# 1. 先使用 saveResume 將候選人存入資料夾
# 2. 導航到儲存履歷頁面
agent-browser --session-name 104-sourcing open "https://vip.104.com.tw/document/folderList"

# 3. 點擊目標資料夾進入履歷列表
# 4. 勾選要轉寄的候選人
# 5. 點擊「轉寄」按鈕
# 6. 在彈窗中選擇收件者（必須是通訊錄中的聯絡人）
# 7. 點擊「發送」
```

#### 限制說明

| 限制 | 說明 |
|------|------|
| 收件者必須是聯絡人 | 無法直接輸入任意 Email，必須從 104 通訊錄選擇 |
| 需逐一操作彈窗 | 轉寄功能有多層對話框，需依序操作 |
| 無可靠的批次 API | 即使 API 回傳成功，也不會實際發送郵件 |

#### 已知不可用的 API（僅供參考）

以下 API 會回傳成功，但**不會執行任何動作**：

```
POST https://auth.vip.104.com.tw/api/resumeTools/forwardResume
參數：pageSource, contentInfo[searchEngine], email, mailFormat
回傳：{"status": "SUCCESS", "result": {"status": {"code": 0, "message": "成功"}}}
實際效果：無（不會發送郵件，不會產生發信紀錄）
```

#### 建議流程

1. 完成篩選後，使用 `saveResume` 將候選人存入指定資料夾
2. 告知用戶需手動到 104 平台進行轉寄操作
3. 提供儲存履歷頁面連結：`https://vip.104.com.tw/document/folderList`
4. 或使用 `agent-browser` 自動化 UI 操作（較複雜，需處理彈窗和聯絡人選擇）

### 4B. 發送站內邀約訊息（待完善）

> **注意**：104 的站內邀約功能需要透過 UI 互動來選擇職務與訊息範本。目前尚未找到可直接呼叫的 API 端點。

若需要使用邀約功能，建議流程：

1. 使用 `saveResume` API 將候選人存入特定資料夾
2. 手動在 104 平台上從該資料夾批次發送邀約
3. 或使用 `agent-browser` 自動化 UI 操作（較複雜，需逐一處理彈窗）

未來若發現 API 端點，將補充於此。
