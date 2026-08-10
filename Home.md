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
mapshaper -i <in> snap -explode -simplify 0.1 keep-shapes stats -o <out>
```

### その他
```sh
mapshaper -i <in> -simplify weighted keep-shapes interval=150m -o stats -o <out>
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

### 国土数値情報 湖沼データ W09  
- 属性テーブル
- フィールド計算機を開く  
![image](https://github.com/user-attachments/assets/d99dd9de-fa6e-4d5c-94ce-6acfa183e6da)
- 式による地物選択 -> `"area" <= 10000000`
- 選択地物を削除
- (Optional) フィールド削除 -> 全フィールドを削除
- 保存
