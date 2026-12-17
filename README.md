# 宜加新品報價單 → 蝦皮總表 轉貼工具

[![HTML5](https://img.shields.io/badge/HTML5-單一檔案-E34F26?logo=html5&logoColor=white)](./index.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](./index.html)
[![SheetJS](https://img.shields.io/badge/SheetJS-0.20.3-217346)](https://sheetjs.com/)
[![No Build](https://img.shields.io/badge/建置步驟-免-success)](#快速開始)
[![Privacy](https://img.shields.io/badge/資料-僅在本機處理-blue)](#為什麼需要這個工具)

把廠商的「新品報價單」轉成「2026/1/1啟用 新宜加門市蝦皮總表」（Google Sheet）A～AH 共 34 欄的格式，補齊需人工判斷的欄位後，直接複製貼上到總表，或匯出整理好的 `.xlsx`。

整個工具只有一個 [`index.html`](./index.html)，用瀏覽器開啟就能使用，不需要安裝任何套件或執行環境。

## 為什麼需要這個工具

同事把報價單整理進蝦皮總表時，原本要手動對照欄位、一格一格搬資料，容易貼錯欄位、蓋掉總表的下拉選單，條碼也常被 Excel 轉成科學記號。這個工具把這些重複步驟自動化：

- **零部署門檻**：純前端靜態網頁，雙擊 `index.html` 或透過 GitHub Pages 開啟即可使用。
- **資料不外流**：Excel 解析與欄位轉換都在瀏覽器本機的記憶體中完成，不會上傳到任何伺服器。
- **欄位嚴格對齊**：輸出固定為 A～AH 34 欄，沒有資料的欄位保留空白，確保貼上時位置正確。
- **保護總表結構**：總表內部管理欄與下拉選單欄在介面上鎖定、輸出一律留空；另提供「分段複製」，避免覆蓋既有的下拉選單與公式。
- **不亂猜**：商品簡稱、關鍵字、系列這類前綴不固定的內容，一律交給操作人員填寫，不用規則自動推測。

## 功能

| 功能 | 說明 |
| --- | --- |
| 兩種匯入方式 | 從 Excel 複製貼上（支援含換行的儲存格），或上傳／拖曳 `.xlsx`、`.xls`、`.csv`（優先讀取「新品單」分頁） |
| 自動清洗 | 自動偵測「產品編碼」標頭列；略過空白列與合計／總計／小計列；條碼轉成純數字字串；價格去除千分位 |
| 共用值 | 產地、品牌、系列填一次即可套用到所有商品；留空就不帶入 |
| 補全／檢視模式 | 「補全」只顯示 10 個需處理的欄位，「檢視」顯示完整 34 欄供核對 |
| 欄位屬性標示 | 人工填寫欄以淡橘底標示並即時統計待填格數；禁止編輯欄與下拉選單欄不提供輸入框 |
| 剪貼簿輸出 | 「複製全部 A–AH」或依欄位群組分段複製（TSV 格式，貼上 Google Sheet 自動分格） |
| 匯出 xlsx | 含英文、中文兩列標頭；條碼、貨號等存成文字，價格存成數字 |
| 亮色／暗色主題 | 跟隨系統設定或手動切換，選擇會記住；文字對比符合 WCAG AA |

## 運作流程

```mermaid
flowchart TD
    A1[從 Excel 複製貼上] --> B
    A2[上傳 .xlsx / .xls / .csv] --> B
    B[解析與清洗<br/>偵測標頭列、過濾無效列、清理條碼與數值] --> C
    C[欄位映射<br/>FIELD_MAPPING → 34 欄，套用共用值] --> D
    D[補全模式<br/>填寫人工欄位] <--> E[檢視模式<br/>核對 A～AH 全部欄位]
    D --> F
    E --> F
    F{輸出方式}
    F --> G1[複製全部 A–AH]
    F --> G2[分段複製]
    F --> G3[匯出整理後 xlsx]
    G1 --> H[貼上 Google Sheet 蝦皮總表]
    G2 --> H
```

## 快速開始

### 環境需求

- 現代瀏覽器（建議使用 Chrome 或 Edge）。
- 上傳 Excel 與匯出 xlsx 需要網路，以從 CDN 載入 [SheetJS](https://sheetjs.com/)；「複製貼上」匯入與剪貼簿輸出可離線使用。

### 使用方式

1. 下載本專案，或直接取得 `index.html`。
2. 用瀏覽器開啟 `index.html`。
3. 依畫面上方的四個步驟操作：

   1. **匯入報價單**：在報價單中選取商品列後按 `Ctrl+C`，貼到左側文字框並按「轉換貼上內容」；或把檔案拖曳到「上傳檔案」區。右側會顯示轉換筆數與需要注意的提醒（例如缺條碼、條碼為科學記號）。
   2. **補全資料**：在「共用值」填入產地、品牌、系列並按「套用到所有商品」；接著在「補全」模式填寫淡橘底的欄位，直到「待填」歸零。
   3. **檢視全欄**：切換到「檢視」模式，核對完整 34 欄。
   4. **複製貼上**：在 Google Sheet 點選起始欄的儲存格，再按對應的複製按鈕後 `Ctrl+V`；或按「匯出整理後的 xlsx」下載檔案。

> [!NOTE]
> 「複製全部 A–AH」會覆蓋該列原有的下拉選單。已設定好格式的列，請改用分段複製。

## 欄位對應

蝦皮總表 A～AH 的 34 個欄位依屬性分成六類：

| 類型 | 欄位 | 行為 |
| --- | --- | --- |
| 報價單帶入 | `sku`、`product_name`、`spec`、`barcode`、`msrp`、`list_price`、`cost` | 依 `FIELD_MAPPING` 自動帶入，可在表格修改 |
| 共用值 | `origin`、`brand`、`series` | 由「共用值」區塊統一套用 |
| 人工填寫 | `tags`、`psn` | 不自動帶入，由操作人員填寫 |
| 禁止編輯 | `skip_flag`、`cv`、`list`、`stat`、`location`、`listing_type`、`notes`、`date`、`spap`、`scap`、`price`、`scrg` | 不提供輸入，輸出一律留空 |
| 下拉選單 | `pet_type`、`category_level_1`、`category_level_2`、`stock_status` | 不提供輸入，請在 Google Sheet 用下拉選單選擇 |
| 空白可編輯 | `unit`、`loc`、`min_qty`、`qty`、`Inv_note`、`supplier_price` | 預設空白，需要時可填寫 |

報價單帶入欄位的來源對應：

| 目標欄位 | 總表欄位 | 報價單來源（0-based 索引） |
| --- | --- | --- |
| `sku` | O 貨號 | `2` 產品編碼 |
| `product_name` | Q 商品名 | `6` 產品名稱 |
| `spec` | R 規格 | `20` 產品尺寸/規格 |
| `barcode` | U 國際條碼 | `3` 國際條碼(單罐) |
| `msrp` | AF 建議售價 | `7` 建議售價 |
| `list_price` | AG 牌價 | `13` 牌價 |
| `cost` | AH 進價(成本) | `17` 進貨成本；空白時改用 `16` 直走價 |

完整的 34 欄對照表與來源報價單 24 欄結構，請參考 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 設定與維護

所有可調整的設定都集中在 `index.html` 內 `<script>` 開頭的設定區塊，修改後重新整理網頁即可生效：

| 情境 | 要修改的設定 |
| --- | --- |
| 廠商報價單欄位位置改變 | `FIELD_MAPPING`、`FIELD_FALLBACK` |
| 蝦皮總表增減或調整欄位 | `TARGET_HEADERS`、`TARGET_HEADERS_ZH`（兩者需一一對應） |
| 調整人工填寫／禁止編輯／下拉選單欄位 | `MANUAL_FIELDS`、`LOCKED_FIELDS`、`DROPDOWN_FIELDS` |
| 調整「補全」模式顯示的欄位 | `COMPACT_FIELDS`、`DEFAULT_COMPACT` |
| 調整分段複製按鈕 | `COPY_GROUPS` |
| 來源分頁名稱或標頭偵測規則 | `SOURCE_SHEET_NAME`、`HEADER_KEY`、`HEADER_SKIP_ROWS`、`INVALID_ROW_PATTERN` |

### 匯出的 xlsx 格式

- 工作表名稱：`蝦皮總表`
- 第 1 列為英文欄位代號，第 2 列為中文標頭，第 3 列起為資料
- 檔名：`蝦皮總表_整理_<來源檔名>_<YYYYMMDD>.xlsx`（以貼上方式匯入時省略來源檔名）

## 專案檔案

| 檔案 | 說明 |
| --- | --- |
| [`index.html`](./index.html) | 工具本體，包含介面、樣式、轉換邏輯與集中設定區塊 |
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

1. 在本機修改 `index.html`，用瀏覽器開啟測試（亮色與暗色主題都要確認）。
2. 確認貼上 Google Sheet 的欄位位置與數值正確，匯出的 xlsx 也能正常開啟。
3. 提交並推送到 `main`。
4. 若透過 GitHub Pages 發佈，請同事重新整理網頁（`F5` / `Ctrl+R`）即可取得最新版本。

## 取得協助

- 使用上的問題或功能建議，請到 [GitHub Issues](https://github.com/bruce-yang-422/yijia-quote-to-shopee/issues) 回報。
- 欄位規格與設計細節請參考 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 維護者

由 [@bruce-yang-422](https://github.com/bruce-yang-422) 維護。

本專案目前尚未指定授權條款。
