# citygml-osm

# 既存POIとのオーバーラップ

## オーバーラップパターン

### pattern A-1 オーバーラップする既存WAYが存在しない場合

* 例: '13111-bldg-365'
* WAYを"action=modify"にする

### pattern A-2 オーバーラップする既存WAYが存在する場合

* 例: '13111-bldg-466'
* WAYを"action=modify"にする
* WAY.IDを既存WAYのWAY.IDに変更する
* WAY.TAGsに既存WAY.TAGsを上書きする

	* この際に、既存WAY.TAGsに"height=*"があれば WAY.TAGの値は上書きされる
	* TAG "building"のvalue は、既存WAY.TAGの値に上書き
	* "source"TAGは WAYで書き換えられる。 --> [Issue #56](https://github.com/yuuhayashi/citygml-osm/issues/56)

* WAY.TAGsに"fixme=PLATEAUデータで更新されています"を追加

### pattern A-3 オーバーラップする既存WAYが複数存在する場合

* 重なる面積が最大の既存WAYを'更新'する
* 他の重複する既存WAYは'削除'する。'fixme=PLATEAUデータで置き換えられました'


## 既存データとPLATEAUデータとの合成

既存building とのタグの値の扱い --> [Issue #22](https://github.com/yuuhayashi/citygml-osm/issues/22)

### 建物種別 `k="building"`

- `building=*` は、PLATEAUデータの値を優先する --> [Issue #22](https://github.com/yuuhayashi/citygml-osm/issues/22)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| 'building=yes' | 'building=yes' |  'building=yes'   |  |
| 'building=yes' | 'building=parking' |  'building=parking' |  |
| 'building=public' | 'building=yes' |  'building=public'   |  |
| 'building=public' | 'building=parking' |  'building=public' | 既存POIの値を書き換える |

### 建物名称 `k="name"`

- `name=*` は、既存データの値を優先する --> [Issue #22](https://github.com/yuuhayashi/citygml-osm/issues/22), [Issue #64](https://github.com/yuuhayashi/citygml-osm/issues/64)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| なし            | なし                 |  なし    |      |
|  なし            | 'name=A棟' |  'name=A棟'   |    |
| 'name=大口病院' | なし                |  'name=大口病院'    | 既存POIがにタグがない場合は補完する |
| 'name=市立栗原小学校' | 'name=新座市立栗原小学校' |  'name=新座市立栗原小学校'   |  既存データを優先する |


### 建物高さ `ele`

- `ele=*` は、PLATEAUデータの値を優先する --> [Issue #63](https://github.com/yuuhayashi/citygml-osm/issues/63)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| なし            | なし                 |  なし    |  |
|  なし            | 'ele=7.5' |  'ele=7.5'   |  |
| 'ele=8.9' | なし                |  'ele=8.9'    | 既存POIにタグがない場合は補完する |
| 'ele=8.9' | 'ele=7.5' |  'ele=8.9' | 既存POIの値を書き換える |


### 建物高さ `height`

- `height=*` は、PLATEAUデータの値を優先する --> [Issue #22](https://github.com/yuuhayashi/citygml-osm/issues/22)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| なし            | なし                 |  なし    |  |
|  なし            | 'height=7.5' |  'height=7.5'   | PLATEAUにタグがない場合は既存データのまま |
| 'height=8.9' | なし                |  'height=8.9'    | 既存POIにタグがない場合は補完する |
| 'height=8.9' | 'height=7.5' |  'height=8.9' | 既存POIの値を書き換える |

### 地上階 `building:levels`

- `building:levels=*` は、PLATEAUデータの値を優先する --> [Issue #62](https://github.com/yuuhayashi/citygml-osm/issues/62)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| なし            | なし                 |  なし    |  |
|  なし            | 'building:levels=7' |  'building:levels=7'   | PLATEAUにタグがない場合は既存データのまま |
| 'building:levels=8' | なし                |  'building:levels=8'    | 既存POIにタグがない場合は補完する |
| 'building:levels=8' | 'building:levels=7' |  'building:levels=8' | 既存POIの値を書き換える |

### 地下階 `building:levels:underground`

- `building:levels:underground=*` は、PLATEAUデータの値を優先する --> [Issue #62](https://github.com/yuuhayashi/citygml-osm/issues/62)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| なし            | なし                 |  なし    |  |
|  なし            | 'building:levels:underground=2' |  'building:levels:underground=2'   | PLATEAUにタグがない場合は既存データのまま |
| 'building:levels:underground=1' | なし                |  'building:levels:underground=1'    | 既存POIにタグがない場合は補完する |
| 'building:levels:underground=1' | 'building:levels:underground=2' |  'building:levels:underground=1' | 既存POIの値を書き換える |


### 建築年 `start_date`

- `start_date=*` は、既存データを優先する --> [Issue #61](https://github.com/yuuhayashi/citygml-osm/issues/61)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| なし            | なし                 |  なし    |      |
|  なし            | 'start_date=2021-03' |  'start_date=2021-03'   |    |
| 'start_date=2019' | なし                |  'start_date=2019'    | 既存POIがにタグがない場合は補完する |
| 'start_date=2019' | 'start_date=2021-03' |  'start_date=2021-03'   |  既存データを優先する |


### SOURCE `source=GSI/KIBAN 25000;NARO`

- `source=*`に`[S|s]urvey`、が含まれる場合は、`source=survey`に変換する --> [Issue #56](https://github.com/yuuhayashi/citygml-osm/issues/56)

| PLATEAU  | 既存         |  合成後    | 説明 |
| -------------- | ------------------- | ------------------- | -------------- |
| なし           | なし                 |  なし    |  |
|  なし          | 'source=GSI/KIBAN 25000;NARO' |  なし   | PLATEAUによって書き換えられたので、`source=GSI/KIBAN 25000;NARO` は無効になった |
| なし           | 'source=GSI/KIBAN 25000;Survey' |  'source=survey' | `survey`だけ残す |
