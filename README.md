# 物聯網與大數據策略｜課程作業總覽

物聯網與大數據策略這堂課的所有作業都在這個 repo，每個資料夾是一份作業，裡面有各自的說明、程式與報告。

| 作業 | 主題 | 資料夾 | 網頁報告 |
|---|---|---|---|
| Case 1 | Airbnb 台北房價分析 | [Case1_Airbnb](Case1_Airbnb/) | [網頁](https://ben806348-creator.github.io/IoT_Course/Case1_Airbnb/) |
| Case 2 | Chicago 共享單車需求分析 | [Case2_Bicycle_Sharing](Case2_Bicycle_Sharing/) | [網頁](https://ben806348-creator.github.io/IoT_Course/Case2_Bicycle_Sharing/) |
| Case 3 | LaDe 末端物流配送分析 | [Case3_Delivery](Case3_Delivery/) | [網頁](https://ben806348-creator.github.io/IoT_Course/Case3_Delivery/) |
| Case 4 | 智慧能源 | [Case4_Intelligent_Energy](Case4_Intelligent_Energy/) | [網頁](https://ben806348-creator.github.io/IoT_Course/Case4_Intelligent_Energy/) |
| Case 5 | 穿戴裝置健康監測與跌倒偵測 | [Case5_Health_Monitoring](Case5_Health_Monitoring/) | README 內附圖 |
| Case 6 | 工業物聯網異常檢測 | [Case6_Industrial_IoT](Case6_Industrial_IoT/) | [網頁](https://ben806348-creator.github.io/IoT_Course/Case6_Industrial_IoT/) |
| 期末 | 車聯網 UBI 車險風險預測與保費分級 | [Final_UBI_Insurance](Final_UBI_Insurance/) | 報告 PDF |

## 大型原始資料（GitHub Releases）

超過 GitHub 單檔 100MB 上限的資料，壓縮後放在 Releases：

- Case 2 `data.csv`（2GB）→ [Releases / data-v1](https://github.com/ben806348-creator/IoT_Course/releases/tag/data-v1)
- Case 3 `data/`（1.6GB）→ [Releases / data-v1](https://github.com/ben806348-creator/IoT_Course/releases/tag/data-v1)

## 重新執行

1. 下載整個 repo：`git clone https://github.com/ben806348-creator/IoT_Course.git`
2. Case 2、3 另外從 Releases 下載壓縮檔，解壓到各自的資料夾；其他作業的資料已在資料夾內，Case 6 會從 Kaggle 自動下載
3. 在該作業的資料夾裡開啟筆記本執行（路徑都是相對路徑）。在 Colab 執行時，先把資料檔上傳到工作目錄

## 第三方資料

- Case 3 的 LaDe 論文 PDF：Wu et al., *LaDe: The First Comprehensive Last-mile Delivery Dataset from Industry*，[arXiv 2306.10675](https://arxiv.org/abs/2306.10675)，[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)，未修改
- 第 5 週課程講義是老師的著作，沒有公開

## 其他

- `fonts/SourceHanSansTW-Regular.otf`：報告用的思源黑體（SIL Open Font License）

## 更新方式

修改後在 `D:\物聯網` 執行：

    git add -A
    git commit -m "說明"
    git push
