---
name: teaching-handout
description: >
  為中學物理／STEM 製作單檔 HTML 講義、習題詳解、參考答案與教學網頁（淺色卷動閱讀、可選章節目錄與點擊揭曉）。
  用於製作講義、習題講義、詳解講義、題解、參考答案、複習筆記網頁，或把題目與筆記做成 HTML 講義。
  物理插圖交由 physics-svg-figures 生成及驗收；輸出為內聯 CSS/JS 的單一 HTML（公式用 MathJax CDN）。
---

# Teaching Handout

## 產出與起步

- 產出單一 `.html`：CSS/JS 全內聯、雙擊可開、不需伺服器；只有一種形式（淺色卷動閱讀），**不要詢問製作形式**。
- 公式用 MathJax CDN（**首次開啟需連網**，不宣稱可離線使用）。物理插圖交 `physics-svg-figures`。
1. 複製 `assets/template.html` 到目標路徑（見「命名」）。
2. 只改 `<title>`、`<h1>` 與 `.container` 內區塊（預留範例可整段替換或刪除）；`<nav>`、`<style>`、`<script>` 骨架不動。
3. 設定下方開關，要進目錄的區塊加唯一 `id`；**目錄由 JS 自動生成，勿手寫清單**。最後用瀏覽器實測。

## 開關與自動配置

| 開關 | 位置 | 效果 |
|------|------|------|
| `data-nav="true"` | `<body>`（不加即關） | 固定頂部列、自動目錄、捲動高亮、A−/A+、全屏（`F`） |
| `data-reveal="true"` | 個別 `.question`（不加即直接顯示答案） | 點擊／Enter／Space 揭曉答案；無 JS 與列印自動全顯 |

自動決定預設（用戶明確要求優先）：
- **多題測驗／練習詳解**：開 `data-nav="true"`，各 `.question` 加 `data-reveal="true"`（題少頁短可關 nav）。
- **概念／單題講義**：關 nav、答案直接顯示；章節多且篇幅長的概念講義可只開 nav。
- 目錄只收帶唯一 `id` 的 `.section-title`（大節 `h2`）、`.section`（概念卡）或 `.question`（文字取其 `h2` 或自身）。開 nav 時須讓主要區塊帶 `id`。

## 區塊速查

| 用途 | 標記 |
|------|------|
| 大節標題 | `<h2 class="section-title" id="sec-1">` |
| 概念卡 | `<div class="section">` + `h2` + `<p>`／列表／表格 |
| 題目卡 | `<div class="question">` + `h2`；題型標籤用 `<span class="badge">多選</span>` |
| 小題號 | `<span class="sub-q">（1）</span>` |
| 選擇題選項 | `<div class="options">`（雙欄；長選項加 `long` 改單欄） |
| 提示／小結／易錯 | `.callout`（黃）／`.callout.ok`（綠）／`.callout.danger`（紅） |
| 公式 | 行內 `\( ... \)`；獨立 `\[ ... \]` 直接放區塊／`.step`／`.answer` 下（**勿包在 `<p>` 內**）；單位 `\;\mathrm{...}` |

概念區獨立公式自動置中，`.answer` 內公式自動靠左。勿自創 `.ok`、`.em`、`.blue` 等撞名 utility class。

## 計算題五段式（只用於計算詳解，概念講解不套）

CSS 已保證掛軌、靠左與窄屏縮排，**勿自寫 margin／padding／text-indent 覆寫**：

- 整題框架：`.answer` 內 `.solution-label`「解：」起頭、`.final-answer`「答：…」總結全部小問（不屬於小問）。
- 每小問一個 `.step`，順序固定：
  1. **原理句** `<p class="principle">`：點明階段與定律，**在公式前**，內附 `<span class="sub-q">（1）</span>`（樣式已粗體，勿再包 `<strong>`）。
  2. **原始方程**：符號形式，不代數字。
  3. **符號解**：`\Rightarrow` 解出目標量符號式。
  4. **代入**：**每一項帶單位**（含中間結果），逐項末尾掛單位（如 `0.010 \times 500^2\;\mathrm{J}`），不寫全因子帶單位長式。
  5. **結果**：放 `<div class="result">`，用 `\therefore` 或等號鏈終點帶單位。
- 多行計算鏈用 `\begin{aligned} ... &= ... \end{aligned}` 對齊等號；單行 `\Rightarrow` 鏈一行寫完。
- **無小題號**：「解：」可獨立行後接 `.step`（分步標籤用 `<p class="step-head"><span class="sub-q">（1）</span><strong>隔離繩：</strong>…</p>`，只用（1）（2）編號、只粗體描述語）；或 run-in 把 `<p class="principle lead"><span class="solution-label">解：</span>首句原理…</p>` 直接放在 `.answer` 下（勿放進 `.step`）。
- **色彩紀律**：`.answer` 保持單一淺藍塊，禁止逐行墊底色。語義色 callout 放解答區外，每頁 `.callout.ok` 與 `.callout.danger` 各 ≤2 行、共 ≤2 個且不重複原理句。不附重複原理的「速查表」附錄。

## 物理與數值規則

- **3 位有效數字**：計算結果一律取 3 位（前導零不算、小數末位零算，如 `0.0942`、`1.10`）。不動：整數／準確數精確值（`200 N`、`1.25 Hz`、`9:16`）、題給數據、圖讀估計值、中間保護位（`2\pi \times 1.118`）。計算行與「答：」行同步改，改前用 `python3` 核算。
- **並聯**：寫 `//`（如 `(5+5)//15`），不用 `\parallel`。

## 插圖整合（分工給 physics-svg-figures）

- 力學／電路／定量函數圖與掃描重繪：**先載入 `physics-svg-figures` 生成並完成圖本身驗收**（含尺寸線與接觸點）。不改圖內幾何、符號或 viewBox；細則以該 skill 的 `references/integration-contract.md`、`references/dimensions.md` 為準。
- 用戶對圖的畫法（尤其尺寸標註線）提出修正時，**先畫預覽圖供確認**，再寫入正式講義。
- 繪圖 skill 不可用時，不憑印象補畫複雜物理圖：標記「插圖未完成繪圖驗證」並告知用戶（純 UI 圖示除外）。
- 頁面只負責：保留 `:root` 的淺色 `--figure-*` 變數；宿主 CSS 設 `.diagram` 上限寬度 `max-width: {viewBox寬÷16}em`，**用 em 不用 px，也不 inline 寫進 SVG**；查淺色／列印對比、標籤淨空、多圖（含 `marker`）ID 無重複、無頁面橫向捲軸。
- 字體：模板已內建 `svg.diagram text`（Times New Roman 優先、中文回退），勿在 SVG `<text>` 寫死中文字體覆蓋西文變量。

## 命名與索引

- 放 `teaching/`、`teaching/單元名/` 或 `public/Teaching_Resources/` 對應章節，中文檔名 `{主題}-講義.html` 或 `{主題}-{類型詞}.html`；類型詞用 `單元測試`／`單元練習`／`習題講義`／`講義`／`互動講義`（即結尾，不疊加「詳解」）。
- 章節命名：章級 `第N章-主題-類型.html`（如 `第3章-牛頓運動定律-單元測試.html`）；節級 `第N章 節號 主題-類型.html`（章與節號間一空格，如 `第4章 4.2 拋體運動-習題講義.html`）。
- 新建或改名後更新索引頁連結，並全 repo 搜尋舊檔名確認無遺漏入站連結。

## 驗證清單（瀏覽器實測）

1. **無殘留**：無 `請替換` 等佔位文字或範例數值殘留，console 無錯誤；`<noscript>` 區塊保留。
2. **公式**：行內與獨立公式均渲染成 `mjx-container`；隱藏答案揭曉後公式對齊正常（`.answer` 靠左、概念區置中），長鏈只在公式容器內捲動。
3. **導航**：開關符合預期；開 nav 時目錄連結數與帶 `id` 的標題／題卡相符，點擊可跳轉、關面板並高亮。
4. **揭曉**：點卡片與 Enter／Space 可切換；點卡內連結或選取文字後點擊不誤觸；未開揭曉的題目答案直接可見。
5. **響應式**：375px、平板與 1920px 下無頁面橫向捲軸，字與 SVG 同步縮放，行寬約 58 字。
6. **列印與無 JS**：列印預覽白底、全部答案（含未揭曉）顯示、導航與 `.reveal-hint` 隱藏；無 JS 時答案亦全顯。
7. **插圖**：已先過 `physics-svg-figures` 驗收；淺色與列印對比正常、多圖 ID 無衝突、無裁切；`getComputedStyle` 查 SVG `<text>` 的 font-family 含 Times New Roman。

## 參考實例（只看內容組織；骨架與 CSS/JS 以 `assets/template.html` 為準）

- `teaching/7.2氣體的性質-講義.html`、`teaching/7.3熱和功-講義.html`：五段式習題詳解。
- `public/Teaching_Resources/F6/第3章-牛頓運動定律-單元測試.html`：多題導航＋揭曉詳解。
- `public/Teaching_Resources/F6/第5章 5.5 動量守恆定律-講義.html`：章節講義組織與命名。
