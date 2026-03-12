# データ異常検知ダッシュボード
## BigQuery ML（k-means）を用いた不整合レコード検出

## 概要
通常のルールベース制約では検出が難しい複合的な不整合レコードを、
機械学習（k-meansクラスタリング）を用いて検出するシステムです。
実務でのデータ品質管理経験をもとに個人開発しました。

## 背景・課題
データ基盤に蓄積されたレコードの中には、単純なNOT NULLや
外部キー制約では捉えられない複合的な異常データが存在します。
本プロジェクトではBigQuery MLのk-meansを活用し、
正常パターンから外れるレコードをスコアリングして検出します。

## 使用技術
- Python 3.x
- Google BigQuery
- BigQuery ML（k-means）
- Pandas
- Matplotlib

## システム構成
```
creditcard.csv（284,807件）
        ↓
Google BigQuery（データ投入）
        ↓
BigQuery ML k-means（モデル学習・異常スコア算出）
        ↓
Python / Matplotlib（可視化・ダッシュボード生成）
```

## 結果
![ダッシュボード](gazou_colab.png)

- 全件数：1,000件
- 異常候補件数：10件（全体の1%）
- 異常スコア最大値：175.53
- クラスタ3に異常レコードが集中

## 工夫した点
- `standardize_features=TRUE`で特徴量のスケールを統一
- 上位1%を異常候補として閾値設定
- クラスタ別・スコア分布・上位件数を3つのグラフで可視化

## 使用データ
[Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
