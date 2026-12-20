# KOBE 回放播放器地形资源（kobe-assets-1）

KOBE 回放播放器使用的地形文件，由 GitHub Pages 发布，播放器按分段（Range）读取。每个文件的地址、字节数和 SHA-256 见播放器仓库的 `assets/manifest.json`。

## 资源文件

| 文件 | 内容 | 来源 |
| --- | --- | --- |
| `air_kamchatka.kvt.gz` | 地图 air_kamchatka 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `caucasus.kvt.gz` | 地图 caucasus 的高程和卫星底图 | 由 DCS World 游戏文件转换 |
| `air_mysterious_valley.kvt.gz` | 地图 air_mysterious_valley 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_vietnam.kvt.gz` | 地图 air_vietnam 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `spain.kvt.gz` | 地图 spain 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_afghan.kvt.gz` | 地图 air_afghan 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_smolensk.kvt.gz` | 地图 air_smolensk 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_south_eastern_city.kvt.gz` | 地图 air_south_eastern_city 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_israel.kvt.gz` | 地图 air_israel 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_falklands.kvt.gz` | 地图 air_falklands 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `avg_northern_india.kvt.gz` | 地图 avg_northern_india 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `avg_egypt_sinai.kvt.gz` | 地图 avg_egypt_sinai 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `moscow.kvt.gz` | 地图 moscow 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_southeastern_cliffs.kvt.gz` | 地图 air_southeastern_cliffs 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_pyrenees.kvt.gz` | 地图 air_pyrenees 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_skyscraper_city.kvt.gz` | 地图 air_skyscraper_city 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_denmark.kvt.gz` | 地图 air_denmark 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |
| `air_grand_canyon.kvt.gz` | 地图 air_grand_canyon 的高程和战术地图（低清） | 由 War Thunder 游戏文件转换 |

`.gz` 结尾的文件**不是 gzip 压缩文件**，内容是原始的 KVT1 地形字节，不要解压。使用 `.gz` 扩展名，是为了让 GitHub Pages 按原始字节发送，并正确响应分段（Range）请求。

## 数据来源和权利声明

- War Thunder 及其模型和地图数据归 Gaijin Entertainment 所有。
- DCS World 及其地形数据归 Eagle Dynamics SA 所有。
- ACMI 是 Tacview（Raia Software）的文件格式。
- 本项目是非官方的玩家项目，与上述公司没有关联，也没有得到它们的认可或授权。
- 权利人如要求移除相关文件，请在本仓库提交 issue。

## English summary

Terrain files of the KOBE replay viewer, served by GitHub Pages and read with HTTP range requests. The data were converted from War Thunder (Gaijin Entertainment) and DCS World (Eagle Dynamics SA) game files; all rights remain with their owners. This is an unofficial fan project, not affiliated with or endorsed by Gaijin Entertainment, Eagle Dynamics or Raia Software (Tacview). Rights holders can request removal by opening an issue. The `.gz` files hold raw KVT1 terrain bytes, not gzip data.
