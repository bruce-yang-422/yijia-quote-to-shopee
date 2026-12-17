# 宜加新品報價單 → 蝦皮總表 轉貼工具

[![HTML5](https://img.shields.io/badge/HTML5-單一檔案-E34F26?logo=html5&logoColor=white)](./index.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](./index.html)
[![SheetJS](https://img.shields.io/badge/SheetJS-0.20.3-217346)](https://sheetjs.com/)
[![No Build](https://img.shields.io/badge/建置步驟-免-success)](#快速開始)
[![Privacy](https://img.shields.io/badge/資料-僅在本機處理-blue)](#為什麼需要這個工具)

把廠商的「新品報價單」轉成「2026/1/1啟用 新宜加門市蝦皮總表」（Google Sheet）A～AH 共 34 欄的格式，補齊需人工判斷的欄位後，直接複製貼上到總表，或匯出整理好的 `.xlsx`。

工具的介面、樣式和轉換邏輯都在 [`index.html`](./index.html)。直接用瀏覽器開啟即可使用。完整下載專案也會包含瀏覽器分頁圖示。

## 為什麼需要這個工具

同事把報價單整理進蝦皮總表時，原本要手動對照欄位、一格一格搬資料，容易貼錯欄位、蓋掉總表的下拉選單，條碼也常被 Excel 轉成科學記號。這個工具把這些重複步驟自動化：

- **零部署門檻**：純前端靜態網頁，雙擊 `index.html` 或透過 GitHub Pages 開啟即可使用。
- **資料不外流**：Excel 解析與欄位轉換都在瀏覽器本機完成，不會上傳到任何伺服器；編輯進度只存在這台電腦的瀏覽器（IndexedDB）。
- **欄位嚴格對齊**：輸出固定為 A～AH 34 欄，沒有資料的欄位保留空白，確保貼上時位置正確。
- **保護總表結構**：總表內部管理欄與下拉選單欄在介面上鎖定、輸出一律留空；另提供「部分複製」，避免覆蓋既有的下拉選單與公式。
- **不亂猜**：商品簡稱、關鍵字、系列這類前綴不固定的內容，一律交給操作人員填寫，不用規則自動推測。

## 功能

| 功能 | 說明 |
| --- | --- |
| 兩種匯入方式 | 從 Excel 複製貼上（支援含換行的儲存格），或選取／拖曳 `.xlsx`、`.xls`、`.csv` 檔案。優先讀取「新品單」分頁，其次讀取第一個分頁 |
| 自動清洗 | 偵測「產品編碼」標頭列，略過空白列與合計／總計／小計列。以文字保留條碼，遇到科學記號格式的條碼文字時顯示提醒。價格可解析時會去除千分位等符號 |
| 共同資料 | 產地、品牌、系列填一次即可套用到所有商品；只帶入有填的欄位，留空則保留表格原本內容。報價單沒有系列，J 欄只看這裡的系列欄位：有填就帶入，空白就留空 |
| 填寫／檢查模式 | 「填寫」顯示 11 個常用欄位，「檢查」顯示完整 34 欄供核對 |
| 放大表格 | 「放大表格」讓表格展開至視窗寬度，適合 16:9 和 21:9 螢幕。再按一次恢復標準寬度，瀏覽器會記住設定 |
| 欄位屬性標示 | 人工填寫欄以淡橘底標示並即時統計待填格數；禁止編輯欄與下拉選單欄不提供輸入框 |
| 一鍵清除整欄 | 備註（`Inv_note`）匯入後可逐格編輯，標頭的「清除」按鈕可一次清空整欄（會先確認） |
| 自動儲存與還原 | 編輯進度自動存在瀏覽器的 IndexedDB，不小心關掉再開會還原；匯入新的報價單才會換掉，或按「全部清除」清空所有資料 |
| 剪貼簿輸出 | 「貼到蝦皮總表」顯示可輸出的商品筆數。可「複製全部 A–AH」或按欄位範圍部分複製。貼上 Google Sheet 後，TSV 會自動分格 |
| 匯出 Excel | 在「存成 Excel 檔」按「下載 Excel 檔」。檔案含英文、中文兩列標頭，條碼和貨號存成文字，可解析的價格存成數字 |
| 主題切換 | 點右上角的畫面顏色按鈕，在自動（跟著電腦設定）、淺色與深色之間循環切換。瀏覽器會記住選擇 |

## 運作流程

```mermaid
flowchart TD
    A1[從 Excel 複製貼上] --> B
    A2[上傳 .xlsx / .xls / .csv] --> B
    B[解析與清洗<br/>偵測標頭列、過濾無效列、清理條碼與數值] --> C
    C[欄位映射<br/>FIELD_MAPPING → 34 欄，套用共同資料] --> D
    D[填寫模式<br/>填寫人工欄位] <--> E[檢查模式<br/>核對 A～AH 全部欄位]
    D --> F
    E --> F
    F{輸出方式}
    F --> G1[複製全部 A–AH]
    F --> G2[部分複製]
    F --> G3[下載 Excel 檔]
    G1 --> H[貼上 Google Sheet 蝦皮總表]
    G2 --> H
```

## 快速開始

### 環境需求

- 現代瀏覽器（建議使用 Chrome 或 Edge）。
- 讀取 `.xlsx`、`.xls`、`.csv` 或匯出 `.xlsx` 需要網路以載入 CDN 上的 SheetJS。「複製貼上」匯入與剪貼簿輸出可離線使用。

### 使用方式

1. 下載本專案，或直接取得 `index.html`。
2. 用瀏覽器開啟 `index.html`。
3. 照畫面上 1～4 的區塊依序操作。

   1. 在「1. 放入報價單」貼上從 Excel 複製的商品列，再按「開始整理」。也可在「直接放入檔案」選取或拖曳檔案。匯入後會顯示商品筆數與條碼等提醒。
   2. 在「共同資料」填入產地、品牌（系列有填才帶入，空白就留空），再按「幫每項商品填上」。接著在「填寫」模式填寫淡橘底的待填欄位。
   3. 按「檢查」核對完整 34 欄。「填寫」和「檢查」都可搭配「放大表格」，超出視窗的欄位可水平捲動查看。
   4. 在「貼到蝦皮總表」選「複製全部 A–AH」或按要更新的欄位範圍。在 Google Sheet 選取對應的起始欄，再按 `Ctrl+V` 貼上資料列。要下載檔案時，按「下載 Excel 檔」。

> [!NOTE]
> 「複製全部 A–AH」會覆蓋該列原有的下拉選單。已設定好格式的列，請改用部分複製。

## 欄位對應

蝦皮總表 A～AH 的 34 個欄位依屬性分成六類：

| 類型 | 欄位 | 行為 |
| --- | --- | --- |
| 報價單帶入 | `sku`、`product_name`、`spec`、`barcode`、`Inv_note`、`msrp`、`list_price`、`cost` | 依 `FIELD_MAPPING` 自動帶入，可在表格修改 |
| 共同資料 | `origin`、`brand`、`series` | 由「共同資料」區塊統一套用 |
| 人工填寫 | `tags`、`psn` | 不自動帶入，由操作人員填寫 |
| 禁止編輯 | `skip_flag`、`cv`、`list`、`stat`、`location`、`listing_type`、`notes`、`date`、`spap`、`scap`、`price`、`scrg` | 不提供輸入，輸出一律留空 |
| 下拉選單 | `pet_type`、`category_level_1`、`category_level_2`、`stock_status` | 不提供輸入，請在 Google Sheet 用下拉選單選擇 |
| 空白可編輯 | `unit`、`loc`、`min_qty`、`qty`、`supplier_price` | 預設空白，需要時可填寫 |

報價單帶入欄位的來源對應：

| 目標欄位 | 總表欄位 | 報價單來源（0-based 索引） |
| --- | --- | --- |
| `sku` | O 貨號 | `2` 產品編碼 |
| `product_name` | Q 商品名 | `6` 產品名稱 |
| `spec` | R 規格 | `20` 產品尺寸/規格 |
| `barcode` | U 國際條碼 | `3` 國際條碼(單罐) |
| `Inv_note` | Y 備註 | `23` 備註 |
| `msrp` | AF 建議售價 | `7` 建議售價 |
| `list_price` | AG 牌價 | `13` 牌價 |
| `cost` | AH 進價(成本) | `17` 進貨成本；空白時改用 `16` 直走價 |

完整的 34 欄對照表與來源報價單 24 欄結構，請參考 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 設定與維護

欄位、匯入和頁尾資訊設定集中在 `index.html` 內 `<script>` 開頭。修改後重新整理網頁即可生效。

| 情境 | 要修改的設定 |
| --- | --- |
| 廠商報價單欄位位置改變 | `FIELD_MAPPING`、`FIELD_FALLBACK` |
| 蝦皮總表增減或調整欄位 | `TARGET_HEADERS`、`TARGET_HEADERS_ZH`（兩者需一一對應） |
| 調整人工填寫／禁止編輯／下拉選單欄位 | `MANUAL_FIELDS`、`LOCKED_FIELDS`、`DROPDOWN_FIELDS` |
| 調整「填寫」模式顯示的欄位 | `COMPACT_FIELDS`、`DEFAULT_COMPACT` |
| 調整可一鍵清除整欄的欄位 | `CLEARABLE_FIELDS` |
| 調整部分複製按鈕 | `COPY_GROUPS` |
| 來源分頁名稱或標頭偵測規則 | `SOURCE_SHEET_NAME`、`HEADER_KEY`、`HEADER_SKIP_ROWS`、`INVALID_ROW_PATTERN` |
| 更新頁尾的版本、作者、日期、原始碼連結或隱私說明 | `APP_INFO` |

### 匯出的 xlsx 格式

- 工作表名稱：`蝦皮總表`
- 第 1 列為英文欄位代號，第 2 列為中文標頭，第 3 列起為資料
- 檔名：`蝦皮總表_整理_<來源檔名>_<YYYYMMDD>.xlsx`（以貼上方式匯入時省略來源檔名）

## 專案檔案

| 檔案 | 說明 |
| --- | --- |
| [`index.html`](./index.html) | 工具本體，包含介面、樣式、轉換邏輯與集中設定區塊 |
| [`assets/logo.svg`](./assets/logo.svg) | 轉換工具的向量標誌，頁首使用同一圖案的內嵌 SVG |
| [`assets/logo.ico`](./assets/logo.ico) | 瀏覽器分頁圖示 |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | 系統架構、資料流、完整欄位規格與維護指南 |
| [`.gitignore`](./.gitignore) | 排除報價單與總表參考檔（含廠商聯絡資訊與價格）、機密檔、依賴與建置產物 |

> [!IMPORTANT]
> 報價單（`.xlsx`）與總表（`.csv`）參考檔含廠商聯絡資訊與價格，已由 `.gitignore` 排除，請勿提交進版本控制。

## 技術選型

- 原生 HTML5 + CSS3 + Vanilla JavaScript，無建置步驟
- [SheetJS](https://sheetjs.com/) 0.20.3（CDN）：前端讀取 `.xlsx` / `.xls` / `.csv` 與匯出 `.xlsx`
- `navigator.clipboard.writeText()` 輸出 TSV，不支援時退回 `document.execCommand("copy")`
- Google Fonts（Inter、Noto Sans TC、Space Grotesk），無法載入時改用微軟正黑體

## 更新與發佈

1. 用瀏覽器開啟 `index.html`，確認自動、淺色和深色主題，以及標準和放大模式下的表格與輸出版面。
2. 確認編輯後關掉網頁再開會接續進度，按「全部清除」後再開是空白的。
3. 確認貼上 Google Sheet 的欄位位置與數值正確，匯出的 xlsx 也能正常開啟。
4. 發佈工具新版時，更新 `APP_INFO.version` 和 `APP_INFO.updated`，再提交並推送到 `main`。
5. 若透過 GitHub Pages 發佈，請同事重新整理網頁（`F5` / `Ctrl+R`）即可取得最新版本。

## 取得協助

- 使用上的問題或功能建議，請到 [GitHub Issues](https://github.com/bruce-yang-422/yijia-quote-to-shopee/issues) 回報。
- 欄位規格與設計細節請參考 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 維護者

由 [@bruce-yang-422](https://github.com/bruce-yang-422) 維護。

本專案目前尚未指定授權條款。
