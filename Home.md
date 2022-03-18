# citygml-osm

PLATEAUの「3D都市モデル」の"GMLファイル"から、OpenStreetMapへのJOSM用のOSMデータを生成します。

![Screenshot.png](doc/Screenshot.png)

- PLATEAUの「3D都市モデル」の"GMLファイル"から、OpenStreetMap形式に変換します。
  - 複合建物は「[リレーション:building](https://wiki.openstreetmap.org/wiki/JA:%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA3D%E3%81%AE%E5%BB%BA%E7%89%A9)」へ変換します。
  - 中空（Inner）部分がある建物も「[リレーション:マルチポリゴン](https://wiki.openstreetmap.org/wiki/JA:Relation:multipolygon)」に変換します。
    - 変換方式は"[リレーション / マルチポリゴン構成](doc/building/Relations.md)"を参照してください。
- 既存データとの調整も行います。
  - OpenStreetMapから現在の建物データ(既存データ)をダウンロードして、変換データと重複チェックを自動的に行います。
  - アップデートするとデータの欠損が発生するような既存データ(リレーションのメンバーやエントランスなどのノードを持つもの等)と重複するPOIはアップデート対象から自動的に除外します。
  - 既存データのタグはそのまま継承されます。
  - 既存データのアップデートを行うので既存データの履歴も継承されます。
  - 複数の既存データと重複する場合は、重複面積が最大の既存データをアップデートします。
- JOSM上で変換後の状況を確認することができます。
  - 既存データと重複するPOI場合は、`MLIT_PLATEAU:fixme=*`が付加され、重複しないPOIと区別できます。
  - 他の建物に統合されて削除されてしまう予定の既存建物もJOSM上で確認可能です。
- アップデートを行いたくないPOIを手動で指定することができるようにしています。
- アップロード前にJOSM上で最終的な目視チェックを行うことができる様にしています。


## 生成物の例

- 変換元ファイル: [53392547_bldg_6697_op2.gml](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.gml) ... 変換元のCityGMLファイル

- 第一段階生成ファイル: [53392547_bldg_6697_op2.osm](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.osm) ... CityGMLファイルからOSMファイルへ変換

- 第二段階生成ファイル: [53392547_bldg_6697_op2.org.osm](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.org.osm) ... 既存のOSMデータ

- 第三段階生成ファイル: [53392547_bldg_6697_op2.mrg.osm](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.mrg.osm) ... 既存のOSMデータとマージしたOSMファイル


# 使い方

## Step 1 : GMLからOSMへの変換

第一段階ではPLATEAUの「3D都市モデル」の"GMLファイル"をOpenStreetMapの形式に変換した"OSMファイル"を生成します。

![startup.pu](doc/startup.png)

- (1) [GitHub-Release](https://github.com/yuuhayashi/citygml-osm/releases) から 'citygml-osm-1.3.x.zip' をダウンロードして、'任意のフォルダ'に解凍する<br/> `citygml-osm-jar-with-dependencies.jar` と `conversion.json` が解凍されます
  - [GitHub](https://github.com/yuuhayashi/citygml-osm)の右側にある「[Release](https://github.com/yuuhayashi/citygml-osm/releases)」欄から最新'Latest'版をダウンロードしてください

- (2) [オープンデータ公開サイト](https://www.geospatial.jp/ckan/dataset/plateau)から「3D都市データ」をダウンロードする
  - 「3D都市データ」（地域を選択）→「CityGML」→ ダウンロード

- (3) ダウンロードしたZIPファイルを'任意のフォルダ'に解凍する。<br/>ファイル末尾が「`*.gml`」のファイルをため置きます。
  - 解凍されたフォルダ → 「udx」 → 「bldg」 にZIPファイルがあり、このZIPを解凍すると 「`*.gml`」が得られます。

- (4) コマンドターミナルから`run.sh`または`run.bat`を実行<br/>「`*.osm`」、「`*.org.osm`」、「`*.mrg.osm`」ファイルが生成される

```:run.sh
  $ cd (解凍先フォルダ)
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 1st
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 2nd
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 3rd
```

- (5) JOSMを起動して、「`*.mrg.osm`」ファイルをJOSMにドロップしてください。<br/>生成されたデータを確認することができます。


## Step 2 : 変換されたPOIの確認

`run.sh`を実行して `*.mrg.osm` を作成した後に、JOSMで `*.mrg.osm` を開くことで既存データと重複するPOIが確認できるようになります。JOSMのフィルタ機能を使って `MLIT_PLATEAU:fixme` がついたPOIを表示することで確認できます。
（但し、この重複確認機能のために `*.mrg.osm` をOpenStreetMapへアップロードすることはできなくなりました。）


- (6) JOSM上で、変換後のPOIを確認します。<br/>不要な（アップロードしたくない）POIは削除してください。（JOSM上から消えたPOIは更新されません）
  - JOSMで 既存データとの重複を確認し、PLATEAUデータのインポートをやめたい場合には その部分のPOIをJOSM上で「削除」してください。削除予定のPOIもそのPOIを「削除」することで削除を取りやめることができます。（削除予定のPOIをJOSM状に残すとそのPOIが削除されます）

- (7) 不要な（アップロードしたくない）POIを削除したら、レイヤ「`*.mrg.osm`」を『名前をつけて保存』してください。保存ファイル名は「`checked.osm`」とします。
  - 保存ファイル名は「`checked.osm`」固定です。
  - 「`checked.osm`」や「`*.mrg.osm`」は、そのままではOSMにアップロードすることはできません（できるけど既存データを壊してしまいます）。

## Step 3 : OpenStreetMapへアップロード

- (8) コマンドターミナルから`uploader.sh`または`uploader.bat`を実行してください。<br/>「`upload.osm`」ファイルが生成されます。

```:uploader.sh
  $ cd (解凍先フォルダ)
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 4th
```

- (9) JOSMを起動して、「`upload.osm`」ファイルをJOSMにドロップしてください。
  - 生成された`upload.osm`は、JOSMで開くことで、OpenStreetMapへアップロードすることができます。

- (10) レイヤ「`upload.osm`」を"アップロード"してください。
  - アップロード実行前に、妥当性検証などを行って最終調整を行ってからアップロードしてください。


------

## Release note

 - [Release note](Release)


## Specification / 仕様

- [Transformation / データフォーマット変換](Transformation)
- [既存POIとのオーバーラップ](Overlap)
- 建物オブジェクトの構成例 : [建物リレーション / マルチポリゴン構成](doc/building/Relations)
- [中空部分がある複合ビルディングの書き方](Building)


## 内部資料

- [クラス関連図](doc/citygml/class.png)
- [データベース テーブル 関連図](doc/citygml/dbTables.png)


## 関連サイト

 - [3D都市モデル（Project PLATEAU）ポータルサイト](https://www.geospatial.jp/ckan/dataset/plateau)
 - [オープンデータ公開サイト](https://www.geospatial.jp/ckan/dataset/plateau)

 - [OpenStreetMap Wiki - JA:MLIT_PLATEAU](https://wiki.openstreetmap.org/wiki/JA:MLIT_PLATEAU)
 - [OpenStreetMap Wiki - JA:MLIT_PLATEAU/imports_outline](https://wiki.openstreetmap.org/wiki/JA:MLIT_PLATEAU/imports_outline)

 - [JA:基本的な3Dの建物](https://wiki.openstreetmap.org/wiki/JA:%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA3D%E3%81%AE%E5%BB%BA%E7%89%A9)
 - [JA:Relation:multipolygon](https://wiki.openstreetmap.org/wiki/JA:Relation:multipolygon)
 - [中空部分がある複合ビルディングの書き方](doc/building/Building.md)
 - [osmbuilding 東京駅](https://osmbuildings.org/?lat=35.62651&lon=139.77533&zoom=17.0&tilt=45&rotation=109)

