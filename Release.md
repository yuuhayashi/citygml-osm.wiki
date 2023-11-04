# citygml-osm
# Release

- [v1.4.14](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.14)
  - fix #119 妥当性検証エラー：「リレーションメンバーのロールがプリセットBuildingのテンプレートの式'building=*'に含まれていません。」の解決

- [v1.4.13](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.13)
  - fix #117 「建物コード」の記入

- [v1.4.12](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.12)
  - fix #117 「建物コード」の記入
  - fix #115 既存ノードの処理

- [v1.4.11](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.11)
  - fix #117 「建物コード」の記入
  - fix #115 既存ノードの処理

- [v1.4.10](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.10)
  - fix fix #93 addr:fullタグの変換削除
  - fix #89

- [v1.4.9](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.9)
  - fix #88 : データ配信用のGeojsonファイルを "pack"実行時に生成する機能を追加しました。

- [v1.4.8](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.8)
  - fix #86 : ツール "pack"にGeojson作成機能を追加
  - fix #87 : ツール"unpack"機能

- [v1.4.7](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.7)
  - fix #81 : ZIPにまとめたファイルは削除する
  - fix #82 : 追い焚き機能 2nd
  - fix #83 : 追い焚き機能 3rd
  - fix #84 : Camel Cache の設定

- 2022-05-01 [v1.4.5](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.5)
  - [Fixed #79](https://github.com/yuuhayashi/citygml-osm/issues/79) リレーションにbuilding:partのタグを反映させる
  - [Fixed #77](https://github.com/yuuhayashi/citygml-osm/issues/77) "building=no"対策
  - [Fixed #74](https://github.com/yuuhayashi/citygml-osm/issues/74) 追い焚き機能

- 2022-04-13 [v1.4.4](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.4)
  - [Fixed #76](https://github.com/yuuhayashi/citygml-osm/issues/76) 横浜の都市部で1st処理がエラー終了する問題の対策
  - ドキュメントをWikiページに移動させました。

- 2022-03-17 [v1.4.3](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.3)
  - [Fixed #60](https://github.com/yuuhayashi/citygml-osm/issues/60) 取り壊された建物に重複するデータは対象外にする
  - [Fixed #56](https://github.com/yuuhayashi/citygml-osm/issues/56) `source=*`に`[S|s]urvey`、が含まれる場合は、`source=survey`に変換する
  - [Fixed #63](https://github.com/yuuhayashi/citygml-osm/issues/63) 既存building との「ele=*」タグの値の扱い

- 2022-01-27 [v1.4.2](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.2)
  - [Fixed #60](https://github.com/yuuhayashi/citygml-osm/issues/60) 取り壊された建物に重複するデータは対象外にする
  - [Fixed #56](https://github.com/yuuhayashi/citygml-osm/issues/56) `source=*`に`[S|s]urvey`、が含まれる場合は、`source=survey`に変換する
  - [Fixed #63](https://github.com/yuuhayashi/citygml-osm/issues/63) 既存building との「ele=*」タグの値の扱い
  - [Fixed #22](https://github.com/yuuhayashi/citygml-osm/issues/22) 既存building との「building=*」タグの値の扱い
  - [Fixed #62](https://github.com/yuuhayashi/citygml-osm/issues/62) 既存building との「building:levels=*」タグの値の扱い
  - [Fixed #61](https://github.com/yuuhayashi/citygml-osm/issues/61) 「start_date」は既存データ優先とする
  - [Fixed #64](https://github.com/yuuhayashi/citygml-osm/issues/64) 「name」は既存データ優先とする

- 2022-01-23 [v1.4.1](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.1)<br/>[Fixed #42](https://github.com/yuuhayashi/citygml-osm/issues/42) 'fixme'による手動選別<br/>[Fixed #24](https://github.com/yuuhayashi/citygml-osm/issues/24) 削除される既存POIがJOSMで確認できない<br/>[Fixed #22](https://github.com/yuuhayashi/citygml-osm/issues/22) 既存building との「building=*」タグの値の扱い
  - [v1.4.1](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.4.1)より、第三段階生成物(`*.mrg.osm`)の出力形式を変更しています。（`*.mrg.osm`をそのままOSMへアップロードできなくなりました）

- 2022-01-16 [v1.3.7](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.3.7)<br/>[Fixed #58](https://github.com/yuuhayashi/citygml-osm/issues/58) Windows 10 に対応<br/>[Fixed #22](https://github.com/yuuhayashi/citygml-osm/issues/22) 既存building との「building=*」タグの値の扱い<br/>[Fixed #21](https://github.com/yuuhayashi/citygml-osm/issues/21) 既存'relation:building'には上書きしないようにする

- 2022-01-15 [リリース v1.3.6](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.3.6)<br/>第三段階：既存データとの統合機能<br/>第二段階：既存データのダウンロード機能<br/>[Fixed #54](https://github.com/yuuhayashi/citygml-osm/issues/54) 第二段階が起動できません<br/>[Fixed #33](https://github.com/yuuhayashi/citygml-osm/issues/33) v1.3.0 第2段階の変換でjavaのエラーが発生<br/>[Fixed #53](https://github.com/yuuhayashi/citygml-osm/issues/53) 既存データのダウンロード<br/>[Fixed #40](https://github.com/yuuhayashi/citygml-osm/issues/40) バリデーション警告「重なった建物」が発生する

- 2021-12-30 [リリース v1.3.5](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.3.5)<br/>[Issue #51](https://github.com/yuuhayashi/citygml-osm/issues/51) マルチポリゴン建物への name タグ付与<br/>[Issue #49](https://github.com/yuuhayashi/citygml-osm/issues/49) Multipolygonリレーションに対するheightの値

- 2021-11-28 リリース v1.3.4 / [citygml-osm v1.3.4](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.3.4)<br/>[Issue #43](https://github.com/yuuhayashi/citygml-osm/issues/43) `building:name`タグを`name`タグに変更する<br/>[Issue #44](https://github.com/yuuhayashi/citygml-osm/issues/44) オブジェクトへのsourceタグ付与を削除したい<br/>[Issue #45](https://github.com/yuuhayashi/citygml-osm/issues/45) オブジェクトへの建物IDの格納について<br/>[Issue #46](https://github.com/yuuhayashi/citygml-osm/issues/46) 住所コードデータの扱いについて<br/>[Issue #48](https://github.com/yuuhayashi/citygml-osm/issues/48) conversion.jsonを"MULTI_PLATEAU"に合わせる

- 2021-07-29 リリース v1.3.1 / [citygml-osm v1.3.1](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.3.1)<br/>第一段階を完成

- 2021-05-29 リリース v1.3.0 / [citygml-osm v1.3.0](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.3.0)<br/>複合ビルの場合の「用途」の扱いについて<br/>PostGISの利用を廃止<br/>GISライブラリに`GeoTools v25.1`を採用

- 2021-05-29 リリース v1.2.10 / [citygml-osm v1.2.10](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.2.10)<br/>[Issue #30](https://github.com/yuuhayashi/citygml-osm/issues/30) 「建築物:建築年」「地上階」「地下階」に対応。

- 2021-05-23 リリース v1.2.9 / [citygml-osm v1.2.9](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.2.9)<br/>[Issue #26](https://github.com/yuuhayashi/citygml-osm/issues/26) 「建築物:用途」に対応。「建築物:計測高」に対応。

- 2021-05-16 リリース v1.2.8 / [citygml-osm v1.2.8](https://github.com/yuuhayashi/citygml-osm/releases/tag/v1.2.8)<br/>[Issue #18](https://github.com/yuuhayashi/citygml-osm/issues/18) 既存POIとのマージ機能を強化

- 2021-05-08 リリース v1.2.7 / [citygml-osm v1.2.7](https://github.com/yuuhayashi/citygml-osm/releases/download/v1.2.7/citygml-osm-1.2.7-jar-with-dependencies.jar)<br/>[Issue #13](https://github.com/yuuhayashi/citygml-osm/issues/13) ／ 「箱根町」の `bldg:lod0FootPrint`(床形状)に対応<br/>[Issue #13](https://github.com/yuuhayashi/citygml-osm/issues/13) `bldg:lod0RoofEdge`が存在する場合は`bldg:lod0RoofEdge`を建物形状とする<br/>[Issue #16](https://github.com/yuuhayashi/citygml-osm/issues/16) / `bldg:lod0FootPrint`を建物形状とした場合には`bldg:measuredHeight`を`osm:{building:height}`にする<br/>[Issue #16](https://github.com/yuuhayashi/citygml-osm/issues/16) `bldg:lod0FootPrint`を建物形状とした場合には`gml:posList`の高度を`osm:{building:ele}`にする

- 2021-05-08 リリース v1.2.6 / [citygml-osm v1.2.6](https://github.com/yuuhayashi/citygml-osm/releases/download/v1.2.6/citygml-osm-1.2.6-jar-with-dependencies.jar)<br/>[Issue #12](https://github.com/yuuhayashi/citygml-osm/issues/12) 単独の建物でも"building:part"<br/>マルチスレッド対策： 複合ビルディングなどで"building:part"が統合されたり、されなかったりする問題を解決しました。

- 2021-05-07 リリース v1.2.5 / [citygml-osm v1.2.5]<br/>[Issue #12](https://github.com/yuuhayashi/citygml-osm/issues/12) 単独の建物でもbuilding:part

- 2021-05-05 リリース v1.2.4 / [citygml-osm v1.2.4]<br/>[Issue #10](https://github.com/yuuhayashi/citygml-osm/issues/10) 「箱根町」のデータファイル名に対応した。

- 2021-05-05 リリース v1.2.3 / [citygml-osm v1.2.3]<br/>第一段階（OSMへの変換）／複数の建物が接触している場合の変換に対応した。

- 2021-04-18 リリース v1.2.2 / [citygml-osm v1.2.2]<br/>既存データとの重複をチェックして、既存データと重複する場合には既存データを修復する。

- 2021-04-11 リリース v0.2.0 [fixed #7](https://github.com/yuuhayashi/citygml-osm/issues/7) [citygml-osm v0.2.0]<br/>JOSMと同じ"Java8"で実行可能

- 2021-04-10 リリース v0.1.1 [citygml-osm v0.1.1]
- 2021-04-10<br/> "source='MLIT_PLATEAU'"<br/>"source:name='http://www.opengis.net/def/crs/EPSG/0/6697'"
- 2021-04-10<br/> [fixed #3](https://github.com/yuuhayashi/citygml-osm/issues/3) 自治体コード「全国地方公共団体コード」を"addr:ref"としてタグ付け 
- 2021-04-10<br/> [fixed #7](https://github.com/yuuhayashi/citygml-osm/issues/7) 'relasion'メンバーのタグを"building=yes"に修正<br/>"outline"-> "building" には "height"をつけない
- 2021-04-10<br/> [fixed #5](https://github.com/yuuhayashi/citygml-osm/issues/5) 「bouns」を復活
- 2021-04-10<br/> [fixed #4](https://github.com/yuuhayashi/citygml-osm/issues/4) ロール「outlineがありません（警告）」を解決
- 2021-04-08<br/> [fixed #1](https://github.com/yuuhayashi/citygml-osm/issues/1) 接触した建物はリレーション building:part=yes にまとめる、単独の建物は buildhing=yes にする
- 2021-04-05<br/> [fixed #2](https://github.com/yuuhayashi/citygml-osm/issues/2) Issue#2を解決
- 2021-04-04<br/> リリース: 'citygml-osm v0.0.4'

