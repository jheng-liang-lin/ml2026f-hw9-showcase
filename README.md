# 手寫字體生成展示

機器學習作業九的個人倉庫。以個人手寫字跡微調 FontDiffuser 模型，生成三組不同字集規模的繁體中文字型，並搭配網頁與標準字並列對照及自動檢核字數。

> **線上展示**：[https://jheng-liang-lin.github.io/ml2026f-hw9-showcase/](https://jheng-liang-lin.github.io/ml2026f-hw9-showcase/)

## 專案內容

- **自製字型檔**：放在倉庫根目錄，結合手寫稿紙字與模型生成字，打包成三套可安裝字型，分別為 Simple Baseline 的 `MOE115598097.ttf`（教育部常用 4,808 字）、Medium Baseline 的 `Big5_Big5e_115598097.ttf`（Big5 + Big5E，17,005 字）與 Strong Baseline 的 `noto115598097.ttf`（思源黑體繁體字集，20,740 字）。
- **對照資源與字表**：放在 `assets/`，包含手寫稿紙與三組 Baseline 的檢核字表（`1151_manuscript.txt`、`MOE4808_newline.txt`、`big5_bige_newline.txt`、`NotoSansTC-ExtraLight_newline.txt`），以及並列對照用的標準字型 `NotoSansCJKtc-ExtraLight.ttf`。
- **展示網頁檔**：由 `index.html` 組成，純前端讀取字型 `cmap` 表自動驗證各 Baseline 的生成字數與缺字狀況，並以生字簿格線並列展示標準字與個人字型。

## 授權與工具

三套自製字型檔（`MOE115598097.ttf`、`Big5_Big5e_115598097.ttf`、`noto115598097.ttf`）皆採用 **SIL Open Font License 1.1（OFL-1.1）** 授權，詳細條文見 [`LICENSE`](./LICENSE)。

模型訓練與推論階段以 **思源黑體（Noto Sans TC）** 等標準字型作為字形結構的內容參考圖（Content Image），並結合個人手寫字跡透過開源專案 **FontDiffuser** 微調生成。網頁對照用的 `assets/NotoSansCJKtc-ExtraLight.ttf` 為 Google 與 Adobe 釋出之 **思源黑體（Noto Sans CJK TC）**，依其原 **SIL Open Font License 1.1** 授權條款隨附展示；展示網頁與字表使用課程提供的 `ml2026f-hw9-showcase` 模板。