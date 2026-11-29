# 中文

## 老爺華廈論壇 — 後端 API

小社區住戶論壇的後端 API：登入、註冊審核、公告、文章與回覆、文件的上傳與下載、成員管理。這份文件分成兩個獨立的部分，請依需求閱讀：

- **[專案報告](#專案報告)**：這個系統是什麼、怎麼串起來的、為什麼這樣設計。
- **[架設 SOP](#架設-sop)**：從零在本機跑起來、部署到 Render 的步驟。

這兩部分刻意分開，不要交叉閱讀；報告是背景知識，SOP 是操作手冊。

---

## 專案報告

### 這是什麼

給一個社區的住戶用的小論壇，規模以一百人左右為準。住戶用 Google 帳號登入，註冊後要經過審核才能使用。功能刻意保持精簡：公告、文章與回覆（都可以附圖）、文件下載，以及新增公告、上傳文件、管理成員的後台。

這支 repo 是後端，用 Flask 寫，資料存在 PostgreSQL。前端在另一支 repo [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web)，兩者只透過這裡的 JSON API 溝通。

### 系統架構

```
minyou-t-forum/                 總覽用的 repo，把下面兩支掛在一起，本身不部署
├── minyou-t-forum-backend/     ← 這支 repo：Flask API，部署在 Render
└── minyou-t-forum-web/         前端：靜態網頁，部署在 GitHub Pages
```

```
瀏覽器（前端）
   │  ① 用 Google 登入，拿到 Google 的 ID Token
   │  ② POST /auth/login：用 ID Token 換論壇自己的登入憑證
   │  ③ 之後每個請求都帶 Authorization: Bearer <登入憑證>
   ▼
後端（這支 repo）──── PostgreSQL：成員、登入憑證、公告、文章、回覆、附圖、操作紀錄
   │
   ├──── Google Drive：社區文檔的檔案（用服務帳號讀一個資料夾）
   └──── Apps Script：代替後端把檔案放進那個資料夾（用資料夾主人的身分執行）
```

### 登入憑證為什麼不直接用 Google 的

Google 的 ID Token 效期只有一小時左右，拿來當每個請求的憑證，使用者每小時就會被登出一次。所以它只在 `POST /auth/login` 用一次，換成後端自己發的登入憑證（`auth_utils/sessions.py`）：

- 一串隨機的字，本身不帶資訊；資料庫只存它的 SHA-256，資料庫外洩也拿不到能用的憑證。
- 有效期是滑動的：連續 90 天沒用才失效。最後使用時間超過 60 秒才更新一次，不會每個請求都寫資料庫。
- 帳號被停用時，他所有的憑證一起作廢，之後恢復也不會復活。後台也可以讓一個人「登出他所有的裝置」，帳號不會被停用。
- 一個帳號最多留 10 張憑證，登入時把最舊的作廢。

連不上 Google 時回 503，不回 401：那不代表憑證是假的，前端不該把人登出。

### 權限為什麼每個請求都重查

憑證只回答「這是誰」。能不能用論壇、是什麼角色，每個請求都另外查 `users` 表，不寫進憑證也不快取，所以停用帳號、調整角色都是下一個請求就生效。這也是憑證敢活 90 天的原因。

| 層 | 條件 | 不通過時 |
|---|---|---|
| 已登入 | 憑證查得到、沒過期 | 401 `not_signed_in` |
| 已審核 | `users` 表裡有他，而且狀態是已審核 | 403 `unregistered`、`pending` 或 `disabled` |
| 角色 | 夠不夠格做這件事 | 403 `forbidden` |

三種「已登入但不能用」用不同的代碼，前端才知道該顯示註冊表單、審核中，還是帳號無法使用。規則集中在 `auth_utils/access.py`。

### 為什麼任何 Google 帳號都能登入

還沒註冊的人要先登入，才能填註冊表單、看到自己的審核狀態；所以登入只代表「知道你是誰」。註冊時角色一律是一般使用者、狀態一律是審核中，請求裡多送的值不採用；已經有帳號的人不能再註冊，被停用的人才沒辦法重新註冊復活。帳號就是 Google 驗證過的 email，一律存小寫，不看請求裡送來的 email。

### 三種角色怎麼分

| 動作 | 一般使用者 | 版主 | 管理員 |
|---|---|---|---|
| 看公告、文章與回覆，下載文件 | ✓ | ✓ | ✓ |
| 發文章、回覆；改或刪自己寫的 | ✓ | ✓ | ✓ |
| 新增、編輯、刪除公告 | | ✓ | ✓ |
| 編輯、刪除別人的文章與回覆 | | ✓ | ✓ |
| 後台：上傳、刪除文檔 | | ✓ | ✓ |
| 後台：一般使用者的審核、停用與恢復、改名稱與戶號 | | ✓ | ✓ |
| 改角色；修改版主與管理員的帳號；看操作紀錄 | | | ✓ |

- 誰都不能改自己的角色與狀態：唯一的管理員把自己降級或停用，就沒有人能改回來了。
- `FIRST_ADMIN_EMAIL` 指定的帳號，只在論壇裡還沒有任何管理員時，登入就成為管理員。已經有管理員之後它跟其他帳號一樣，被停用或降級後重新登入也不會自己恢復，這個帳號被盜時才鎖得住。
- 版主與管理員一定是已審核的帳號：後端會檢查，資料庫也有一條跨欄位的限制（`role = 'member' OR status = 'approved'`）。

### 兩個人同時改同一筆資料

- **後台改帳號**要帶 `expected`（畫面載入時的名稱、戶號、角色、狀態）。後端先鎖住那一筆（`SELECT … FOR UPDATE`）再比對，對不上回 409 `member_changed`，舊的畫面不會把別人剛做的修改（例如剛停用）蓋回去。鎖住再檢查，「能不能改」與「寫入」之間也沒有空檔。
- **編輯公告與文章**要帶版本號（`version`），每改一次加一；對不上回 409 `edit_conflict`，不會直接蓋掉先存的那一份。

### 管理操作紀錄

版主與管理員做的事記在 `admin_actions` 表：公告的發、改、刪；改或刪別人的文章、刪別人的回覆；文檔的上傳與刪除；審核、停用、恢復、改角色、改名稱或戶號、讓人登出所有裝置。被拒絕的特權操作也記。只有管理員看得到。

- 每一筆只有時間、誰、動作代碼、對象、成功或被拒，不記內文、秘密、登入憑證、IP。
- 成功的操作跟操作本身同一筆交易，操作沒成功就不留紀錄。文檔要連到外面的服務，所以先記下、外面沒做成再拿掉。
- 被拒絕時原本的交易會取消，所以另開交易記。被拒絕的請求誰都送得出來，同一個人、同一種動作一分鐘只記一筆，不然一直送就能把紀錄灌滿。
- 保留 180 天，每次寫入時順便刪掉更舊的，不另外排程。

### 怎麼擋住狂打 API、狂發文章

限制都是每個帳號各算各的（`auth_utils/guard.py`），一個人亂來不會害所有人被擋。超過就回 429 並說明多久之後可以再試，不會被停用。

| 限制 | 數字 | 怎麼算 |
|---|---|---|
| 請求的頻率 | 每分鐘 120 個 | 記在記憶體 |
| 發文章 | 10 分鐘 5 篇、一天 30 篇 | 數資料庫 |
| 回覆 | 10 分鐘 20 則、一天 200 則 | 數資料庫 |
| 發公告（版主） | 10 分鐘 5 則、一天 20 則 | 數資料庫 |
| 上傳文檔（版主） | 10 分鐘 10 個、一天 50 個、一天合計 200 MB | 數 `document_uploads` 表 |
| 登入 | 同一個來源每分鐘 30 次；同一個 Google 帳號 10 分鐘 10 次 | 記在記憶體 |

- 請求頻率記在記憶體：每個請求都會經過這一關，為它每次寫資料庫反而更花資源。代價是服務只能跑一個行程，重啟時計數歸零。
- 寫入的數量直接數資料庫，數之前先拿這個人的 advisory lock，同一個人同時送出好幾篇時才不會都數到「還沒超過」。鎖在讀完請求內容之後才拿：手機傳內容可能要好幾秒，不能拿著鎖等。
- 公告與上傳的上限是給版主的，免得一位版主就能用附圖塞滿資料庫的免費額度，或塞滿存放文檔那個帳號的雲端硬碟。
- 管理員不受頻率與寫入數量的限制：唯一的管理員被擋在外面，就沒有人能處理了。
- 「同一個來源」看的是代理伺服器接在 `X-Forwarded-For` 最後面的位址；前面的部分是請求自己帶的，可以亂填。

### 內文為什麼只存純文字

內文原樣存進資料庫，後端不轉換、不跳脫；前端一律當成文字顯示，不當 HTML，使用者打的 `<script>` 只會原樣出現。這是最不容易出錯的做法，之後要加格式也不用轉換舊資料。字數算的是 Unicode 字元數，前端要用同一種算法。

### 文件為什麼經過後端下載

社區文檔放在 Google Drive 的一個資料夾，後端用服務帳號（檢視者、唯讀權限）讀它。檔案不公開，下載一律經過後端，所以只有已審核的成員拿得到；下載前先確認檔案真的在指定的資料夾裡，服務帳號看得到的其他檔案才不會被拿到。

- 只列一般檔案。Google 文件、試算表這類線上格式沒有原始檔可以下載，不列。
- 文件有哪些以資料夾裡現在有什麼為準，資料庫不記。
- 文件的來源有兩種，介面相同（`documents/`）：正式環境用 Google Drive，本機開發與測試用本機資料夾。本機資料夾只接受清單裡出現過的代號，碰不到資料夾以外的檔案。

### 文檔怎麼從後台傳進個人的 Google Drive

服務帳號在 Google Drive 沒有自己的儲存空間，也不能擁有檔案，所以後端寫不進個人的雲端硬碟（[Google 官方文件](https://developers.google.com/workspace/drive/api/guides/about-shareddrives)）。寫入改由一支 Apps Script 代勞（`tools/apps_script/documents.gs`）：資料夾的主人把它部署成網頁應用程式、用主人的身分執行，檔案就算主人的。

```
瀏覽器 ──（表單上傳，帶登入憑證）──▶ 後端 ──（JSON，帶密語）──▶ Apps Script ──▶ Google Drive 的資料夾
```

- 指令碼的網址任何人都連得到，所以後端跟它之間用只有兩邊知道的密語確認身分，而且它只動設定裡那一個資料夾。
- 瀏覽器不直接連 Apps Script：密語只放在後端，權限、檔名、大小的檢查都在後端。
- 同名的檔案，新的放好之後舊的才丟進垃圾桶；刪除也是丟進垃圾桶，30 天內救得回來。
- 一個檔案最多 10 MB，只收 `validation.py` 的 `DOCUMENT_EXTENSIONS` 列的常見文件與圖片，擋掉住戶下載後可能被直接執行的檔案；Apps Script 也再擋一次，並一次只處理一個上傳或刪除。檔名保留中文，只拿掉路徑、擋掉隱藏檔與控制字元。
- 沒設定這支指令碼時，文檔照樣讀得到，只是後台不能上傳。
- 設定不對時，後台的錯誤訊息會寫該檢查哪一項設定（只有名稱，沒有值）。

存放文檔的帳號沒有寫死：後端只認 `DRIVE_FOLDER_ID`、`APPS_SCRIPT_URL`、`APPS_SCRIPT_SECRET` 三個設定，資料庫不記任何 Google Drive 的檔案代號。改由別的帳號存放時，換掉這三個設定就好，程式與資料庫都不用動。

### 附圖存在哪裡

公告與文章最多各附五張圖，瀏覽器先縮成 480P 的 JPEG 才上傳。

- 後端不假設圖片處理過：每一張都在伺服器解開、照 EXIF 轉正，再只用畫素重新存一次（`imaging.py`，用 Pillow），存進去的圖不帶拍攝位置等中繼資料。超過 400 萬畫素或任一邊超過 8000 的直接拒絕，免得一張小檔案解開時吃掉好幾 GB 的記憶體。
- 圖片存在資料庫（`stored_pictures`），不放 Google Drive：每位住戶發文都會用到，發文不該等外面的服務、也不該因為它出狀況而失敗。縮小後一張只有幾十 KB。
- 看圖要說出是哪一則公告或哪一篇文章的哪一張，用猜的拿不到別的圖；跟看內文一樣要是已審核的成員。回應讓瀏覽器留一小時，加上 `Vary: Authorization`，換帳號時會重新檢查權限。
- 內文、圖片、兩者的對應在同一筆交易裡寫入與刪除，不會留下沒人用的圖。

### 列表為什麼用 before，不用頁碼

列表一次回 20 筆，下一批帶上一批最後一筆的 id（`?before=<id>`）。用頁碼的話，翻頁時有人發新文章，第二頁的第一筆會跟第一頁的最後一筆重複。每次多拿一筆來判斷後面還有沒有，不用另外算總數。

### 為什麼不用連線池

每個請求開一條新的資料庫連線，用完就關。免費方案的主機會把閒置的服務凍結，連線池裡的連線醒來時可能已經斷了。流量很小，重新連線的成本可以忽略。資料庫要跟後端在同一個區域，不然每個請求都會慢上一大截。

### 刪除為什麼是真的刪掉

公告、文章、回覆直接從資料庫刪除，不標記成「已刪除」，每一句查詢就不用記得排除它們；代價是刪錯救不回來，所以前端刪除前會再確認。成員不會被刪除，只會被停用，舊文章的作者永遠查得到。

### 設定有問題就不啟動

必填的設定沒設、格式不對、值被引號包住，服務直接起不來，並說明是哪一個設定（`config.py`，不印出值）。帶著錯的設定跑起來，問題只會拖到某一個請求才出現。

### 檔案結構

| 位置 | 負責 |
|---|---|
| `app.py` | 路由 |
| `wsgi.py` | 正式環境的進入點 |
| `config.py` | 設定的唯一讀取點 |
| `errors.py` | 錯誤的統一格式：`{"error": 訊息, "code": 代碼}` |
| `validation.py` | 輸入檢查 |
| `imaging.py` | 附圖在伺服器重新存檔 |
| `timeutil.py` | 時間的格式：API 一律回 UTC 的 ISO 8601 |
| `auth_utils/` | `google_auth.py` 驗證 Google 憑證、`sessions.py` 登入憑證、`access.py` 權限規則、`guard.py` 防濫用 |
| `db/` | 連線、建表與補欄位（`schema.py`）、各資料表的讀寫 |
| `documents/` | 文件的清單、下載、上傳、刪除：`google_drive.py`、`local_folder.py` |
| `tools/apps_script/documents.gs` | 代替後端把文檔放進 Google Drive 的 Apps Script |
| `tools/local_db.sh` | 本機用的 PostgreSQL |
| `tools/dev_session.py` | 本機開發時不經過 Google，直接發登入憑證 |
| `tests/` | pytest 測試 |

### API 一覽

錯誤一律回 `{"error": "給人看的訊息", "code": "代碼"}`。

| 方法與路徑 | 誰可以用 | 做什麼 |
|---|---|---|
| `GET /health` | 任何人 | 服務是否活著，以及現在跑的版本。不碰資料庫 |
| `POST /auth/login` | 任何人 | 用 Google 的 ID Token 換登入憑證 |
| `POST /auth/logout` | 任何人 | 讓帶來的憑證失效 |
| `GET /auth/status` | 已登入 | 目前的狀態與角色 |
| `POST /auth/register` | 已登入、還沒有帳號 | 送出顯示名稱與戶號，建立審核中的帳號 |
| `GET /announcements`、`GET /announcements/<id>` | 已審核 | 公告列表、公告內容 |
| `POST /announcements` | 版主、管理員 | 新增公告，最多附五張圖 |
| `PUT /announcements/<id>`、`DELETE /announcements/<id>` | 版主、管理員 | 編輯（要帶 `version`）、刪除公告 |
| `GET /posts`、`GET /posts/<id>` | 已審核 | 文章列表、文章內容與回覆 |
| `POST /posts` | 已審核 | 新增文章，最多附五張圖 |
| `PUT /posts/<id>`、`DELETE /posts/<id>` | 作者本人、版主、管理員 | 編輯（要帶 `version`）、刪除文章 |
| `GET /announcements/<id>/images/<編號>`、`GET /posts/<id>/images/<編號>` | 已審核 | 一張附圖 |
| `POST /posts/<id>/replies` | 已審核 | 回覆 |
| `DELETE /replies/<id>` | 作者本人、版主、管理員 | 刪除回覆 |
| `GET /documents`、`GET /documents/<file_id>/download` | 已審核 | 文件清單、下載 |
| `GET /admin/users` | 版主、管理員 | 成員列表 |
| `PUT /admin/users/<id>` | 版主、管理員 | 改顯示名稱、戶號、角色、狀態（要帶 `expected`） |
| `DELETE /admin/users/<id>/sessions` | 版主、管理員 | 讓這個人在所有裝置上登出 |
| `GET /admin/actions?before=<id>` | 管理員 | 管理操作紀錄，新的在前、一頁 50 筆 |
| `GET /admin/documents` | 版主、管理員 | 能不能從後台上傳、檔案大小上限、收哪些副檔名 |
| `POST /admin/documents` | 版主、管理員 | 上傳一份文檔（`multipart/form-data`，欄位 `file`）。同名的檔案會被取代 |
| `DELETE /admin/documents/<file_id>` | 版主、管理員 | 刪除一份文檔 |

### 已知限制

- 任何 Google 帳號都能登入並送出註冊；有人亂送時，在後台停用他。
- 沒登入的請求只有 `/auth/login` 有次數限制，其他的要靠主機前面的防護。
- 請求頻率與登入次數記在記憶體，服務重啟或休眠之後歸零，而且服務只能跑一個行程。
- 沒有資料庫遷移工具：啟動時建立還不存在的表，並執行 `db/schema.py` 裡可以重複執行的 `MIGRATIONS`；改型別這類修改要另外手動執行 SQL。
- `FIRST_ADMIN_EMAIL` 只在沒有管理員時生效。還有其他管理員、但所有管理員都進不來時，論壇裡沒有辦法救回來，要直接改資料庫。
- 文件清單每次都向 Google Drive 查，沒有快取。
- 上傳的文檔一個最多 10 MB，整個檔案會先讀進後端的記憶體。
- 附圖只能在新增時選，之後不能更換。
- 沒有通知、沒有搜尋。
- 讀寫 Google Drive 的部分，自動測試用的是假的回應；Apps Script 在 Google 那邊執行，不在自動測試的範圍內。

---

# 架設 SOP / Setup Guide

## Part A. 本機執行

### 1. 安裝 Python 與 PostgreSQL

需要 Python 3.15（版本寫在 `.python-version`）與 PostgreSQL 18。在 macOS 用 Homebrew 安裝 PostgreSQL：

```bash
brew install postgresql@18
```

### 2. 建立虛擬環境、安裝套件

虛擬環境是只屬於這個專案的 Python 環境，裝在 `.venv/` 資料夾裡，不會影響電腦上其他的專案。

```bash
python3.15 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
```

### 3. 啟動本機資料庫

```bash
tools/local_db.sh start
```

第一次執行會在 `.localdb/` 建立一個本機的 PostgreSQL 與開發用、測試用兩個資料庫，最後印出兩行連線字串（`DATABASE_URL`、`TEST_DATABASE_URL`）。它不是系統服務，電腦重開機後要再執行一次；要停止就執行 `tools/local_db.sh stop`。

### 4. 設定環境變數

`.env` 是放本機設定的檔案，不會進版本控制。

```bash
cp .env.example .env
```

打開 `.env` 填兩個值，其他的用預設值就可以（`DATABASE_URL` 的預設值就是上一步印出的那一行）：

- `GOOGLE_CLIENT_ID`：Google 登入用的 OAuth 用戶端 ID。到 Google Cloud Console 建立，類型選「網頁應用程式」，把 `http://localhost:8180` 加進「已授權的 JavaScript 來源」。
- `FIRST_ADMIN_EMAIL`：你自己的 Google 帳號。用它登入就是管理員。

### 5. 啟動

```bash
.venv/bin/python app.py
```

服務在 `http://localhost:5180`，資料表會在啟動時自動建好。打開 `http://localhost:5180/health`，看到 `{"status":"ok","version":"…"}` 就是起來了。接著照 [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web) 的說明啟動前端。

## Part B. 部署到 Render

資料庫用 Neon，後端用 Render。**兩邊要選同一個區域。**

1. **Neon**：建立專案，PostgreSQL 選 18，選好區域（建好之後不能改），複製連線字串。資料表不用自己建。
2. **Google Drive**：在 Google Cloud Console 啟用 Google Drive API、建立服務帳號並下載 JSON 金鑰；把放文件的資料夾分享給服務帳號的 email（結尾是 `.iam.gserviceaccount.com`），權限選「檢視者」。
3. **Render**：New → Web Service，選這支 repo。

   | 欄位 | 值 |
   |---|---|
   | Language | Python 3 |
   | Region | 跟 Neon 同一區 |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `gunicorn wsgi:app --workers 1 --threads 8 --timeout 120` |
   | Health Check Path | `/health` |

   Python 的版本不用設定，Render 會讀 `.python-version`。

4. **環境變數**：照 Part C 的表填，值的前後不要加引號。
5. 部署完成後打開 `https://<你的服務>.onrender.com/health`，看到 `{"status":"ok","version":"…"}` 就是起來了。設定有錯的話服務起不來，Logs 裡會寫是哪一個設定。
6. **開啟後台的文檔上傳**（不做的話文檔照樣讀得到，只是後台不能上傳）：
   1. 用文件資料夾主人的 Google 帳號打開 `https://script.google.com/home`，建立新專案，把 `tools/apps_script/documents.gs` 的內容整個貼進去，取代原本的內容。
   2. 專案設定 → 指令碼屬性，加兩個：`SECRET`（自己取一串夠長的亂碼）、`FOLDER_ID`（跟 `DRIVE_FOLDER_ID` 一樣）。
   3. 部署 → 新增部署作業 → 類型選「網頁應用程式」，執行身分選「我」，誰可以存取選「所有人」。第一次會要求授權存取 Google Drive，並提醒這個應用程式未經 Google 驗證：它是你自己部署給自己用的，按「進階」繼續即可。
   4. 把部署後的網址（結尾是 `/exec`）填進 Render 的 `APPS_SCRIPT_URL`，剛剛那串亂碼填進 `APPS_SCRIPT_SECRET`。
   5. 到後台的「文檔」上傳一個檔案試試看。失敗的話，畫面上的訊息會寫該檢查哪一項設定。

## Part C. 環境變數總覽

| 名稱 | 必填 | 說明 |
|---|---|---|
| `DATABASE_URL` | 必填 | PostgreSQL 的連線字串 |
| `ALLOWED_ORIGINS` | 必填 | 允許呼叫這個 API 的前端來源，逗號分隔。只有網域與 port，不含路徑，結尾沒有斜線。前端放在 GitHub Pages 的話是 `https://<帳號>.github.io` |
| `GOOGLE_CLIENT_ID` | 必填 | Google 登入用的 OAuth 用戶端 ID。前端的 `js/config.js` 要填同一個 |
| `FIRST_ADMIN_EMAIL` | 必填 | 第一位管理員的 Google 帳號 |
| `SERVICE_ACCOUNT_JSON` | 正式環境必填 | 服務帳號金鑰檔的完整內容 |
| `DRIVE_FOLDER_ID` | 正式環境必填 | 文件資料夾的代號，就是資料夾網址最後那一段 |
| `APPS_SCRIPT_URL`、`APPS_SCRIPT_SECRET` | 選填，兩個要一起填 | Apps Script 的網址與密語。有填，後台才能上傳、刪除文檔 |
| `DOCUMENTS_DIR` | 本機必填 | 本機的文件資料夾，跟上面四個擇一 |
| `SESSION_IDLE_DAYS` | 選填，預設 90 | 登入憑證連續幾天沒用就失效 |
| `PORT` | 選填，預設 5180 | 本機啟動用的 port |

---

# English

## 老爺華廈論壇 — Backend API

The backend API of a small residents' forum: sign-in, registration review, announcements, posts and replies, document uploads and downloads, and member management. This document has two independent parts; read whichever you need:

- **[Project Report](#project-report)**: what this system is, how it fits together, and why it is designed this way.
- **[Setup Guide](#setup-guide)**: the steps to run it locally from scratch and deploy it to Render.

The two parts are deliberately separate; don't cross-read them. The report is background, the guide is an operating manual.

---

## Project Report

### What This Is

A small forum for the residents of one community, sized for about a hundred people. Residents sign in with a Google account and must be reviewed after registering. The feature set is deliberately small: announcements, posts and replies (both can carry pictures), document downloads, and an admin page for adding announcements, uploading documents and managing members.

This repo is the backend, written with Flask and storing data in PostgreSQL. The frontend lives in a separate repo, [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web); the two talk only through the JSON API here.

### System Architecture

```
minyou-t-forum/                 Overview repo that mounts the two below; never deployed itself
├── minyou-t-forum-backend/     ← this repo: Flask API, deployed on Render
└── minyou-t-forum-web/         Frontend: static pages, deployed on GitHub Pages
```

```
Browser (frontend)
   │  ① Sign in with Google and receive Google's ID Token
   │  ② POST /auth/login: exchange the ID Token for the forum's own session token
   │  ③ Every later request carries Authorization: Bearer <session token>
   ▼
Backend (this repo) ──── PostgreSQL: members, sessions, announcements, posts, replies, pictures, action log
   │
   ├──── Google Drive: the community documents (one folder, read with a service account)
   └──── Apps Script: puts files into that folder on the backend's behalf (runs as the folder's owner)
```

### Why Not Use Google's Token as the Session

Google's ID Token lasts about an hour; used on every request, it would sign people out hourly. So it is used once, in `POST /auth/login`, and exchanged for the backend's own session token (`auth_utils/sessions.py`):

- A random string carrying no information; the database stores only its SHA-256, so a database leak yields no usable token.
- Expiry is sliding: it expires after 90 consecutive days of no use. The last-used time is updated at most once a minute, so not every request writes to the database.
- Disabling an account invalidates all of its tokens, and they don't come back if it is restored. The admin page can also sign a person out of every device without disabling the account.
- An account keeps at most 10 tokens; the oldest are invalidated at sign-in.

When Google can't be reached the answer is 503, not 401: that doesn't mean the token is forged, and the frontend shouldn't sign the user out.

### Why Permissions Are Re-checked on Every Request

The token only answers "who is this". Whether that person may use the forum, and in what role, is looked up in `users` on every request, neither stored in the token nor cached, so disabling an account or changing a role takes effect on the next request. That is also why a token can live for 90 days.

| Layer | Condition | When it fails |
|---|---|---|
| Signed in | The token exists and hasn't expired | 401 `not_signed_in` |
| Approved | The person is in `users` with status approved | 403 `unregistered`, `pending` or `disabled` |
| Role | The role is high enough for this action | 403 `forbidden` |

The three "signed in but not allowed" cases use different codes so the frontend knows whether to show the registration form, the under-review notice or the account-unavailable notice. The rules live in `auth_utils/access.py`.

### Why Any Google Account Can Sign In

Someone who hasn't registered must sign in first to fill in the registration form and see their review status, so signing in only means "we know who you are". Registration always creates a regular user under review, ignoring extra values in the request; someone who already has an account can't register again, so a disabled person can't come back by re-registering. The account is the Google-verified email, stored in lowercase; emails sent in the request are ignored.

### How the Three Roles Divide

| Action | Regular user | Moderator | Administrator |
|---|---|---|---|
| Read announcements, posts and replies; download documents | ✓ | ✓ | ✓ |
| Write posts and replies; edit or delete their own | ✓ | ✓ | ✓ |
| Create, edit and delete announcements | | ✓ | ✓ |
| Edit and delete other people's posts and replies | | ✓ | ✓ |
| Admin page: upload and delete documents | | ✓ | ✓ |
| Admin page: review, disable and restore regular users; change their name and unit number | | ✓ | ✓ |
| Change roles; change moderators' and administrators' accounts; read the action log | | | ✓ |

- Nobody can change their own role or status: if the only administrator demoted or disabled themselves, nobody could undo it.
- The account named by `FIRST_ADMIN_EMAIL` becomes an administrator at sign-in only while the forum has no administrator. After that it is like any other account and isn't restored by signing in again after being disabled or demoted, so it can be locked out if it is ever stolen.
- Moderators and administrators are always approved accounts: the backend checks this, and the database has a cross-column constraint too (`role = 'member' OR status = 'approved'`).

### Two People Changing the Same Record

- **Changing an account** on the admin page carries `expected` (the name, unit number, role and status the page loaded). The backend locks the row (`SELECT … FOR UPDATE`) and compares; a mismatch answers 409 `member_changed`, so a stale page can't write over someone else's change (such as a fresh disable). Locking before checking also leaves no gap between "may this be changed" and the write.
- **Editing an announcement or post** carries a version number (`version`) that goes up with every edit; a mismatch answers 409 `edit_conflict` instead of overwriting the copy saved first.

### Admin Action Log

What moderators and administrators do is recorded in the `admin_actions` table: creating, editing and deleting announcements; editing or deleting other people's posts and deleting their replies; uploading and deleting documents; approving, disabling, restoring, changing roles, changing names or unit numbers, and signing people out of every device. Refused privileged operations are recorded too. Only administrators can read it.

- Each row holds only the time, who, an action code, the target and whether it succeeded or was refused; no body text, secrets, session tokens or IP addresses.
- A successful operation is recorded in the same transaction as the operation, so a failed operation leaves no row. Documents involve an outside service, so the row is written first and removed if the outside step fails.
- A refusal cancels the original transaction, so it is recorded in a separate one. Anyone can send a refused request, so the same person and action are recorded at most once a minute; otherwise repeated requests could flood the log.
- Rows are kept for 180 days; older rows are deleted whenever a new row is written, with no separate schedule.

### How Hammering the API and Flooding Posts Are Stopped

Every limit is counted per account (`auth_utils/guard.py`), so one person misbehaving doesn't block everyone. Going over returns 429 with how long to wait; it never disables the account.

| Limit | Number | How it is counted |
|---|---|---|
| Request rate | 120 per minute | In memory |
| Posts | 5 per 10 minutes, 30 per day | Counted in the database |
| Replies | 20 per 10 minutes, 200 per day | Counted in the database |
| Announcements (moderators) | 5 per 10 minutes, 20 per day | Counted in the database |
| Document uploads (moderators) | 10 per 10 minutes, 50 per day, 200 MB per day in total | Counts the `document_uploads` table |
| Sign-ins | 30 per minute from one source; 10 per 10 minutes per Google account | In memory |

- The request rate is kept in memory: every request passes this gate, and writing to the database each time would cost more than it saves. The cost is that the service runs one process and the counts reset on restart.
- Write counts come straight from the database, after taking that person's advisory lock, so several posts sent at once can't all count "not over yet". The lock is taken only after the request body is read: sending it from a phone can take seconds, and that wait must not hold the lock.
- The announcement and upload limits are for moderators, so that one moderator can't fill the database's free tier with pictures or fill the Google Drive of the account that holds the documents.
- Administrators are exempt from the rate and write limits: if the only administrator were locked out, nobody could deal with it.
- "One source" means the address the proxy appends at the end of `X-Forwarded-For`; the earlier entries come from the request itself and can be made up.

### Why Bodies Are Stored as Plain Text

Bodies are stored exactly as typed, neither converted nor escaped; the frontend always shows them as text, never as HTML, so a typed `<script>` is simply displayed. This is the hardest approach to get wrong, and adding formatting later needs no conversion of old data. Lengths are counted in Unicode characters, and the frontend must count the same way.

### Why Documents Are Downloaded Through the Backend

The community documents sit in one Google Drive folder that the backend reads with a service account (viewer, read-only scope). The files aren't public; every download goes through the backend, so only approved members get them. Before downloading, the backend confirms the file is in the configured folder, so other files the service account can see stay out of reach.

- Only ordinary files are listed. Online formats such as Google Docs and Sheets have no original file to download.
- Which documents exist is whatever the folder holds right now; the database keeps no record of them.
- There are two sources with the same interface (`documents/`): Google Drive in production, a local folder for development and tests. The local folder accepts only ids that appeared in its listing, so nothing outside the folder can be reached.

### How Documents Get from the Admin Page into a Personal Google Drive

A service account has no storage of its own in Google Drive and cannot own files, so the backend can't write into a personal drive ([Google's documentation](https://developers.google.com/workspace/drive/api/guides/about-shareddrives)). Writing is delegated to an Apps Script (`tools/apps_script/documents.gs`) that the folder's owner deploys as a web app running as the owner, so the files belong to the owner.

```
Browser ──(form upload, with the session token)──▶ Backend ──(JSON, with the secret)──▶ Apps Script ──▶ the Google Drive folder
```

- Anyone can reach the script's URL, so the backend and the script recognise each other by a secret only the two know, and the script touches only the one configured folder.
- The browser never talks to the Apps Script: the secret lives only on the backend, and the permission, name and size checks happen there.
- For a file with the same name, the old one goes to the trash only after the new one is in place; deleting also uses the trash, recoverable for 30 days.
- One file may be at most 10 MB, and only the common document and picture types listed in `DOCUMENT_EXTENSIONS` in `validation.py` are accepted, keeping out files a resident might run straight after downloading; the Apps Script checks again and handles one upload or delete at a time. File names keep their Chinese characters; only the path is dropped, and hidden files and control characters are refused.
- Without the script configured, documents can still be read; the admin page just can't upload.
- When a setting is wrong, the error on the admin page says which setting to check (by name, never by value).

The account that holds the documents isn't hard-coded: the backend knows only `DRIVE_FOLDER_ID`, `APPS_SCRIPT_URL` and `APPS_SCRIPT_SECRET`, and the database records no Google Drive file ids. Moving the documents to another account means replacing those three settings; neither code nor database changes.

### Where Pictures Are Stored

Announcements and posts carry up to five pictures each, shrunk to 480p JPEGs in the browser before upload.

- The backend doesn't assume a picture was processed: each one is decoded on the server, turned upright by its EXIF tag and saved again from its pixels alone (`imaging.py`, using Pillow), so stored pictures carry no location or other metadata. Pictures over 4 megapixels or 8000 pixels on either side are refused, so a tiny file can't take gigabytes of memory to decode.
- Pictures live in the database (`stored_pictures`), not Google Drive: every resident uses them when posting, and posting shouldn't wait on an outside service or fail when it has trouble. A shrunk picture is a few dozen KB.
- A picture is requested by naming both the announcement or post and the picture, so others can't be reached by guessing; reading one needs an approved member, like the text. Responses may be cached for an hour and carry `Vary: Authorization`, so permission is checked again when the account changes.
- The text, the pictures and their links are written and deleted in one transaction, so no unused pictures are left behind.

### Why Lists Use `before` Instead of Page Numbers

A list returns 20 items; the next batch is requested with the last item's id (`?before=<id>`). With page numbers, a new post while paging would make the first item of page two repeat the last of page one. One extra row is fetched to tell whether more follow, so no count is needed.

### Why There Is No Connection Pool

Each request opens a database connection and closes it afterwards. Free-tier hosts freeze idle services, and a pooled connection may be dead when the service wakes. Traffic is tiny, so reconnecting costs nothing noticeable. The database must be in the same region as the backend, or every request becomes much slower.

### Why Deleting Really Deletes

Announcements, posts and replies are removed from the database rather than marked deleted, so no query has to remember to exclude them; the cost is that a mistaken delete can't be undone, so the frontend asks first. Members are never deleted, only disabled, so the author of an old post can always be found.

### A Broken Setting Stops the Service from Starting

If a required setting is missing, malformed or wrapped in quotes, the service refuses to start and names the setting (`config.py`, never printing the value). Running with a broken setting only postpones the problem to some later request.

### File Structure

| Location | Responsibility |
|---|---|
| `app.py` | Routes |
| `wsgi.py` | Production entry point |
| `config.py` | The single place settings are read |
| `errors.py` | The uniform error format: `{"error": message, "code": code}` |
| `validation.py` | Input checks |
| `imaging.py` | Re-saving pictures on the server |
| `timeutil.py` | Time formatting: the API always returns UTC in ISO 8601 |
| `auth_utils/` | `google_auth.py` verifies Google tokens, `sessions.py` session tokens, `access.py` permission rules, `guard.py` abuse limits |
| `db/` | Connection, table creation and added columns (`schema.py`), reads and writes per table |
| `documents/` | Listing, downloading, uploading and deleting documents: `google_drive.py`, `local_folder.py` |
| `tools/apps_script/documents.gs` | The Apps Script that puts documents into Google Drive on the backend's behalf |
| `tools/local_db.sh` | Local PostgreSQL |
| `tools/dev_session.py` | Issues a session token directly during local development, bypassing Google |
| `tests/` | pytest tests |

### API Overview

Errors are always `{"error": "message for people", "code": "code"}`.

| Method and path | Who may use it | What it does |
|---|---|---|
| `GET /health` | Anyone | Whether the service is alive, and the running version. Doesn't touch the database |
| `POST /auth/login` | Anyone | Exchanges Google's ID Token for a session token |
| `POST /auth/logout` | Anyone | Invalidates the token sent with the request |
| `GET /auth/status` | Signed in | The current status and role |
| `POST /auth/register` | Signed in, no account yet | Submits a display name and unit number, creating an account under review |
| `GET /announcements`, `GET /announcements/<id>` | Approved | The announcement list; one announcement |
| `POST /announcements` | Moderator, administrator | Create an announcement, with up to five pictures |
| `PUT /announcements/<id>`, `DELETE /announcements/<id>` | Moderator, administrator | Edit (with `version`) or delete an announcement |
| `GET /posts`, `GET /posts/<id>` | Approved | The post list; one post with its replies |
| `POST /posts` | Approved | Create a post, with up to five pictures |
| `PUT /posts/<id>`, `DELETE /posts/<id>` | The author, moderator, administrator | Edit (with `version`) or delete a post |
| `GET /announcements/<id>/images/<number>`, `GET /posts/<id>/images/<number>` | Approved | One picture |
| `POST /posts/<id>/replies` | Approved | Reply |
| `DELETE /replies/<id>` | The author, moderator, administrator | Delete a reply |
| `GET /documents`, `GET /documents/<file_id>/download` | Approved | The document list; download |
| `GET /admin/users` | Moderator, administrator | The member list |
| `PUT /admin/users/<id>` | Moderator, administrator | Change display name, unit number, role and status (with `expected`) |
| `DELETE /admin/users/<id>/sessions` | Moderator, administrator | Sign the person out of every device |
| `GET /admin/actions?before=<id>` | Administrator | The admin action log, newest first, 50 per page |
| `GET /admin/documents` | Moderator, administrator | Whether uploads are possible, the size limit and the accepted extensions |
| `POST /admin/documents` | Moderator, administrator | Upload a document (`multipart/form-data`, field `file`). A file with the same name is replaced |
| `DELETE /admin/documents/<file_id>` | Moderator, administrator | Delete a document |

### Known Limitations

- Any Google account can sign in and submit a registration; disable abusers on the admin page.
- Of the requests without a session, only `/auth/login` is limited; the rest relies on protection in front of the host.
- The request rate and sign-in counts are kept in memory, reset on restart or sleep, and require a single process.
- There is no migration tool: start-up creates missing tables and runs the repeatable `MIGRATIONS` in `db/schema.py`; changes such as altering a column type need SQL run by hand.
- `FIRST_ADMIN_EMAIL` only applies while there is no administrator. If other administrators exist but none can get in, the forum offers no way back; the database has to be edited directly.
- The document list is fetched from Google Drive every time, with no cache.
- An uploaded document may be at most 10 MB, and the whole file is read into the backend's memory.
- Pictures can only be chosen when an announcement or post is created.
- No notifications, no search.
- Google Drive access is tested with fake responses; the Apps Script runs on Google's side, outside the automated tests.

---

# Setup Guide

## Part A. Running Locally

### 1. Install Python and PostgreSQL

You need Python 3.15 (the version is in `.python-version`) and PostgreSQL 18. On macOS, install PostgreSQL with Homebrew:

```bash
brew install postgresql@18
```

### 2. Create a Virtual Environment, Install Packages

A virtual environment is a Python environment that belongs to this project alone. It lives in `.venv/` and doesn't affect other projects on the machine.

```bash
python3.15 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
```

### 3. Start the Local Database

```bash
tools/local_db.sh start
```

The first run creates a local PostgreSQL in `.localdb/` with a development and a test database, and prints two connection strings (`DATABASE_URL`, `TEST_DATABASE_URL`). It is not a system service, so run it again after a reboot; stop it with `tools/local_db.sh stop`.

### 4. Set Environment Variables

`.env` holds local settings and is never committed.

```bash
cp .env.example .env
```

Open `.env` and fill in two values; the defaults are fine for the rest (the default `DATABASE_URL` is the line printed in the previous step):

- `GOOGLE_CLIENT_ID`: the OAuth client ID used for Google sign-in. Create it in Google Cloud Console with the type "Web application", and add `http://localhost:8180` to "Authorized JavaScript origins".
- `FIRST_ADMIN_EMAIL`: your own Google account. Signing in with it makes you the administrator.

### 5. Start It

```bash
.venv/bin/python app.py
```

The service runs at `http://localhost:5180`, and the tables are created on start-up. Open `http://localhost:5180/health`; `{"status":"ok","version":"…"}` means it is up. Then follow [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web) to start the frontend.

## Part B. Deploying to Render

The database runs on Neon and the backend on Render. **Pick the same region for both.**

1. **Neon**: create a project, choose PostgreSQL 18 and the region (it can't be changed later), and copy the connection string. You don't need to create any tables.
2. **Google Drive**: in Google Cloud Console, enable the Google Drive API, create a service account and download its JSON key; share the documents folder with the service account's email (it ends in `.iam.gserviceaccount.com`) as a viewer.
3. **Render**: New → Web Service, and select this repo.

   | Field | Value |
   |---|---|
   | Language | Python 3 |
   | Region | The same region as Neon |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `gunicorn wsgi:app --workers 1 --threads 8 --timeout 120` |
   | Health Check Path | `/health` |

   The Python version needs no setting; Render reads `.python-version`.

4. **Environment variables**: fill them in from the table in Part C, without quotes around values.
5. Once deployed, open `https://<your-service>.onrender.com/health`; `{"status":"ok","version":"…"}` means it is up. If a setting is wrong the service won't start, and the Logs say which setting.
6. **Turn on document uploads on the admin page** (without this, documents can still be read but not uploaded from the admin page):
   1. Signed in as the owner of the documents folder, open `https://script.google.com/home`, create a new project, and paste in the whole of `tools/apps_script/documents.gs`, replacing what is there.
   2. In Project Settings → Script Properties, add two: `SECRET` (a long random string of your own) and `FOLDER_ID` (the same as `DRIVE_FOLDER_ID`).
   3. Deploy → New deployment → type "Web app", execute as "Me", who has access "Anyone". The first time, it asks you to authorize access to Google Drive and warns that the app isn't verified by Google: you deployed it for your own use, so choose "Advanced" and continue.
   4. Put the deployment's URL (ending in `/exec`) into Render's `APPS_SCRIPT_URL`, and the random string into `APPS_SCRIPT_SECRET`.
   5. Upload a file from "Documents" on the admin page to try it. If it fails, the message on screen says which setting to check.

## Part C. Environment Variables Overview

| Name | Required | Description |
|---|---|---|
| `DATABASE_URL` | Required | The PostgreSQL connection string |
| `ALLOWED_ORIGINS` | Required | Frontend origins allowed to call this API, comma-separated. Domain and port only, no path, no trailing slash. For a frontend on GitHub Pages it is `https://<account>.github.io` |
| `GOOGLE_CLIENT_ID` | Required | The OAuth client ID used for Google sign-in. The frontend's `js/config.js` must hold the same value |
| `FIRST_ADMIN_EMAIL` | Required | The first administrator's Google account |
| `SERVICE_ACCOUNT_JSON` | Required in production | The full contents of the service account key file |
| `DRIVE_FOLDER_ID` | Required in production | The documents folder's id, the last segment of its URL |
| `APPS_SCRIPT_URL`, `APPS_SCRIPT_SECRET` | Optional, set both together | The Apps Script's URL and secret. With them, the admin page can upload and delete documents |
| `DOCUMENTS_DIR` | Required locally | A local documents folder; mutually exclusive with the four above |
| `SESSION_IDLE_DAYS` | Optional, default 90 | Days of no use after which a session token expires |
| `PORT` | Optional, default 5180 | The port used when running locally |
