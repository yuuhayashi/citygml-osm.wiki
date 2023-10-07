# citygml-osm

# 使い方

## Step 1 : GMLからOSMへの変換

第一段階ではPLATEAUの「3D都市モデル」の"GMLファイル"をOpenStreetMapの形式に変換した"OSMファイル"を生成します。

![startup.pu](doc/startup.png)

- (1) [GitHub-Release](https://github.com/yuuhayashi/citygml-osm/releases) から 'citygml-osm-1.3.x.zip' をダウンロードして、'任意のフォルダ'に解凍する<br/> `citygml-osm-jar-with-dependencies.jar` と `conversion.json` が解凍されます
  - [GitHub](https://github.com/yuuhayashi/citygml-osm)の右側にある「[Release](https://github.com/yuuhayashi/citygml-osm/releases)」欄から最新'Latest'版をダウンロードしてください


## Step ２ : 「task-bldg」からOSMデータをダウンロードする

![task-bldg-top](https://github.com/yuuhayashi/citygml-osm/assets/4383607/94aeb0ad-a9e7-4bc8-a028-77bd1833cda6)

- (１) [PLATEAUタスク管理サイト](http://surveyor.mydns.jp/task-bldg/) で、編集対象の地域に「編集者登録」を行ってください。
  - 「編集者登録」の手順は 「[PLATEAUタスク管理サイト HowTo](https://github.com/yuuhayashi/task-bldg/wiki/HowToUse#2-%E6%8B%85%E5%BD%93%E3%81%99%E3%82%8B%E5%9C%B0%E5%8C%BA%E3%82%92%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B)」 を参照

- (2) [PLATEAUタスク管理サイト](http://surveyor.mydns.jp/task-bldg/) から「OSM形式に変換済みの3D都市データ」をダウンロードする
  - 「ダウンロード」の手順は 「[PLATEAUタスク管理サイト HowTo](https://github.com/yuuhayashi/task-bldg/wiki/HowToUse#%EF%BC%91-plateau%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B)」 を参照

- (3) ダウンロードしたZIPファイルを'任意のフォルダ'に解凍してください。
  - このZIPを解凍すると 「OSM形式に変換済みの3D都市データ `*.osm`」が得られます。
  - このフォルダに Step1 で取得した `citygml-osm-jar-with-dependencies.jar` と `conversion.json` を配置します。
![スクリーンショット 2023-10-07 16 16 39](https://github.com/yuuhayashi/citygml-osm/assets/4383607/dff9b4f4-6536-4bff-85cb-35ca7c017ae5)

- (4) コマンドターミナルから (3)のフォルダに移動して 下記のコマンドを実行します。

```
  $ cd (解凍先フォルダ)
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar 2nd
```
![スクリーンショット 2023-10-07 16 20 18](https://github.com/yuuhayashi/citygml-osm/assets/4383607/302f254b-18bd-44fc-95c2-2c7f8fd31d00)

- 「`*.org.osm`」ファイル(OSMデータベース内の建物データ)が生成されます。

- 同様にして 下記のコマンドを実行します。

```
  $ cd (解凍先フォルダ)
  $ java -Dfile.encoding=utf-8 -jar citygml-osm-jar-with-dependencies.jar ３rd
```

- 「`*.mrg.osm`」ファイル(既存建物データとPLATEAUデータとの競合チェック済みデータ)が生成されます。


## Step 2 : 変換されたPOIの確認

- (5) JOSMを起動して、「`*.mrg.osm`」ファイルをJOSMにドロップしてください。<br/>生成されたデータを確認することができます。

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
  
## Tools : "pack"機能

- 「`*.gml`」ファイルから生成されたファイルをGMLファイル単位にまとめた「ZIPファイル(`*.zip`)」に変換する機能。「[PACKコマンド](Pack.md)」
