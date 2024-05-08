Welcome to the eew-renderer wiki!

## Shapefile 入手先
### Natural Earth
- 1:10m Cultural Vectors Admin 0 – Countries  
https://www.naturalearthdata.com/downloads/10m-cultural-vectors/

### 気象庁
- 地震情報／都道府県等
- 地震情報／細分区域  
https://www.data.jma.go.jp/developer/gis.html

### 国土交通省
- 国土数値情報 湖沼データ W09  
https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-W09-v2_2.html

## Simplify
### Natural Earth
```sh
mapshaper -i <in> snap -simplify 0.5 stats -o <out>
```

### その他
```sh
mapshaper -i <in> snap -simplify interval=200 stats -o <out>
```


## QGISでの加工
### Natural Earth
#### 日本の削除
- 属性テーブル
- SOVEREIGNT `Japan`を選択
- 編集モード
- 選択地物を削除

#### 気象庁データとの重複の削除
- (Optional) ビュー -> ツールバー -> 高度なデジタイズツールバー
- パートを削除
- 国後島、択捉島、歯舞群島、色丹島を削除