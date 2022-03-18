# citygml-osm

## Overview / 概要

PLATEAUの「3D都市モデル」の"GMLファイル"から、OpenStreetMapへのJOSM用のOSMデータを生成します。

![Screenshot.png](doc/Screenshot.png)

- PLATEAUの「3D都市モデル」の"GMLファイル"から、OpenStreetMap形式に変換します。
  - 複合建物は「[osm wiki:リレーション:building](https://wiki.openstreetmap.org/wiki/JA:%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA3D%E3%81%AE%E5%BB%BA%E7%89%A9)」へ変換します。
  - 中空（Inner）部分がある建物も「[osm wiki:リレーション:マルチポリゴン](https://wiki.openstreetmap.org/wiki/JA:Relation:multipolygon)」に変換します。
    - 変換方式は"[リレーション / マルチポリゴン構成](Relations)"を参照してください。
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

------

## Release note

 - [Release note](Release)


## [How to use / 使い方](How_to_use)
 - [How to use / 使い方](How_to_use)


## Specification / 仕様

### Transformation / データフォーマット変換
 - [Transformation / データフォーマット変換](Transformation)
   - 2nd : [OsmUpdater](OsmUpdater)

### 既存POIとのオーバーラップ
 - [既存POIとのオーバーラップ](Overlap)

### 建物オブジェクトの構成例
 - 建物オブジェクトの構成例 : [建物リレーション](Relations)
 - 建物オブジェクトの構成例 : [マルチポリゴン構成](multipolygon)
 - [中空部分がある複合ビルディングの書き方](Building)

### 生成物の例
- 変換元ファイル: [53392547_bldg_6697_op2.gml](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.gml) ... 変換元のCityGMLファイル
- 第一段階生成ファイル: [53392547_bldg_6697_op2.osm](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.osm) ... CityGMLファイルからOSMファイルへ変換
- 第二段階生成ファイル: [53392547_bldg_6697_op2.org.osm](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.org.osm) ... 既存のOSMデータ
- 第三段階生成ファイル: [53392547_bldg_6697_op2.mrg.osm](https://yuuhayashi.github.io/citygml-osm/src/test/resources/53392547_bldg_6697_op2.mrg.osm) ... 既存のOSMデータとマージしたOSMファイル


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

