# 関東大震災震災復興橋梁（東京市）

[災害復興GISデータアーカイブ](https://masumura-lab.jp/dr_gis/) のデータセットです。

- 最新版のダウンロード：[Releases](../../releases/latest)。常に `https://github.com/masumura-lab/drgis-1923-great-kanto-eq-bridge/releases/latest/download/<ファイル名>` で最新版を取得できます
- 解説ページ：https://masumura-lab.jp/dr_gis/datasets/drgis-1923-great-kanto-eq-bridge/
- 更新履歴：[CHANGELOG.md](CHANGELOG.md)

<!-- drgis:metadata:start -->
<!-- この範囲は metadata.yml から自動生成されます。直接編集せず、metadata.yml を直して `drgis.py meta` を実行してください。 -->

## データの概要

関東大震災からの復興事業で架けられた橋梁と、在来の橋梁の位置を、『帝都復興事業圖表』（東京市役所, 1930）の図から作成したポイントデータです。

原図の凡例にしたがい、施行者（復興局施行・東京市施行・在来）と構造（木橋・鉄橋・鉄筋コンクリート橋）で区分しています。

| 項目 | 内容 |
|---|---|
| 対象災害 | 関東大震災（1923年） |
| 対象地域 | 東京市 |
| 対象時期 | 1923-1930 |
| 座標系（正本・GeoPackage） | EPSG:6668（GeoJSON は EPSG:4326） |
| 版 | 1.0.0 |
| 作成者 | 佐々木里菜（東京都立大学）、松澤智佳子（東京都立大学）、益邑明伸（東京都立大学） |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| DOI | [10.5281/zenodo.25132407](https://doi.org/10.5281/zenodo.25132407) |

### ファイル

| ファイル | 内容 | ジオメトリ |
|---|---|---|
| `drgis-1923-great-kanto-eq-bridge.gpkg` のレイヤー `tokyo` / `drgis-1923-great-kanto-eq-bridge_tokyo.geojson` | 東京市 | Point |

## 元のデータ（出典資料）

- 東京市『帝都復興事業圖表』東京市役所, 1930（（公財）後藤・安田記念東京都市研究所 市政専門図書館所蔵、同館よりデータの提供を受けた）

## データ作成方法

（公財）後藤・安田記念東京都市研究所 市政専門図書館所蔵の『帝都復興事業圖表』のデータの提供を受け、佐々木里菜・松澤智佳子・益邑明伸が橋梁の図を独自にジオリファレンスし、凡例の記号ごとに橋梁の位置をポイントとしてトレースした（2022年12月〜2023年5月）。

2026年の移行時に、区分の番号（category）に施行者（builder）と構造（structure）の列を加えた。

### 精度・利用上の注意

原図のジオリファレンスとトレースによる位置誤差を含み、実際の橋の位置から100m程度ずれる場合がある。

橋の名称は収録していない。

## 属性の定義

| 列名 | 型 | 説明 |
|---|---|---|
| `category` | 整数 | 原図の凡例の区分（1〜3：復興局施行、4〜6：東京市施行、7〜9：在来。各3区分は順に木橋・鉄橋・鉄筋コンクリート橋） |
| `builder` | 文字列 | 施行者（"復興局施行" / "東京市施行" / "在来"） |
| `structure` | 文字列 | 構造（"木橋" / "鉄橋" / "鉄筋コンクリート橋"。原図の表記は「鉄筋混凝土橋」） |

## 関連情報

- 地図：[地図と振り返る関東大震災100年](https://experience.arcgis.com/experience/b200443172c240b1b14bac79fb8e386b)

## 引用

出典として「災害復興GISデータアーカイブ」と記載してください。論文等では CITATION.cff（GitHub の「Cite this repository」）または DOI を使ってください。

<!-- drgis:metadata:end -->
