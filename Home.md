# STEVIA

![STEVIA Banner](images/Banner.jpg "STEVIA Banner")

STEVIA は 建築構造架構の可視化ツールです。  
ST-Bridge file(.stb) を読み込んで、表示をします。  
対応するデータの形式を一貫構造計算ソフトから出力されてるstbデータとすることで、使用しているソフトに限らずモデルの生成ができ、かつ可視化用に別途モデリングする必要がないことが特徴です。  
部材の色分け表示機能などがあり、架構のチェックやプレゼンテーションを容易にすることを目的としています。

## ダウンロード

[STEVIA ダウンロードリンク](https://booth.pm/ja/items/1923637)  
[ここから](https://booth.pm/ja/items/1923654) 支援していただけるとモチベーションがあがります。

## 各操作モード

+ [トップ画面の説明](./トップ画面の説明)
+ [Desktopモードの説明](./Desktopモードの説明)
+ [VRモードの説明](./VRモードの説明)

## ST-Bridgeについて

ST-Bridgeの規格を作成している [building SMART Japan の構造設計小委員会様](https://www.building-smart.or.jp/meeting/buildall/structural-design/) での記載を引用します。

> ST-Bridgeとは・・・日本国内の建築構造分野での情報交換のための標準フォーマット
>
> + 利用範囲を明確にすることによって、IFCよりシンプルで扱い易い
> + 日本独自の表現方法を取り込む（通り芯、部材配置と断面符号、配筋情報）
> + 国内の構造系アプリ、躯体積算アプリ、3次元オブジェクトCADとの連携を目指す

## 対応している機能

詳細な使用方法は上記の各操作モードでの説明をご確認ください。

+ 対象は ST-Bridge 1.4 (ver2 は今後対応予定)
+ 部材の表示
  + 柱、間柱、大梁、小梁、ブレース、スラブ に対応
  + 壁、杭 は非対応
+ 配筋表示
  + 柱、間柱、大梁、小梁 に対応
  + 床、壁、杭 には非対応
+ チェックボックスによる部材・配筋の表示/非表示の切り替え
+ 部材の表示色の変更
  + RGBA で0～1の間での入力に対応
  + 配筋についてはデフォルト色のみで変更不可
  + CFT、SRCは色変更に対応していないためマゼンタで表示
+ カメラのの焦点距離の設定
  + デフォルト値は50mm
+ VR対応
  + アバターとしてVRMの読み込み機能

## 開発環境

+ Unity 2018.4.13f1 で開発
+ Windows10 で動作確認

## ライセンス

[MIT](https://github.com/hrntsm/STEVIA-Stb2U/blob/master/LICENSE)

## コンタクト

詳細のお問い合わせ、バグ等については以下よりご連絡ください。

+ Twitter : [@hiron_rgkr](https://twitter.com/hiron_rgkr)
+ URL : [https://hrntsm.com/contact/](https://hrntsm.com/contact/)
+ E-mail : stevia(at)hrntsm.com
  + change (at) to @
