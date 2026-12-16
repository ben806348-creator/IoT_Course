# 物聯網與大數據策略｜課程作業總覽

每份作業都是獨立的 GitHub repo，本機資料夾 `D:\物聯網\iot_*` 各自連到對應的 repo。

| 作業 | 主題 | GitHub | 網頁報告 |
|---|---|---|---|
| HW1 | Airbnb 台北房價分析 | [airbnb](https://github.com/ben806348-creator/airbnb) | [網頁](https://ben806348-creator.github.io/airbnb/) |
| HW2 | Chicago 共享單車需求分析 | [bicycle_sharing](https://github.com/ben806348-creator/bicycle_sharing) | [網頁](https://ben806348-creator.github.io/bicycle_sharing/) |
| HW3 | LaDe 末端物流配送分析 | [delivery](https://github.com/ben806348-creator/delivery) | [網頁](https://ben806348-creator.github.io/delivery/) |
| HW4 | CASE4 智慧能源 | [case4_Intelligent-Energy](https://github.com/ben806348-creator/case4_Intelligent-Energy) | [網頁](https://ben806348-creator.github.io/case4_Intelligent-Energy/) |
| HW5 | 穿戴裝置健康監測與跌倒偵測 | [IoT_HW5_Health_Monitoring](https://github.com/ben806348-creator/IoT_HW5_Health_Monitoring) | README 內附圖 |
| HW6 | CASE6 工業物聯網異常檢測 | [Industrial-IoT](https://github.com/ben806348-creator/Industrial-IoT) | [網頁](https://ben806348-creator.github.io/Industrial-IoT/) |
| 期末 | 車聯網 UBI 車險風險預測與保費分級 | [IoT_Final_UBI](https://github.com/ben806348-creator/IoT_Final_UBI) | 報告 PDF |

## 大型原始資料（GitHub Releases）

超過 GitHub 單檔 100MB 上限的資料，壓縮後放在各 repo 的 Releases：

- HW2 `data.csv`（2GB）→ [bicycle_sharing / data-v1](https://github.com/ben806348-creator/bicycle_sharing/releases/tag/data-v1)
- HW3 `data/`（1.6GB）→ [delivery / data-v1](https://github.com/ben806348-creator/delivery/releases/tag/data-v1)

## 沒有上傳的檔案

- HW3 的 LaDe 論文 PDF 與第 5 週課程講義：他人著作，只附連結（[arXiv 2306.10675](https://arxiv.org/abs/2306.10675)）
- HW5 的資料 `healthmonitoringandfalldetection.csv`：在 Google 雲端的 data/iot 資料夾

## 本 repo 內容

- `README.md`：這份總覽
- `fonts/SourceHanSansTW-Regular.otf`：報告用的思源黑體（SIL Open Font License）

## 更新方式

修改某份作業後，在該資料夾執行：

    git add -A
    git commit -m "說明"
    git push
