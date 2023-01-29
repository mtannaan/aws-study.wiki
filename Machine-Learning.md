# Modelling

## Feature Engineering
- Bag of Words
  - 単語を次元、出現頻度をその次元の座標としたベクトル

## SageMaker組み込みアルゴリズム

- Linear Learner
- XGBoost
- KNN
- 決定木
- RF
- 画像分類
- オブジェクト検出
- Semantic Segmentation
- BlazingText (Word2vec, テキスト分類)
- Seq2seq
- Object2vec

いずれも分類・回帰どちらにも使える。ほかにもいろいろ（教師なし、教科学習、NLP、、）

## トレーニングジョブ

S3は入力・出力いずれも指定する必要がある

<img width="805" alt="image" src="https://user-images.githubusercontent.com/12782884/213908343-e0339a31-1844-4221-9af7-1da4e967bbaa.png">

## AIサービス
- Amazon Translate: 機械翻訳
- Amazon Lex: チャットボット・音声ボット
- Amazon Polly: 音声合成
- Amazon Transcribe: 文字起こし
- Amazon Rekognition: 画像・動画分析
- Amazon Comprehend: NLP. テキストからインサイトや関係性を発見
- Amazon Personalize: レコメンド・ユーザーセグメンテーション
- Amazon Textract: OCRのすごいやつ
- Amazon Mechanical Turk: crowdsourcing marketplace
- Amazon SageMaker Ground Truth: ラベリングツール。PublicにするとMechanical Turkと連携

## API
SageMakerエンドポイントを、Lambdaから呼び出す。LambdaをAPI Gatewayで公開する。

## Networking
VPCをattachしてもしなくてもよい。「直接インターネットアクセス」を有効化すると、AWSが管理するSageMakerのVPCに（も）ENIができる

## Amazon SageMakerエンドポイントの自動スケーリング
SageMakerエンドポイントの裏にはEC2インスタンスがいる。CloudWatchメトリクスをもとにスケーリングするようポリシーを設定できる

## Streaming Ingestion
Kinesis Data Stream => Kinesis Data Firehose (+ Glue Catalog) => S3 => Athena JDBC Connector

# EMR
- マスターノード: クラスタ
- コアノード: データ (HDFS)
- タスクノード: コンピュート