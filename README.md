# DXF & DWG Engineering Viewer (v5.10.6)

純瀏覽器端執行的 CAD 工程檢視與 PCB 佈局評估工具，支援直接開啟 `.dxf` 與 `.dwg` 檔案，無需安裝 AutoCAD、ODA 或其他桌面端轉檔軟體。

* **Author**: `startgo` (startgo@yia.app)
* **License**: GPLv3

---

## 核心功能

### 1. 檔案解析與單位換算
* **格式支援**：支援 ASCII DXF（含 `dxf-parser` 與 `LWPOLYLINE`/`POLYLINE` 備援解析）及 DWG（透過 `@mlightcad/libredwg-web` WASM 引擎）。
* **圖塊展開**：支援 `BLOCK` / `INSERT` 遞迴展開與 Group Code `39` 圖層厚度讀取。
* **佈局還原（Round-Trip）**：匯出 DXF 時會將 PCB 板厚、顏色、不透明度、Keep-out Margin 及外殼腔體厚度寫入 `BOARD_META` 圖層，重新導入時自動還原設定值。
* **多單位切換**：支援 `mm`、`in`、`mil`、`cm` 即時換算與顯示。
* **雙語介面**：支援 **繁體中文** 與 **English** 即時切換，內建雙語操作說明視窗（`❓ 操作說明`）。

### 2. 畫布導覽與工程量測
* **視角控制**：滾輪縮放（以滑鼠為中心）、空白處左鍵拖曳平移、`WASD` 鍵盤平移（按住 `Shift` 加速）。
* **框選量測與減選**：拖曳矩形框選主圖元計算外框尺寸；支援「✂️ 減選範圍」（或 `Alt` + 拖曳）剔除多餘圖元。
* **零件間距計算**：按住 `Ctrl` 多選 2 個零件時，自動計算凸包最小間距（Gap）、中心距與 ΔX / ΔY。

### 3. 零件擷取、編輯與零件庫
* **TOP / BOTTOM 分層佈局**：支援正面與背面零件切換，對向層以半透明虛線透視顯示。
* **零件編輯**：可調整名稱、顏色、實線/虛線、XY 座標、旋轉角度（`R` / `Shift+R`）、Z 軸高度、等比例縮放、鏡像翻轉與多零件合併（`🔗 合併`）。
* **瀏覽器零件庫**：支援將擷取或匯入的零件儲存至 `localStorage`（`cad_viewer_saved_parts_v1`），隨時重複匯入使用。
* **復原 / 重做**：支援 `Ctrl + Z` / `Ctrl + Y`，最多 50 步歷史紀錄。

### 4. PCB、外殼、導熱墊與模擬走線
* **PCB Outline**：支援拉框或數值建置 PCB，可設定板厚、顏色、不透明度（0%–100%）與四邊 Keep-out 警戒區（即時 DRC 檢查）。
* **外殼（Housing）**：支援外框、壁厚、上下蓋厚度及上下腔體高度（H2 / H1）設定。
* **Thermal Pad**：獨立導熱墊圖層，支援 TOP/BOTTOM 切換與任意角度旋轉。
* **模擬走線（Trace Routing）**：支援 45° 鎖定打點繪製、右鍵退回、線寬/顏色/虛實線與線名（Net Name）標註。

### 5. 3D 預覽與多格式匯出
* **3D / 側視預覽**：提供互動式 3D 立體旋轉預覽與 X-Z 側面剖面結構圖（自動計算 Stackup 總厚度表）。
* **匯出格式**：
  | 格式 | 說明 |
  | :--- | :--- |
  | **STP 3D (`.stp`)** | 匯出 AP214 BREP 3D 實體模型（PCB、外殼、導熱墊與零件長方體）。 |
  | **DXF (`.dxf`)** | 匯出 AC1015 ASCII DXF，依 TOP / BOTTOM 與圖元類型自動分層，並透過 `BOARD_META` 保留 PCB／外殼參數。 |
  | **PNG (`.png`)** | 匯出透明去背圖檔（`ALL` / `TOP` / `BOTTOM` 共 3 張）。 |
  | **PDF (`.pdf`)** | 匯出 A4 橫向 3 頁工程圖（`ALL` / `TOP` / `BOTTOM`）。 |
  | **PPTX (`.pptx`)** | 匯出 A3 橫向（420 × 297 mm）1:1 比例簡報，保留獨立可編輯圖層。 |

---

## 執行方式

由於 DWG WASM 引擎與 ES Modules 受限於瀏覽器 CORS 安全性規範，**無法直接透過 `file://` 開啟**，請透過本機 HTTP 伺服器執行：

```bash
# 使用 Python
python -m http.server 8080

# 或使用 Node.js
npx serve .
```

啟動後於瀏覽器開啟 `http://localhost:8080` 即可使用。

---

## 技術架構與相依套件

* [dxf-parser](https://www.npmjs.com/package/dxf-parser) (`1.1.2`) — DXF 文字解析
* [@mlightcad/libredwg-web](https://www.npmjs.com/package/@mlightcad/libredwg-web) — DWG WASM 解析引擎
* [jsPDF](https://github.com/parallax/jsPDF) (`2.5.1`) — PDF 匯出
* [PptxGenJS](https://gitbrent.github.io/PptxGenJS/) (`3.12.0`) — A3 1:1 PPTX 匯出

---

## 已知限制

* DWG 解析與複雜 `INSERT` 圖塊展開視檔案版本與圖元複雜度而定，建議優先使用 ASCII DXF。
* 3D 預覽與 STP 匯出係依據零件外框尺寸與 Z 軸高度建立等效長方體進行結構空間評估。
* 框選減選會移除整個相交圖元，不進行幾何線段裁切。