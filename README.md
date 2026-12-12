# Scope 免費小工具（入口網站）

網址：https://sjjcoder.github.io/

## 這個網站做什麼

讓所有年齡層（包含長輩）一眼看懂四個免費工具，知道怎麼開始，並互相引流：

| 順序 | 工具 | 形式 | 網址 |
|---|---|---|---|
| 1 | 幸運草記帳 | 網站 | https://recscope.vercel.app/ |
| 2 | LifeScope 退休試算 | 網站 | https://lifescope-three.vercel.app/ |
| 3 | Thescope 投資紀律提醒 | LINE 官方帳號 | https://line.me/R/ti/p/@534silxe |
| 4 | Trascope 歷史回測 | 網站 | 準備中（尚無網址） |

這是 GitHub Pages 的「使用者網站」。純靜態：**零 JavaScript、不用 cookie、不做分析、不載入任何外部資源**。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 首頁：一句話說明＋四張工具卡（含三步驟與大按鈕） |
| `guide.html` | 給家人的使用說明（大字版）＋常見問題 |
| `privacy.html` | 隱私權說明；**Thescope 的完整隱私權說明也放這裡**（它沒有自己的網站） |
| `about.html` | 開發者聲明、免責聲明、聯絡方式 |
| `404.html` | 找不到頁面（可能出現在任何網址下，所以裡面一律用 `/` 開頭的路徑） |
| `assets/site.css` | 全站唯一樣式表 |
| `assets/icon.svg` | 放大鏡圖示（favicon、頁首站名旁） |
| `robots.txt`、`sitemap.xml` | 給搜尋引擎 |
| `.nojekyll` | 讓 GitHub Pages 不跑 Jekyll，檔案原樣發布 |
| `docs/易讀標準.md` | **必須遵守的易讀規範**與白話詞彙對照表（四個工具共用） |
| `docs/family.json` | 四個工具的名稱、一句話介紹、適合誰、網址（共同名單） |

不要在這個 repo 建立 `htmlscope/` 資料夾：`/htmlscope/` 已經是另一個既有專案網站的網址，路徑會衝突。

## 寫內容的規則

- 先讀 `docs/易讀標準.md`。重點：先講結論；一句不超過 40 字；專業詞第一次出現要附白話（見對照表）。
- 首頁「三步驟」第一步一定是「點下方按鈕打開」，後面的步驟要寫**工具畫面上真的按鈕名稱**。工具改了按鈕名稱，這裡也要改。
- 工具介紹只描述工具本身。不寫「推薦你投資」「穩賺」之類字眼，不舉任何具名股票或基金當例子。
- 不提個人身分或工作。
- 用「開發者」或「本站」，不用「我們」（這是個人業餘作品，不是團隊或組織）。
- 外部連結加 `rel="noopener"`，不加任何追蹤參數（例如 `utm_`）。

## 技術規則

- 每頁 `<head>` 都有同一行 CSP：
  `default-src 'none'; img-src 'self'; style-src 'self'; script-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'`
  - 因為 `style-src 'self'`，**HTML 裡不能寫 `style="..."` 或 `<style>`**，樣式一律寫進 `assets/site.css`。
  - inline SVG 圖示只用 `fill`、`stroke` 等屬性上色（`currentColor`），不要用 `style`。
  - `default-src 'none'`：沒列出的資源（字型、iframe、fetch、manifest）一律擋掉。本站只需要同源的圖片（favicon、`icon.svg`）與樣式表。要加新種類的資源時，先在這裡補對應的指令，五頁一起改。
  - 這個網域（`sjjcoder.github.io`）下還有其他專案的子網站，`'self'` 也包含它們，所以不要放寬成 `default-src 'self'`。
- 每頁都要有：`lang="zh-Hant-TW"`、charset、viewport（不要鎖縮放）、CSP、referrer、title、description、canonical，以及共用的頁首（站名＋四個頁面導覽）與頁尾（非營利一句＋免責一句＋關於／隱私權連結）。改頁首或頁尾時，**五個 HTML 都要一起改**。
  - 例外：`404.html` 不放 canonical（它已設 `noindex`，錯誤頁不應宣告自己是標準網址）。
- 回首頁的連結（頁首站名、導覽列「首頁」）一律寫 `href="./"`，不寫 `index.html`：和 canonical、`sitemap.xml` 的 `https://sjjcoder.github.io/` 一致，GitHub Pages 與本機預覽（`python -m http.server`）都會開首頁。`404.html` 例外，一律用 `/`（見上方檔案表）。
- 字級用 `rem`，`html` 用百分比（桌機 1rem = 18px，手機 17px），尊重使用者的瀏覽器字級設定。全站最小字 0.9rem。
- 可點的東西至少 44×44px，彼此間距至少 8px；主要按鈕至少 48px 高。
- 每頁最多一顆 `btn-primary`（易讀標準第 2 節）。工具卡的「打開」按鈕一律用 `btn-secondary`。
- `guide.html` 的章節標題（`.section-title`，flex 版面）：標題文字一律包在 `<span class="title-text">` 裡，`<span class="badge">` 也放在這個 span 裡面，否則手機上「準備中」會被壓成直排。
- 有 `prefers-color-scheme: dark` 深色版、`prefers-reduced-motion` 時不做動畫。

## 怎麼更新

### 工具資料（`docs/family.json` 改了之後）

這個網站**不會在執行時讀 family.json**（零 JavaScript），內容是手動同步的靜態副本。family.json 改了以後：

1. `index.html`：改對應工具卡的名稱、一句話介紹、適合誰、按鈕網址。卡片順序固定：幸運草記帳、LifeScope、Thescope、Trascope。
2. `guide.html`：改對應章節的介紹與按鈕網址。
3. `privacy.html`：若網址或資料處理方式改了，一起改，並更新頁尾的「最後更新」日期。
4. `sitemap.xml`：把有改的頁面的 `<lastmod>` 改成當天日期。

### Trascope 上線時

family.json 的 Trascope `url` 目前是空字串，所以網站只顯示「準備中」、不放連結。填入正式網址後：

1. `index.html` 的 Trascope 卡：把 `<p class="soon">準備中，還不能打開</p>` 換成
   `<p class="tool-action"><a class="btn btn-secondary" href="正式網址" rel="noopener">打開 Trascope</a></p>`，
   拿掉標題旁的 `<span class="badge">準備中</span>`，在「適合」下方加回小標「三步驟開始」與三步驟（寫畫面上真的按鈕名稱）。
   上線前不列步驟，因為還沒有真的按鈕名稱可以寫。
2. `guide.html` 的 Trascope 章節：拿掉「準備中」，補上編號步驟與按鈕（參考其他章節）。
3. `privacy.html`：補一節 Trascope 的資料處理說明，並把開頭的「已上線的三個工具」改成「四個工具」。
4. `index.html` 開頭的「已上線的工具，卡片上都有三個步驟」可改回「每張卡片都有三個步驟」。

### Thescope 新版上線時

隱私權頁的 Thescope 段目前分成「現在」與「新版上線後」兩種寫法：現在的版本**沒有**處理封鎖（unfollow），封鎖只會停止收到訊息、資料不會刪除；log 裡還有 LINE userId 原文。新版上線前，頁面必須照實寫現在的做法。

`guide.html` 與 `index.html` 的 Thescope 部分**刻意**照現在線上的舊版寫（舊版還在線上，照新版寫會教錯）。`guide.html` 的 Thescope 段開頭有一則「正在改版」提醒框，寫法和隱私權頁的提醒框一致。

1. **先確認**新版已做好並實際測過，下面都要：
   - 封鎖或刪除好友（unfollow）後 30 天內，刪除隱私權頁「Thescope 蒐集哪些資料」列出的所有資料，包括 S3 的 `private_report_<userId>.json`。
   - log 只印雜湊、不印 userId（Thescope 批次八 A 的 `hash_uid`）。
   - Thescope 批次十（2026-12-09 定案；隱私權頁「新版」段已照規格寫，只標「新版」、不標批次號）：
     - 「刪除我的資料」：先說明會刪什麼；按「確認刪除」立即刪除自選清單與理由、專屬週報、帳號紀錄；當下沒刪成功，7 天內刪除；不解除 LINE 好友。
     - 每週用 LINE 官方的查詢確認帳號還是不是好友；查不到（封鎖或刪除 LINE 帳號）就照封鎖處理，第 21～27 天刪除；在那之前傳訊息或重新加好友就取消刪除。
     - 不寫理由或點「略過」時，不送 Gemini，只存一段固定說明。
   - 批次十的句子是照規格寫的。最終程式出來後，逐句對照隱私權頁標「新版」的句子；哪一項沒有和新版一起上線，就照 `privacy.html` 上線日 TODO 的第 2、4、5 點拿掉或改回。
   還沒做好就不要填上線日，隱私權頁的承諾會沒有程式支撐。
2. CloudWatch log 保留期：到 AWS 主控台確認五支 Lambda 的 log group「Retention」實際天數（Thescope `DEPLOY.md` 批次八步驟 1 預定 14 天）。**確認後**才把天數寫進「保存多久」的兩處「保存天數確認後，會寫在這裡」；不要先寫預定值。
3. `privacy.html` 找 `<!-- TODO: 上線日`，把「（上線日待公告）」換成實際日期；同一個提醒框第一句「新版上線日待公告」也一起改。
4. 把標「現在」、新版已不適用的句子刪掉或改寫：
   - 「封鎖 Thescope 也不會自動刪除」「封鎖後系統仍會照常處理你的自選」「系統執行紀錄裡有 LINE 使用者識別碼」「現在還沒有刪除全部資料的方法。新版會加上，見下面。」「你有自選股時，每週傳週報」「重要財經消息…所有好友都會收到」等。
   - Gemini 的「沒寫理由時：送出代號和名稱，請 AI 寫一段說明」、Yahoo 的「代號和理由中間沒有空格…」、「蒐集哪些資料」的「沒寫理由時，是 AI 依股票名稱寫的說明」。
   - 「蒐集哪些資料」「用來做什麼」「誰會經手」「保存多久」「怎麼刪除」、聯絡段裡標「新版」的句子，改成一般敘述：Yahoo 的 16 字上限、全形空格與換行也算分開、「新增追蹤」第 1 步的字送 Yahoo 與可能進 log、引導式新增的暫存、沒寫理由改存固定說明、當天請 AI 檢查理由的次數、只存不推、大跌提醒每人每月最多 2 則與全部好友共用的則數、候補名單與 150 人上限、封鎖紀錄、每週向 LINE 確認是否還是好友、「刪除我的資料」。
5. 新版上線前就封鎖的人，unfollow 事件已經錯過。批次八（`b079091`）本身**不會**刪他們的資料（Cache-Generator 的 purge 只刪 `status == "unfollowed"`，沒有 status 的舊用戶被當成 active，也會繼續被處理）。批次十加上每週向 LINE 查詢是否還是好友，隱私權頁「保存多久」與「怎麼刪除」已照這個做法寫。這項查詢要在 AWS 實際跑過，才可以填上線日；沒有和新版一起上線，就把這兩處改回「重新加好友、再封鎖一次」，也拿掉「用來做什麼」與「LINE 平台」裡每週查詢的那一句。
   - AWS 區域（Thescope `DEPLOY.md` 的 `AWS_REGION` 未確認）：確認後寫進隱私權頁「誰會經手」最後一段「AWS 雲端主機在哪個地區，確認後會寫在這裡」。
6. `guide.html` 與 `index.html` 的 Thescope 部分，在新版上線、六格圖文選單換上的**同一天**改寫（選單換上之前，舊選單的按鈕仍會出現，不要先改）。新版要換上的說明文字已寫成草稿，放在私人筆記，**不放進這個 repo**：repo 是公開的，未上線的內容不能先公開。要改的地方：
   - `guide.html` Thescope 段：拿掉「正在改版」提醒框；步驟改成點選單「新增追蹤」（兩步，理由可以「略過」）；「打字時要注意」（全形空格也可以、代號格式、5 分鐘沒回覆自動取消）；「它會傳哪些訊息給你」改成只有重大大跌才主動傳（門檻、每人每月 2 則、全部好友共用的則數），週報與事件盾只存不推；六格選單各做什麼；「使用指南」改成「使用說明」；刪掉「升級專屬版」那一句；其他常用指令加「刪除我的資料」。
   - `guide.html` 常見問題「會不會收集我的資料？」的 Thescope 那一項（「封鎖後收不到訊息，但資料不會刪除。要刪掉清單，請在封鎖前打 取消 股票代號」）：改成新版的封鎖後 30 天內刪除、可以傳「刪除我的資料」。
   - `guide.html` Thescope 段上方的註解（指令對照）一起更新。
   - `index.html` Thescope 卡的三步驟：改成點選單「新增追蹤」；卡片上方的註解一起更新。
   - 核對門檻、8 檔、100 字、內建三檔、代號格式是否和新版程式一致（以當時要部署的 commit 為準）。
7. 核對 `privacy.html` 的處理者（LINE、AWS、Google Gemini、Serper、Tavily、Yahoo Finance、臺灣證券交易所）、各自收到什麼、「用來做什麼」（大跌提醒、週報、重要財經消息、使用次數、系統執行紀錄）是否和新版一致。

### LifeScope 新版上線時（1,000 次試算改在瀏覽器裡跑）

已在 2026-12 LifeScope 新版上線當天完成：隱私權頁、使用說明的「不會上傳」，以及下面的按鈕改名。以後 LifeScope 再改按鈕名稱，照 `guide.html` 的 LifeScope 註解，`guide.html` 與 `index.html` 一起改。

1. `privacy.html` 的 LifeScope 段：「數字會送到雲端計算」那一項已改成「也在你的手機或電腦裡完成，不會上傳」。
2. `guide.html` 的 LifeScope 段：「你的數字會上傳嗎？」已改成全部在本機計算。
3. 按鈕改名（LifeScope `lib/labels.ts`）：`guide.html` 與 `index.html` 的 LifeScope 段已換掉——免費開始沙盤推演 → 開始試算、蒙地卡羅壓測 → 1,000 種未來試算、退休提領期 → 退休花用期、執行 1,000 次蒙地卡羅模擬 → 開始 1,000 種未來試算。完整對照在 `guide.html` 的 LifeScope 註解。

## 本機預覽

```
python -m http.server 8000
```

然後打開 http://localhost:8000/ 。（直接雙擊 HTML 檔，部分預覽工具會擋掉樣式表。）

## 發布前檢查

1. 沒有 JavaScript：`grep -ril "<script" *.html assets/` 不應有結果。
2. 沒有 inline 樣式：`grep -rnE "style=|<style" *.html` 不應有結果。
3. 外部網址只有允許的：`grep -rio "https\?://[^\"' <]*" *.html assets/` 只應出現四個工具網址、兩個工具的隱私權頁、GitHub Issues、本站 canonical；另外 `icon.svg` 的 `xmlns` 與 CSS 列印規則的 `a[href^="https"]` 不是對外請求。
4. 所有內部連結都指向存在的檔案。
5. 手機 375px 寬、瀏覽器放大 200% 都不需要左右捲動。
6. 改過顏色就重算下面的對比表（WCAG 公式），每組都要 ≥ 4.5:1（非文字 ≥ 3:1）。
7. Lighthouse 無障礙 ≥ 95（易讀標準第 5 節）。

## 顏色對比（`assets/site.css`）

### 淺色（預設）

| 用途 | 文字色 | 背景色 | 對比 |
|---|---|---|---|
| 內文／頁面底色 | `--text` #1c1f23 | `--bg` #f7f6f2 | 15.30:1 |
| 內文／卡片、頁首 | `--text` #1c1f23 | `--surface` #ffffff | 16.54:1 |
| 內文／頁尾 | `--text` #1c1f23 | `--surface-2` #eeede8 | 14.11:1 |
| 次要文字／頁面底色 | `--text-2` #454c56 | `--bg` #f7f6f2 | 8.02:1 |
| 次要文字／卡片 | `--text-2` #454c56 | `--surface` #ffffff | 8.67:1 |
| 頁尾文字／頁尾 | `--text-2` #454c56 | `--surface-2` #eeede8 | 7.40:1 |
| 連結／頁面底色 | `--link` #0a4f9e | `--bg` #f7f6f2 | 7.40:1 |
| 連結、次要按鈕文字／卡片 | `--link` #0a4f9e | `--surface` #ffffff | 8.00:1 |
| 頁尾連結／頁尾 | `--link` #0a4f9e | `--surface-2` #eeede8 | 6.82:1 |
| 連結／提醒框 | `--link` #0a4f9e | `--note-bg` #fff5d6 | 7.35:1 |
| 連結滑過／頁面底色 | `--link-hover` #073a75 | `--bg` #f7f6f2 | 10.38:1 |
| 連結滑過／卡片 | `--link-hover` #073a75 | `--surface` #ffffff | 11.22:1 |
| 頁尾連結滑過／頁尾 | `--link-hover` #073a75 | `--surface-2` #eeede8 | 9.57:1 |
| 次要按鈕滑過 | `--link-hover` #073a75 | `--secondary-hover-bg` #e7eef8 | 9.61:1 |
| 主要按鈕、跳到主要內容 | `--primary-text` #ffffff | `--primary-bg` #0a4f9e | 8.00:1 |
| 主要按鈕滑過 | `--primary-text` #ffffff | `--primary-bg-hover` #073a75 | 11.22:1 |
| 導覽列目前頁面 | `--text` #1c1f23 | `--current-bg` #e3ebf6 | 13.77:1 |
| 「準備中」標籤 | `--badge-text` #5a3b00 | `--badge-bg` #fff0c2 | 8.98:1 |
| 提醒框文字 | `--text` #1c1f23 | `--note-bg` #fff5d6 | 15.19:1 |
| 「準備中，還不能打開」框 | `--soon-text` #3a414b | `--soon-bg` #eceef1 | 8.87:1 |
| 按鍵、指令文字 | `--text` #1c1f23 | `--code-bg` #eef1f5 | 14.60:1 |
| 步驟編號圓圈 | `--step-text` #ffffff | `--step-bg` #0a4f9e | 8.00:1 |
| 焦點框（非文字）／頁面底色 | `--focus` #c2410c | `--bg` #f7f6f2 | 4.79:1 |
| 焦點框（非文字）／卡片 | `--focus` #c2410c | `--surface` #ffffff | 5.18:1 |
| 焦點框（非文字）／頁尾 | `--focus` #c2410c | `--surface-2` #eeede8 | 4.42:1 |
| 「準備中」虛線框（非文字） | `--line` #6f7781 | `--soon-bg` #eceef1 | 3.90:1 |

### 深色（`prefers-color-scheme: dark`）

| 用途 | 文字色 | 背景色 | 對比 |
|---|---|---|---|
| 內文／頁面底色 | `--text` #eef0f2 | `--bg` #111315 | 16.30:1 |
| 內文／卡片、頁首 | `--text` #eef0f2 | `--surface` #1a1d21 | 14.80:1 |
| 內文／頁尾 | `--text` #eef0f2 | `--surface-2` #202328 | 13.80:1 |
| 次要文字／頁面底色 | `--text-2` #c4cad2 | `--bg` #111315 | 11.28:1 |
| 次要文字／卡片 | `--text-2` #c4cad2 | `--surface` #1a1d21 | 10.25:1 |
| 頁尾文字／頁尾 | `--text-2` #c4cad2 | `--surface-2` #202328 | 9.55:1 |
| 連結／頁面底色 | `--link` #93c5fd | `--bg` #111315 | 10.33:1 |
| 連結、次要按鈕文字／卡片 | `--link` #93c5fd | `--surface` #1a1d21 | 9.38:1 |
| 頁尾連結／頁尾 | `--link` #93c5fd | `--surface-2` #202328 | 8.74:1 |
| 連結／提醒框 | `--link` #93c5fd | `--note-bg` #2a2410 | 8.57:1 |
| 連結滑過／頁面底色 | `--link-hover` #bfdbfe | `--bg` #111315 | 13.10:1 |
| 連結滑過／卡片 | `--link-hover` #bfdbfe | `--surface` #1a1d21 | 11.90:1 |
| 頁尾連結滑過／頁尾 | `--link-hover` #bfdbfe | `--surface-2` #202328 | 11.09:1 |
| 次要按鈕滑過 | `--link-hover` #bfdbfe | `--secondary-hover-bg` #1f2a38 | 10.22:1 |
| 主要按鈕、跳到主要內容 | `--primary-text` #0b1622 | `--primary-bg` #93c5fd | 10.11:1 |
| 主要按鈕滑過 | `--primary-text` #0b1622 | `--primary-bg-hover` #bfdbfe | 12.83:1 |
| 導覽列目前頁面 | `--text` #eef0f2 | `--current-bg` #243041 | 11.68:1 |
| 「準備中」標籤 | `--badge-text` #fde49a | `--badge-bg` #3b2f0c | 10.48:1 |
| 提醒框文字 | `--text` #eef0f2 | `--note-bg` #2a2410 | 13.53:1 |
| 「準備中，還不能打開」框 | `--soon-text` #d5dae0 | `--soon-bg` #262a30 | 10.26:1 |
| 按鍵、指令文字 | `--text` #eef0f2 | `--code-bg` #262a30 | 12.62:1 |
| 步驟編號圓圈 | `--step-text` #0b1622 | `--step-bg` #93c5fd | 10.11:1 |
| 焦點框（非文字）／頁面底色 | `--focus` #fdba74 | `--bg` #111315 | 11.04:1 |
| 焦點框（非文字）／卡片 | `--focus` #fdba74 | `--surface` #1a1d21 | 10.03:1 |
| 焦點框（非文字）／頁尾 | `--focus` #fdba74 | `--surface-2` #202328 | 9.35:1 |
| 「準備中」虛線框（非文字） | `--line` #8a929d | `--soon-bg` #262a30 | 4.59:1 |

### 列印（`@media print`）

列印時，會印出來的文字、底色、框線色票全部改成黑 #000000 與白 #ffffff（21:1），淺色、深色模式都一樣。深色模式下沒重設的色票會沿用深色值（例如「準備中」標籤 #fde49a 印在白紙上只有 1.25:1），所以新增會印出來的色票時，也要在 `@media print` 裡重設。

計算方式：WCAG 2.x 相對亮度公式 `(L1 + 0.05) / (L2 + 0.05)`。最後計算日期：2026-12-09（只新增列印一節，螢幕色票沒有改）。
