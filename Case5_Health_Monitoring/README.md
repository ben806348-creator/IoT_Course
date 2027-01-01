# Case 5｜穿戴裝置健康監測與跌倒偵測

物聯網與大數據策略課程 Case 5（AI-Driven IoT）。使用穿戴式感測器的生理訊號（心率、血氧、體溫）與動作訊號（三軸加速度、陀螺儀），分類健康狀態：Normal、Hypertension、Hypotension、Fever、Hypoxia、Fall。

## 內容

1. **探索性資料分析**：各健康狀態下的特徵分布、相關係數、加速度與陀螺儀強度、心率變異（HRV）、3D 加速度空間
2. **資料前處理與特徵工程**：臨床合理性檢查、時域滑動視窗統計量、模擬 FFT 功率譜、加加速度（Jerk）與傾斜角、聯合多任務標籤
3. **模型比較**：SVM (RBF)、Random Forest、Gradient Boosting、Logistic Regression，分層 10 折交叉驗證
4. **可解釋性**：特徵重要性、SHAP
5. **邊緣部署模擬**：模型序列化，以及自適應滑動視窗加有限狀態機（FSM）的邊緣推論引擎

## 檔案

| 檔案 | 說明 |
|---|---|
| `iot_ai_driven.ipynb` | 完整程式與執行結果（Colab） |
| `images/` | 從筆記本匯出的 11 張圖 |

## 結果（分層 10 折交叉驗證）

| 模型 | Accuracy | F1-score |
|---|---|---|
| SVM (RBF) | 0.908 | 0.88 |
| Random Forest | 1.000 | 1.00 |
| Gradient Boosting | 1.000 | 1.00 |
| Logistic Regression | 0.967 | 0.95 |

注意：經過臨床合理性檢查與去重之後，只剩 36 筆有效樣本（原始 612 筆），所以分數偏高，不代表模型在真實資料上也有同樣表現。

![特徵重要性](images/09_feature_importance.png)
![SHAP](images/11_shap_summary.png)

## 資料集

- Remote Health Monitoring and Fall Detection in Elderly People（Mendeley Data，模擬資料，612 筆、17 位受試者）— https://data.mendeley.com/datasets/tf56mbyg69
- 原始檔 `healthmonitoringandfalldetection.csv` 已放在這個資料夾（CC BY 4.0，DOI 10.17632/tf56mbyg69，未修改）
