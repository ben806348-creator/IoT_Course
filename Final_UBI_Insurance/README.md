# 期末專題｜車載物聯網資料於 UBI 車險出險風險預測與保費分級之應用

物聯網與大數據策略課程期末專題（第 4 組）。

使用車載 Telematics 資料（行駛里程、急加速、急煞車、急轉彎、尖峰與週末駕駛比例等），結合傳統車險變數，建立「是否出險」的分類模型，比較 Logistic Regression、Random Forest 與 Gradient Boosting，並針對出險樣本極少（約 4%）調整 Random Forest 的分類門檻。再以非監督式異常偵測（Isolation Forest 等）找出「尚未出險但行為極端」的高風險駕駛，做成 UBI 動態保費分級，並用 Streamlit 做出風險評估示範介面。

## 檔案

| 檔案 | 說明 |
|---|---|
| `IOT期末.pdf` | 期末書面報告（40 頁） |
| `iot_final.ipynb` | 分析、建模與 Streamlit 示範程式（Colab） |
| `期末簡報_車聯網UBI.pptx` | 期末簡報 |
| `telematics_syn-032021.csv` | 原始資料 |
| `latex/` | Overleaf 上的 LaTeX 原始檔：`main.tex`、`圖片/`（EDA、相關係數、特徵重要性、混淆矩陣、研究流程圖）、`UBI 風險評估/`（Streamlit 示範截圖） |

## 資料集

- Synthetic Driver Telematics Dataset（`telematics_syn-032021.csv`，100,000 筆）
  - 下載：http://www2.math.uconn.edu/~valdez/data.html
  - 論文：So, B., Boucher, J.-P., & Valdez, E. A. (2021). Synthetic Dataset Generation of Driver Telematics. *Risks*, 9(4), 58. — https://doi.org/10.3390/risks9040058


## 參考文獻

- Guillén, M., Nielsen, J. P., Ayuso, M., & Pérez-Marín, A. M. (2019). The use of telematics devices to improve automobile insurance rates. *Risk Analysis*, 39(3), 662–672.
- Usman, F., Kuring, P., Antonio, K., & Verbelen, R. (2024). Claim Prediction and Premium Pricing for Telematics Auto Insurance. *Risks*, 12(9), 137.
- Maillart, T. (2021). Toward an explainable machine learning model for claim frequency: A use case in car insurance pricing with telematics data.
- Corradin, A., Denuit, M., & Truong, T. (2022). Joint modeling of claim frequencies and behavioral signals in motor insurance. *ASTIN Bulletin*.
- Korishchenko, K., Stankevich, I., Pilnik, N., & Petrova, D. (2019). Usage-Based Vehicle Insurance: Driving Style Factors of Accident Probability and Severity.
- Xie, S., et al. (2024). Analyzing the Influence of Telematics-Based Pricing Variables on Auto Insurance Risk. *Mathematics*, 12(19), 3150.
