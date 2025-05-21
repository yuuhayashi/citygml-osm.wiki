# 「citygml-osm」を使った openStreetMap の編集方法

## Step 1 : インストール

### 1-1 Java実行環境のインストール

1. すでにJavaの実行環境がインストールされているかどうかを確認してください。コマンドターミナルで下記のコマンドを入力すると、既存のJava実行環境のバージョンが表示されます。
```
java -version
```

<img width="720" alt="java-version" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/2b156ca5-c7df-41ff-818d-70f0501d11dd">

この例では「Java 11」がインストール済みとなっています。

「citygml-osm」では、「Java 11」または「Java 17」が必要です。「Java 8」の場合は「Java 11」または「Java 17」にアップグレードしてください。
下記のサイトから「Java 17」を取得してインストールしてください。

- [Azul Java17 Download](https://www.azul.com/downloads/?version=java-17-lts&package=jdk-fx#zulu)

### 1-2 JOSMのインストール

「JOSM」がインストールされていない場合は、下記のサイトからインストールしてください。

- [JOSM wiki](https://josm.openstreetmap.de/)

### 1-3 「citygml-osm」のインストール

- 「GitHubの[citygml-osm Release](https://github.com/yuuhayashi/citygml-osm/releases)」 から 最新の'citygml-osm-x.x.x.zip' をダウンロードして、'任意のフォルダ'に解凍する<br/> `citygml-osm-jar-with-dependencies.jar` と `conversion.json` が解凍されます。

<img width="720" alt="Downloads" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/b6ac8fc8-78b7-4523-9d44-19232bb68998">


## Step ２ : GMLからOSMへの変換

### 2-1 "OSMファイル"を生成

PLATEAUの「3D都市モデル」の"GMLファイル"をOpenStreetMapの形式に変換した"OSMファイル"を生成します。

<img width="600" alt="作業フロー" src="doc/startup.png">

「citygml-osm」をインストールしたフォルダに、PLATEAUの「3D都市モデル」からダウンロードした"GMLファイル"を配置し、下記のコマンドを実行するとOpenStreetMapの形式に変換した"OSMファイル"を生成します。
ただし、変換された"OSMファイル"は次項の「task-bldg」のサイトで配信されていますので、この処理を実行する必要はありません。

```
java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 1st
```

### 2-2 「task-bldg」からOSMデータをダウンロードする

「task-bldg」のサイトでは、PLATEAUの「3D都市モデル」にある"GMLファイル"をOpenStreetMapの形式に変換した"OSMファイル"を生成したものを配信しております。

|<img width="720" alt="task-bldg-top" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/94aeb0ad-a9e7-4bc8-a028-77bd1833cda6">|
|:-:|

- (1) [PLATEAUタスク管理サイト](http://surveyor.mydns.jp/task-bldg/) から「OSM形式に変換済みの3D都市データ」をダウンロードする
  - 「ダウンロード」の手順は 「[PLATEAUタスク管理サイト HowTo](https://github.com/yuuhayashi/task-bldg/wiki/HowToUse#%EF%BC%91-plateau%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B)」 を参照してください。

- (2) ダウンロードしたZIPファイルを「citygml-osm」をインストールしたフォルダに解凍してください。
  - このZIPを解凍すると 「OSM形式に変換済みの3D都市データ `*.osm`」が得られます。

<img width="720" alt="faile list" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/dff9b4f4-6536-4bff-85cb-35ca7c017ae5">

- (3) コマンドターミナルから (2)のフォルダに移動して,下記のコマンドを実行します。
  - 「2nd.bat」または「2nd.sh」を起動することでも起動できます。

```
  $ cd (解凍先フォルダ)
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 2nd
```

<img width="720" alt="faile list" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/302f254b-18bd-44fc-95c2-2c7f8fd31d00">

  - 「`*.org.osm`」ファイル(OSMデータベース内の建物データ)が生成されます。

- (4) 同様にして 下記のコマンドを実行します。
  - 「3rd.bat」または「3rd.sh」を起動することでも起動できます。

```
  $ cd (解凍先フォルダ)
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 3rd
```

  - 「`*.mrg.osm`」ファイル(既存建物データとPLATEAUデータとの競合チェック済みデータ)が生成されます。


## Step ３ : 変換されたPOIの確認

(1) JOSMを起動して、「`*.mrg.osm`」ファイルをJOSMにドロップしてください。<br/>生成されたデータを確認することができます。

<img width="720" alt="JOSM" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/13c4a12f-62e4-41e3-9ade-c11cd4a02dd7">

 JOSMで `*.mrg.osm` を開くことで既存データと重複するPOIが確認できるようになります。JOSMのフィルタ機能を使って `MLIT_PLATEAU:fixme` がついたPOIを表示することで確認できます。

(2) JOSM上で、変換後のPOIを確認します。<br/>不要な（アップロードしたくない）POIは削除してください。（JOSM上から消えたPOIは更新されません）
  - 背景地図にできるだけ最新の航空写真を使用することで建物の有無をある程度確認できます。
  - 航空写真で判断できない場合は、現地調査で判断してください。

<img width="720" alt="JOSM" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/2c0556c9-b218-4548-b11b-52312096a042">

(3) JOSMで 既存データとの重複を確認し、PLATEAUデータのインポートをやめたい場合には その部分のPOIをJOSM上で「削除」してください。削除予定のPOIもそのPOIを「削除」することで削除を取りやめることができます。（削除予定のPOIをJOSM状に残すとそのPOIが削除されます）
  - 背景地図に `OpenStreetMap Cart (Standard)` を使うことで、既存の建物を表示することができます。
  - 既存の建物と、PLATEAUデータとを比較して、PLATEAUを適用するかどうかを決めてください。
    - PLATEAUを適用する場合は、特に何もする必要はありません。
    - 既存建物をそのままにしてPLATEAUを適用したくない場合は、背景の`OpenStreetMap Cart (Standard)`に表示された建物に重複している POI(オブジェクト）をすべてJOSM上から削除してください。POIの内容や種別に関係なく重複しているものはすべて削除してください。
    - POI（オブジェクト）の削除によって一部のリレーションのメンバーが欠損したリレーションができることがあります。その場合は、不完全になったリレーションの他のメンバーも削除した上、リレーションを削除してください。

(4) 不要な（アップロードしたくない）POIを削除したら、レイヤ「`*.mrg.osm`」を『名前をつけて保存』してください。保存ファイル名は「`checked.osm`」とします。
  - 保存ファイル名は「`checked.osm`」固定です。
  - 「`checked.osm`」や「`*.mrg.osm`」は、そのままではOSMにアップロードすることはできません（できるけど既存データを壊してしまいます）。

<img width="720" alt="JOSM" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/2498f668-8233-487e-b2c5-15d259ef992f">

## Step 4 : OpenStreetMapへアップロード

### 4-1 「upload.osm」ファイルを生成する

コマンドターミナルから下記のコマンドを実行してください。<br/>「`upload.osm`」ファイルが生成されます。
  - 「4th.bat」または「4th.sh」を起動することでも起動できます。
```:uploader.sh
  $ cd (解凍先フォルダ)
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 4th
```

### 4-2 妥当性チェック

JOSMを起動して、「`upload.osm`」ファイルをJOSMにドロップしてください。
  - 生成された`upload.osm`を、JOSMで開くことで OpenStreetMap へアップロードすることができます。

JOSMで、「妥当性検査」を実施してエラーやワーニングが出ないことを確認してください。
  - もし、エラーが発生した場合は、通常の編集通りに修正してください。
  - どうしてもエラーが解消しない場合は 問題の箇所をJOSMから削除してください。

#### (1)「amenityの中にamenityがある、shopの中にshopがある」

- 建物POIの`amenity=*`タグを削除する [詳細はIssue#17参照](https://github.com/yuuhayashi/task-bldg/issues/17)

- 建物POIの`shop=*`タグを削除する [詳細はIssue#17参照](https://github.com/yuuhayashi/task-bldg/issues/17)

#### (2)「リレーションメンバーのロールがプリセットBuildingのテンプレートの式'building=*'に含まれていません。」

- `outline`メンバーのPOIを`building:part=yes`から`building=yes`に変更 [詳細はIssue#119参照](https://github.com/yuuhayashi/citygml-osm/issues/119)

#### (3) 「自身で交差するウェイ」

- 重複、交差している部分を手動で修正してください。修正方法は「 [警告:「自身で交差するウェイ」の対策方法](https://github.com/yuuhayashi/citygml-osm/issues/131)」を参照してください。

#### (4) 「ウェイが同じ区間を二度含んでいる」

- 手作業で不要なウェイを削除してください。 [詳細はIssue#103参照](https://github.com/yuuhayashi/citygml-osm/issues/103)

#### (5) 「混合タイプの重複ノード」

- 建物が「点」でくっついているものは建物を分離させる。「線」で接しているものは接したライン上のノードを「ノードの結合」を行ってください。 [詳細はIssue#101参照](https://github.com/yuuhayashi/citygml-osm/issues/101)

#### (6) 「重なった建物」

- 建物が「点」でくっついているものは建物を分離させる。「線」で接しているものは接したライン上のノードを「ノードの結合」を行ってください。 [詳細はIssue#98参照](https://github.com/yuuhayashi/citygml-osm/issues/98)

### 4-3 アップロード実施

レイヤ「`upload.osm`」を"アップロード"してください。

<img width="600" alt="JOSM" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/789f2692-6f49-4a56-bee4-5380dfc59aa1">

- (1) 概略コメントを入力。この例では「PLATEAUでーたを参考に建物を編集」と入力しています。
- (2) データソースの記入。この例では既存建物状態を確認するために参考にした `OpenStreetMap Carto (Standard)` と航空写真`Mapbox Satelite` とPLATEAUデータの形状と内容の参照として `MLIT_PLATEAU` を記載しています。

### 4-4 データアップロード時に起きる「不審なデータ」の対策
- レイヤ「`upload.osm`」をアップロードすると、下記のような妥当性検証エラーが発生する場合があります。

  ![スクリーンショット 2023-10-08 8 00 43](https://github.com/yuuhayashi/task-bldg/assets/4383607/6578cce5-ad36-430d-a0d1-f9d1ace23372)

#### アップロード時に競合が発生した場合の解決方法

- レイヤ「`upload.osm`」をアップロードすると、下記のような競合エラーが発生する場合があります。

  ![nodeFaile](https://github.com/yuuhayashi/citygml-osm/assets/4383607/55bc7dda-188b-4c7c-9fc7-f0c300e7aca0)

  - 1.「競合の解決の準備」ボタンを押してください。

  - 2. JOSMメニュー→ [ファイル] → [データを更新] を選択。データのダウンロードが行われ競合が検出されます。

    ![競合が検出されました](https://github.com/yuuhayashi/citygml-osm/assets/4383607/8708aa79-501e-475c-a91a-e67ad2f39bd4)

  - 3. 「削除または移動されたオブジェクト」ダイアログが表示された場合、**「無視する」ボタン**をクリック

    ![削除または移動されたオブジェクト](https://github.com/user-attachments/assets/8a787e46-7de3-47f0-8668-fbdbe95bae3d)

  **「無視する」ボタン**をクリック！！ （「サーバでチェック」をクリックすると悲惨なことになります！）


  - 4. 競合パネルの項目を選択して「解決」ボタンをクリック

    ![2件が未解決です](https://github.com/yuuhayashi/citygml-osm/assets/4383607/812e495d-e828-4614-a387-e08a3d9e3055)

  - 5. '''自分の編集を結合したバージョンに適合'''させて 「解決を適用」ボタンを押します。これを競合パネルに表示された分だけ繰り返します。

    <img width="720" alt="解決を適用" src="https://github.com/yuuhayashi/citygml-osm/assets/4383607/b02d3126-4494-4308-b981-2eab930e883e">


## Step 5 : 「変更セット」の確認と作業報告

### 5-1 「変更セット」の確認

(1) アップロードを行ったら「変更セット」を確認してください。

  1. 直前に更新したオブジェクトを選択する。
  2. JOSMメニューの「表示」ー「詳細な情報」を選択する。

  <img width="720" src="https://user-images.githubusercontent.com/4383607/273367498-559d2621-7133-4cb2-9f29-9983031b38a8.png">

  3. 「変更セット」が表示されます。

  <img width="600" src="https://github.com/yuuhayashi/task-bldg/assets/4383607/220c75ab-b5e2-4404-9644-154c04cee98c">

### 5-2 「編集完了」報告

[PLATEAUタスク管理サイト](http://surveyor.mydns.jp/task-bldg/) で、編集対象の地域に「編集完了」の登録を行ってください。

|<img width="600" alt="task-bldg-top" src="https://user-images.githubusercontent.com/4383607/280499457-ac958664-8552-42b4-a33d-0082b505de69.png">|
|:-:|

  - 「編集完了」の手順は 「[PLATEAUタスク管理サイト HowTo](https://github.com/yuuhayashi/task-bldg/wiki/HowToUse#5-%E7%B7%A8%E9%9B%86%E5%AE%8C%E4%BA%86%E3%81%AE%E7%99%BB%E9%8C%B2%E3%82%92%E8%A1%8C%E3%81%86)」 を参照してください。


------

## Tools : "pack"機能

- 「`*.gml`」ファイルから生成されたファイルをGMLファイル単位にまとめた「ZIPファイル(`*.zip`)」に変換する機能。「[PACKコマンド](Pack.md)」
