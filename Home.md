# 保育園充足度マップの例
東京都世田谷区の作図例です。赤いところほど保育園が不足しています。

![世田谷区保育園充足度マップの出力例](https://github.com/l-plantarum/daycare-distribution/blob/master/%E4%B8%96%E7%94%B0%E8%B0%B7%E5%85%A8%E4%BD%93.png)

# 保育園充足度マップ作成手順

ざっくり手順を説明すると、以下の通りです。

1. 前回の国勢調査での市区町村の町丁字ごとの年齢層別人数と地図データをダウンロード

1. 自治体サイトから保育園情報が載っているページを見つけて、Excelにコピペして所定の形式に成型後、住所を緯度経度に変換する

1. 1.と2.でできたファイルを[保育園充足度計算マクロ](https://github.com/l-plantarum/daycare-distribution/blob/master/hoikujuyou.xlsm)で保育園充足度のExcelファイルに変換

1. 地図データと保育園充足度のExcelファイルからマップを作成

1. 保育園の位置をマップに追加

詳細は、[保育園充足度マップの作成方法](https://github.com/l-plantarum/daycare-distribution/blob/master/how_to_use_qgis.pdf)を参照してください。

# 本手順で使用するサイトのリンク集

* オープンソースの地理情報システムQGISのサイト[QGIS](http://qgis.org/ja/site/)
* 市区町村の町丁字ごとの年齢層別人数と地図データのダウンロード
[政府統計の総合窓口](http://www.e-stat.go.jp/SG1/estat/eStatTopPortal.do)
* 住所から緯度経度への変換[CSVアドレスマッチングサービス](http://newspat.csis.u-tokyo.ac.jp/geocode-cgi/geocode.cgi?action=start)
* CSVアドレスマッチングサービスで変換できなかった住所の補完[Googleマップ](https://www.google.co.jp/maps/)
