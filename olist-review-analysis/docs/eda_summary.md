## 課題
低評価レビューに関係しそうな要因を探す。

## 見る観点
配送遅延・送料・商品価格・商品カテゴリ・顧客地域・支払い方法・購入曜日・時間帯・商品数


## 考察
決済総額 payment_value:値段が上がるにつれ評価が下がる
商品代金 price：あまり影響なし
送料 freight_value：送料が上がるにつれ評価が下がるが、大した差はなさそう  
支払方法 payment_type：どの方法でも割合同じ  
商品カテゴリ product_category_name：割合似ている、サンプル数が少ない物がある  
顧客の州 customer_state：SPが多い  
売人の州 seller_state：SPが断トツで多い  
顧客と売人の市が同じ場合→レビューの評価が上がる  
顧客と売人の州が同じ場合→レビューの評価が上がる  
商品数 order_item_id：多いと評価が低い 
注文 order_purchase_timestampした曜日 ：土日件数少し減るが、割合は変わらない  
配達した曜日 order_delivered_customer_date：土日件数少なく、低評価の割合が増える  
レビューした曜日 review_creation_date：日月件数少ない。週末になるにつれ低評価が増える
注文した時間：夜中に注文した人の低評価が多い
配達した時間：夜中配達の低評価が多い



### 時系列データ
注文  
order_purchase_timestamp  
        │  
注文承認  
order_approved_at  
        │  
配送業者へ引渡し  
order_delivered_carrier_date  
        │  
顧客へ配送  
order_delivered_customer_date  
        │  
レビュー投稿  
review_creation_date  
        │  
レビュー返信  
review_answer_timestamp  

基準日  
├─ shipping_limit_date（発送期限）  
└─ order_estimated_delivery_date（配送予定日）  

注文から配達まで日数が少なくなるほど、評価が上がる  
配達予定から配達まで日数が少なくなるほど、評価が上がる  
レビュー投稿から注文まで日数が少なくなるほど、評価が上がる  
レビュー投稿から配達まで日数が少なくなるほど、評価が上がる  
遅延するとレビューが下がる