# Airbnb Analysis_Taipei,Taiwan
author：WENG
date："2026-03-15"
### DATA: [https://www.airroi.com/data-portal/markets/new-taipei-taiwan](https://www.airroi.com/data-portal/markets/taipei-taiwan)
##### 共301筆數據資料
Field Name | Description
--------------| -------------
listing_id|Unique identifier for the listing
listing_name|Title of the listing
listing_type|Type of property (e.g., apartment, house, villa)
room_type|	Type of room (e.g., entire home, private room)
cover_photo_url|	URL of the main listing photo
photos_count|	Number of photos available for the listing
host_id	|Unique identifier for the host
host_name|	Name of the host
cohost_ids|	Ids of co-hosts associated with the listing
cohost_names|Names of co-hosts associated with the listing
superhost	|Whether the host is a superhost
country|	Country where the listing is located
state	|State or province where the listing is located
city	|City where the listing is located
latitude|	Geographical latitude coordinate
longitude|Geographical longitude coordinate
guests|	Maximum number of guests allowed
bedrooms|Number of bedrooms available
beds|Number of beds available
baths|Number of bathrooms available
registration	|Indicates if the listing has a registration number
amenities|	List of amenities offered
instant_book	|Whether the listing can be booked instantly
professional_management|	Whether the listing is professionally managed
min_nights|	Minimum number of nights required to book
cancellation_policy	|Type of cancellation policy offered
currency	|Currency used for pricing
cleaning_fee	|The cleaning fee for the listing
extra_guest_fee|	Fee for each extra guest
num_reviews|	Total number of reviews received
rating_overall	|Overall rating score
rating_accuracy|	Rating score for listing accuracy
rating_checkin	|Rating score for check-in experience
rating_cleanliness|	Rating score for cleanliness
rating_communication	|Rating score for host communication
rating_location|	Rating score for location
rating_value	|Rating score for value
ttm_revenue	|Total revenue in trailing twelve months
ttm_revenue_native	|Total revenue in native currency in trailing twelve months
ttm_avg_rate	|Average daily rate in trailing twelve months
ttm_avg_rate_native|	Average daily rate in native currency in trailing twelve months
ttm_occupancy	|Occupancy rate in trailing twelve months
ttm_adjusted_occupancy	|Adjusted occupancy rate in trailing twelve months, excluding owner-blocked days
ttm_revpar	|Revenue per available room (RevPAR) in trailing twelve months
ttm_revpar_native	|Revenue per available room (RevPAR) in native currency in trailing twelve months
ttm_adjusted_revpar	|Adjusted RevPAR in trailing twelve months
ttm_adjusted_revpar_native	|Adjusted RevPAR in native currency in trailing twelve months
ttm_reserved_days	|Number of booked/reserved days in trailing twelve months
ttm_blocked_days	|Number of host-blocked days in trailing twelve months
ttm_available_days	|Number of available days in trailing twelve months
ttm_total_days	|Total number of days in trailing twelve months (reserved + available)
l90d_revenue|Revenue in the last 90 days
l90d_revenue_native	|Revenue in native currency in the last 90 days
l90d_avg_rate	|Average daily rate in the last 90 days
l90d_avg_rate_native	|Average daily rate in native currency in the last 90 days
l90d_occupancy	|Occupancy rate in the last 90 days
l90d_adjusted_occupancy	|Adjusted occupancy rate in the last 90 days
l90d_revpar|	RevPAR in the last 90 days
l90d_revpar_native	|RevPAR in native currency in the last 90 days
l90d_adjusted_revpar|Adjusted RevPAR in the last 90 days
l90d_adjusted_revpar_native	|Adjusted RevPAR in native currency in the last 90 days
l90d_reserved_days|	Number of reserved days in the last 90 days
l90d_blocked_days	|Number of blocked days in the last 90 days
l90d_available_days|Number of available days in the last 90 days
l90d_total_days|Total number of days considered in the last 90 days period

## 目標
希望從最大容納客人數、衛浴、床位、臥室數量等，判斷何種比例之配置受到來台北旅遊的人群歡迎，以及在此配置下的經濟效益，探討何種房源組合能創造最高收益，或是在旅客搜尋該地區時能夠推薦去實現效能的節約，也可以在價格策略決定應該追求「高價低入住率」的精品策略，還是「平價高周轉率」的流量策略。

## 資料前處裡

刪除無效(e.g. ID,url,name...)或缺失值過多的行列，不使用補值以確保所有數據皆為真實值，移除或修正錯誤欄位之資料，並將類別資料進行轉換。
因bedroom之缺失值過多，其中特別填補bedroom為空缺但有bed之資料筆數為1，假定為非客廳與房間分離，但仍為住宿空間，符合其合理性不破壞原有資料之真實性。

### 預設目標參數
根據研究目標我們主要關注：
房源配置：guests、bedrooms、beds、baths
經濟效益指標：過去十二個月的ttm_revenue（年營收）、ttm_avg_rate（平均房價）、ttm_occupancy（入住率）

## 特徵工程+EDA
##### 建立配置組合及數量分布
![alt text](image-14.png)
此圖形能清楚分析出台北Airbnb市場的主流配置是：
1房1床1衛：78間 (32.6%)
1房2床1衛：49間 (20.5%)
1房3床1衛：19間 (7.9%)
2房2床1衛：17間 (7.1%)

##### 透過不同配置計算各種收益指標
```
#床均、最大客營收、最大臥室數營收
df['revenue_per_guests'] = df['ttm_revenue'] / df['guests']
df['revenue_per_bed'] = df['ttm_revenue'] / df['beds']
df['revenue_per_bedrooms'] = df['ttm_revenue'] / df['bedrooms']

# 各配置的平均表現 - 修正agg函數，使用存在的欄位
config_performance = df.groupby('config').agg({
    'revenue_per_bed': 'mean',
    'revenue_per_guests': 'mean',
    'revenue_per_bedrooms': 'mean',
    'ttm_revenue': 'mean',
    'ttm_avg_rate': 'mean', 
    'ttm_occupancy': 'mean',
    'rating_overall': 'mean',
    'config': 'count'  #計數
}).round(2).sort_values('revenue_per_bed', ascending=False)
```
![alt text](image-1.png)
了解不同收益表現下的相關分析，選這五種指標原因為資料未提供入住人數而無法確定人均收益，然在入住人數增加時，成本也將因床位、衛浴設施等部分而上升，
![alt text](image-2.png)
![alt text](image-3.png)
可以發現所有平均收益指標皆為正相關，且平均房價和其他指標呈現中低度正相關，也代表不同房源的訂價策略並不相同，也映證每個房東的收益策略不同。

## 策略指標制定
![alt text](image-4.png)


透過不同指標目的消除房源規模差異
**原有指標**
平均年營收：整體獲利能力
房源數量：該策略的市場規模
**新增指標**
中位數年營收：排除極端值的穩定表現
平均床位營收：每張床能產生的年營收（衡量床位利用效率）
平均上限客數營收：每個最大容納人數產生的營收（衡量空間利用效率）
平均客房營收：每間客房產生的年營收（衡量房間利用效率）
![alt text](image-6.png)
![alt text](image-9.png)
可以透過上述圖表發現大部分房源中，超過半數房東採取高訂價策略，然而在評分中可以發現平價策略的房東所獲得的評分最高，再來是高訂價，最後是低價
再分別標記資料集裡高價、平價、低價策略，可以發現在個別資料中低價房東普遍評價、服務且地理位置較差，雖然與本文中結果相近，都是透過壓低價錢吸引客戶，但並非透過本文中提及的低價流量變現策略，而是品質不佳而造成價錢的壓低，此種普遍回訪且入住數較低，故更貼近本文中所引用之策略更接近為分析圖表中的平價策略。
另外也可以發現高價策略制定在台北是普遍的，而低價流量從評分上而言可以了解到更貼近客戶需求，也可以發現在台北精華地段絕多數房東採取高價品質策略。

## 房源配置選擇模型
##### 參數處理
營收指標選擇平均上限床位營收，因他與其他指標相關性較高，且能夠較直觀的反應人均消費的狀況。
目標變數為 revenue_per_bedrooms（每間客房平均年營收），經過 log 轉換及 Z-score 離群值移除後，作為模型預測目標。特徵包含房間數、衛浴數、床位數、容納人數及服務評分其衍生比例特徵，以及各項評分指標。
![alt text](image-7.png)
![alt text](image-10.png)
##### 模型
訓練了 11 種迴歸模型，包括：
線性正則化模型：Ridge、Lasso、ElasticNet
魯棒迴歸：Huber
集成樹模型：Random Forest、Extra Trees、Gradient Boosting、AdaBoost
支援向量機：SVR
鄰近算法：KNN
決策樹：Decision Tree
並進行超參數調優，以5折交叉驗證選出每種模型的最佳參數組合。
##### 評估指標
採用以下三種指標評估模型性能：
R² (決定係數)：衡量模型對數據的解釋力，範圍 [0,1]，越大越好。
MAE (平均絕對誤差)：預測值與實際值絕對誤差的平均，單位與目標變數相同，越小越好。
RMSE (均方根誤差)：預測誤差平方的平均再開根號，對大誤差較敏感，越小越好。
MAPE (平均絕對百分比誤差)：預測值與實際值之間的絕對誤差除以實際值後的平均百分比，越小越好。
![alt text](image-5.png)
![alt text](image-11.png)
## 結論
##### 最佳模型選擇
透過R²、MAE、RMSE、MAPE比較，最佳模型為Lasso
嘗試用此模型預測收益最高的前10種配置:
![alt text](image-12.png)
並且根據策略指標制定中台北精華地段絕多數採取高價品質策略的結稐可以預測出合適的配置與預期營收
![alt text](image-13.png)
