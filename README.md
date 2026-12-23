# teaching-handout

為中學物理（及 STEM）製作**單檔 HTML 講義、習題詳解與參考答案**的 AI skill。頁面採淺色背景、卷動閱讀，物理插圖由 `physics-svg-figures` 生成及驗收。

## 特點

- **單一模板、屬性開關**：一份淺色閱讀模板，用 `data-nav` 控制章節導航、用 `.question[data-reveal]` 控制答案點擊揭曉；目錄由 JS 依帶 `id` 的區塊自動生成。
- **計算題五段式排版**：內建「原理句 → 原始方程 → 符號解 → 逐項帶單位代入 → 結果」與「解：…答：」的懸掛縮排樣式，概念講義亦可直接用一般段落與公式區塊。
- **離線友善的結構、連網公式**：CSS/JS 全內聯、雙擊 HTML 即可開啟；數學公式以 MathJax CDN 渲染（首次載入需連網）。
- **列印與無 JS 降級**：列印時白底、隱藏導航並強制顯示全部答案；停用 JavaScript 時答案亦直接可見。

## 檔案結構

```
.
├── SKILL.md            # Skill 定義：工作流程、開關規則、五段式與物理規範、驗證清單
├── README.md           # 本檔案
└── assets/
    └── template.html   # 唯一頁面模板
```

## 安裝與使用

```bash
git clone https://github.com/moleong/teaching-handout.git \
  ~/.kimi-code/skills/teaching-handout
```

安裝後直接向 AI 提出需求，例如「把這份物理練習做成詳解講義 HTML」、「做一份拋體運動概念講義網頁」。Skill 會複製 `assets/template.html` 並按內容自動決定是否開啟導航與答案揭曉，不會詢問頁面形式。

## 物理插圖整合

力學圖、電路圖、定量函數圖與掃描重繪交由 `physics-svg-figures` 驗收；頁面模板在 `:root` 提供淺色 `--figure-*` 語義色變數，並由 `.diagram` 與宿主 CSS（em 上限寬度）控制顯示尺寸。生成後的驗證步驟見 `SKILL.md` 的「驗證清單」。
