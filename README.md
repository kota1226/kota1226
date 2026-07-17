# kota1226

東京電機大学大学院 工学研究科 情報通信工学専攻 修士1年。

サンゴ礁を対象に、環境センサデータと海中画像を機械学習で扱う研究をしています。並行して、教育系スタートアップでフルスタック開発を通算3年(学部での長期インターン2年 + 大学院を休学しての正社員1年)経験しました。

## 研究

### 修士(現在)

沖縄海域のサンゴ礁を対象に、環境センサデータと海中画像を機械学習で統合し、サンゴの状態を定量的に評価する研究に取り組んでいます。

現場で局所環境を測るセンサーノードを自作しています。M5Stack ATOM S3(ESP32-S3)に、光量(TSL2591)・深度(Bar02)・水温(DS18B20)・塩分(DFR0300-H)・pH(SEN0161-V2)を接続する構成です。アナログセンサーは内蔵 ADC のノイズを避けるため、外部 ADC(ADS1115)を経由して読んでいます。塩分は水温で値が変わるので、水温センサーの実測値で温度補正しています。光量・水温・深度・塩分は実測で動作を確認しました。

→ [coral-sensor-node](https://github.com/kota1226/coral-sensor-node)

### 学部(卒業研究)

Mask R-CNN / YOLOv8 によるサンゴ白化領域の自動検出と白化割合の定量化に取り組みました。データセットの構築とアノテーションから、学習、評価まで一貫して担当しました。

labelme でアノテーションした画像を二値マスクに変換し、反転・回転で水増しして、COCO 事前学習の重みから heads 層を転移学習する、という流れを実装しています。評価には mAP・Precision・Recall・IoU を使いました。

→ [graduation-research](https://github.com/kota1226/graduation-research) — このうち、Mask R-CNN でサンゴ(ミドリイシ)を検出する部分のコード

## 実務経験

### 株式会社スクーミー — 通算3年

高校生向けプログラミング教育サービスの開発。学部での長期インターン2年と、大学院を休学しての正社員1年です。

- プログラミング教育用 Web エディターを、デスクトップアプリから Web へ移行し、機能を追加しました。構想からリリースまで約半年で担当しました
- フロントエンドからバックエンド、AWS 上のサーバ構築、データベース設計、保守まで担当しました

使用技術: React / JavaScript / Python / FastAPI / AWS / SQL / Docker / Git・GitHub

サービス: [fox.schoomy.com](https://fox.schoomy.com)

※ 実務のコードは private のため公開していません。

## FabLab品川

障がいのある方向けの自助具の3Dモデルを開発しました。利用者ごとに身体条件が異なり、一人ひとりに合わせて作り直す手間が課題でした。そこで、変数を操作するだけで各人の身体的ニーズに合った形状を出力できる、パラメトリックなモデルを作りました。

参考: [FabLab品川の活動アーカイブ](https://www.fablab-shinagawa.org/archive/index.html)

## 技術

実装経験のある言語: Python / Java / JavaScript / TypeScript / React / C / C# / HTML / CSS

| 分野 | 使用したもの |
|---|---|
| Web フロントエンド | TypeScript, React |
| Web バックエンド | Python, FastAPI |
| 基盤・データ | AWS, SQL, Docker |
| 機械学習・画像 | Mask R-CNN, YOLOv8, TensorFlow / Keras, OpenCV |
| 組み込み | Arduino(ESP32), I²C / 1-Wire / シリアル通信 |

## リポジトリ

| リポジトリ | 内容 |
|---|---|
| [coral-sensor-node](https://github.com/kota1226/coral-sensor-node) | 修士研究で使っている水中環境センサーノード(ATOM S3 / Arduino) |
| [graduation-research](https://github.com/kota1226/graduation-research) | 卒業研究。Mask R-CNN によるサンゴの検出 |
