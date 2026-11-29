# 规则数据库下载

为了节约路由器存储, 以及添加订阅的时候更丝滑, 壁虎按需加载第三方规则数据库. 这个页面提供了一些常见第三方规则数据库的下载链接. 在有需要时你可以应用到路由器里壁虎插件的「规则数据库」页面.

复制直链到「下载 → 自定义地址」，或在电脑下载文件，再到对应的数据库行点「上传文件」。待校验订阅补齐后，点「继续校验订阅」。

## MetaCubeX 数据库

| 壁虎中的文件 | 适用规则 | GitHub 直链 | jsDelivr 直链 |
| --- | --- | --- | --- |
| `GeoIP.dat` | DAT 模式下的 `GEOIP`、`SRC-GEOIP` | [geoip.dat](https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/geoip.dat) | [geoip.dat](https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geoip.dat) |
| `GeoSite.dat` | `GEOSITE` | [geosite.dat](https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/geosite.dat) | [geosite.dat](https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geosite.dat) |
| `geoip.metadb` | `geodata-mode: false` 时的 `GEOIP`、`SRC-GEOIP` | [geoip.metadb](https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/geoip.metadb) | [geoip.metadb](https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geoip.metadb) |
| `ASN.mmdb` | `IP-ASN`、`SRC-IP-ASN` | [GeoLite2-ASN.mmdb](https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/GeoLite2-ASN.mmdb) | [GeoLite2-ASN.mmdb](https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/GeoLite2-ASN.mmdb) |
| `BundleMRS.7z` | 声明 `path-in-bundle` 的远程规则集 | [BundleMRS.7z](https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/BundleMRS.7z) | [BundleMRS.7z](https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/BundleMRS.7z) |

MetaCubeX 发布页提供文件版本及 SHA256 校验值。[MetaCubeX Releases](https://github.com/MetaCubeX/meta-rules-dat/releases/latest)

## Loyalsoldier 备用来源

| 文件 | GitHub 直链 | jsDelivr 直链 |
| --- | --- | --- |
| `GeoIP.dat` | [geoip.dat](https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat) | [geoip.dat](https://cdn.jsdelivr.net/gh/Loyalsoldier/v2ray-rules-dat@release/geoip.dat) |
| `GeoSite.dat` | [geosite.dat](https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geosite.dat) | [geosite.dat](https://cdn.jsdelivr.net/gh/Loyalsoldier/v2ray-rules-dat@release/geosite.dat) |

不同来源和 Lite 版的数据条目可能不同。界面提示缺少特定条目时，优先使用订阅指定的库，或换成包含该条目的完整版。[Loyalsoldier 项目说明](https://github.com/Loyalsoldier/v2ray-rules-dat)
