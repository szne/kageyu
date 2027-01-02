# Kageyu（勘解由）

東京駅・日本橋・銀座周辺の、車線単位の道路図面です。車線の幅、区画線、道路標示、交差点内での車線のつながりを、[ASAM OpenDRIVE](https://www.asam.net/standards/detail/opendrive/) 1.9（`.xodr`）で収録しています。

*Lane-level road maps of central Tokyo in ASAM OpenDRIVE 1.9, licensed under ODbL 1.0. Experimental: some values are inferred. Provided as is, without warranty or liability for any damages arising from its use.*

![図面から描いた交差点](images/intersection.jpg)

図面から描いた交差点です。車と信号はシミュレーションで、配布データには含まれません。

## ダウンロード

**[最新版をダウンロード（ZIP・7.0 MB）](https://github.com/szne/kageyu/releases/latest/download/tokyo.zip)**

中身は `tokyo.xodr` と、出典を記した `README.txt` です。過去の版は [Releases](https://github.com/szne/kageyu/releases) にあります。

**[車線ラインをダウンロード（GeoJSON・10.4 MB・試験版）](https://github.com/szne/kageyu/releases/latest/download/tokyo-lanes.geojson)**

車線ごとの中心の線とつながりです。ZIP には含まれません。[読み方](#車線ラインgeojson試験版)

| | |
|---|---|
| 版 | 0.2.9 (method 27) ベータ版 |
| 出力した日 | 2027-01-02 |
| 範囲 | 東経139.757〜139.782度、北緯35.668〜35.690度 |
| 件数 | `road` 8,900、`junction` 1,315、`laneLink` 6,040 |
| 通行 | 左側通行（`rule="LHT"`） |

## 使う前に

- **データの使用によって生じた損害について、責任を負いません。** 車線数、進行方向、車線のつながりには推定が含まれます。分析に使う交差点は、現地の状況と照らし合わせてください。
- 値の根拠は、各要素の `userData` で確かめられます。

| `code` | 意味 |
|---|---|
| `kageyu:source` | 値の出どころ。`osm`（OpenStreetMap）、`aerial_auto`（航空写真から自動で検出）、`inferred`（規則による補い）、`manual`（人の入力） |
| `kageyu:confidence` | 確からしさ（0〜1） |
| `kageyu:review` | 人による確認の状態。この版はすべて `unreviewed`（未確認） |
| `kageyu:note` | 根拠の説明 |
| `kageyu:hyoshikirei` | 「道路標識、区画線及び道路標示に関する命令」の番号 |

## 読み方

`.xodr` は XML です。道路の形と車線は `road` に、交差点内の車線のつながりは `junction` の `laneLink` に入っています。座標系は `header` の `geoReference` に記しています。

```python
import xml.etree.ElementTree as ET

root = ET.parse("tokyo.xodr").getroot()
roads = {road.get("id"): road for road in root.iter("road")}

# 交差点で、どの道のどの車線から入り、接続路のどの車線へ進めるか
for junction in root.iter("junction"):
    for connection in junction.iter("connection"):
        road = roads.get(connection.get("incomingRoad"))
        for link in connection.iter("laneLink"):
            print(junction.get("id"), road.get("name") if road is not None else None,
                  link.get("from"), "->", link.get("to"))
```

## 車線ライン（GeoJSON・試験版）

`tokyo-lanes.geojson` は、同じ版の図面から作った、車線ごとの中心の線です。線は12,377本で、点の順は車が進む向きです。どの線にも両端の点の番号 `from` と `to` があり、同じ番号の点で線がつながります。

| 属性 | 意味 |
|---|---|
| `type` | `lane`（道の上）、`connector`（交差点の中）、`access`（道の途中からの出入り） |
| `lane` | 車線の番号。`225+2` は、道225の＋の向きで、中央側から2本目 |
| `left`、`right` | 同じ向きの隣の車線。車線変更ができるかどうかは表しません |
| `turn`、`source` | 進む向きと、つながりの元（`manual` 人の入力、`arrow` 写真の矢印、`assumed` 仮） |
| `from_state`、`to_state` | 端の様子。`connected`（つながる）、`lane_change`（途中で増減し、隣の車線から出入り）、`lane_only`（この車線だけつながりがない）、`map_edge`（範囲の端）、`gap`（途切れの疑い）、`dead_end`（行き止まり） |
| `road`、`xodr_from`、`xodr_to` | `.xodr` の道の番号と、線の入口・出口での車線番号 |

- 座標は経度、緯度、標高（東京湾平均海面から、m）です。
- つながる道どうしでも、線の端が最大2mほどずれる所があります。
- 車線の番号は、版によって変わることがあります。

```python
import json
from collections import defaultdict

lines = [f["properties"] for f in json.load(open("tokyo-lanes.geojson", encoding="utf-8"))["features"]]
start = defaultdict(list)
for p in lines:
    start[p["from"]].append(p["id"])
following = {p["id"]: start[p["to"]] for p in lines}  # その線の次に進める線
```

## ライセンスと出典

図面と車線ラインは [Open Database License 1.0（ODbL）](LICENSE)で提供します。利用するときは、次の出典を見える場所に入れてください。

> 道路データ：Kageyu Map「東京駅・日本橋・銀座周辺」（0.2.9版）
> © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)、Kageyu ｜ [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

次の資料を加工して作成しました。

| 資料 | 用途 |
|---|---|
| [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | 道路のつながり、一方通行、車線数 |
| [国土地理院「地理院タイル」](https://maps.gsi.go.jp/development/ichiran.html) | 航空写真に写る白線や矢印の読み取り、一部の通路の高さ |
| [国土交通省 Project PLATEAU](https://www.mlit.go.jp/plateau/open-data/) | 車道の幅や中央分離帯、交差点の形状 |
| [日本道路交通情報センター「交通規制情報」](https://www.jartic.or.jp/service/opendata/) | 車線ごとの進行方向や進路変更の規制 |

そのまま貼れるクレジットです。

```text
道路図面：Kageyu Map 東京駅・日本橋・銀座周辺（0.2.9、2027-01-02）
© OpenStreetMap contributors, Kageyu — ODbL 1.0
https://www.openstreetmap.org/copyright
https://opendatacommons.org/licenses/odbl/1-0/
国土地理院「地理院タイル（全国最新写真（シームレス）、標高タイル（基盤地図情報数値標高モデル））」、国土交通省 Project PLATEAU（千代田区・中央区・港区、2025年度）、JARTIC「交通規制情報」を加工して作成。
```

論文では、次の BibTeX を使えます。

```bibtex
@misc{kageyutokyo0.2.9,
  author = {{Kageyu}},
  title = {{Kageyu Map} 東京駅・日本橋・銀座周辺 道路図面},
  year = {2027},
  note = {2027-01-02, tokyo-0.2.9.zip, ASAM OpenDRIVE 1.9,
          © OpenStreetMap contributors, Kageyu (ODbL 1.0)}
}
```

## 誤りの報告・お問い合わせ

[Issues](https://github.com/szne/kageyu/issues) か [hi@szn.jp](mailto:hi@szn.jp) へお寄せください。図面の誤りは、場所（緯度・経度か交差点名）と、正しい状態が分かると助かります。
