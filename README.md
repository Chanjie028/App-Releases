# App-Releases

各 App 的成品安装包与更新清单集中放在这个仓库（源码仓库均为私有）。**仓库按 App 分目录**，
新版本只往对应目录里放，历史版本留在 GitHub Releases 里。

## 目录结构

```
App-Releases/
├── MyTV/          myTV 1.9.51         TV 版 + 手机版（com.coocaa.iptv / com.mytv.iptv）
├── CooTV/         CooTV 0.6.13        com.coocaa.iptv
├── MusicTV/       MusicTV 5.1.39      com.carmusic.tv
├── CarMusic/      CarMusic 4.6.0      手机版 com.jie.carmusic / 车机版 com.hcn.AutoMediaPlayer
├── SmsForwarder/  短信转发器通道图标（icons/：闲鱼 · 微信 · 小红书 · 通话 · 短信）
├── URL/           链接类资源（下载直链索引、m3u 播放源、订阅地址）
├── latest.json            兼容地址：已装 myTV 轮询的旧路径，内容同 MyTV/latest.json，勿删
├── latest-mobile.json     同上（手机版）
└── README.md
```

**分类规则（以后上传自动归类）**

| 匹配 | 目录 |
| --- | --- |
| `myTV_<版本>.apk` / `myTV_<版本>_mobile.apk` / `latest*.json` | `MyTV/` |
| `CooTV-<版本>.apk` / `cootv.json` | `CooTV/` |
| `MusicTV-<版本>.apk` / `musictv.json` | `MusicTV/` |
| `CarMusic-<版本>-phone.apk` / `-hcn.apk` / `carmusic*.json` | `CarMusic/` |
| `SmsForwarder/icons/*.png` / `*.jpg`（通道图标） | `SmsForwarder/icons/` |
| `*.m3u` / `*.txt` / 其它纯链接清单 | `URL/` |

**保留策略**：每个分类目录只保留**当前版本**的安装包和清单，发新版时删掉旧包
（`git rm`），历史版本仍可从 Releases 下载回滚。分类目录外的散落文件（含 2026-11-29 之前的
`myTV_1.9.5` ~ `myTV_1.9.16` 旧包）已清理。

## MyTV

Android IPTV 直播播放软件，一套代码两个版本，功能一致：

| 版本 | 包名 | 适用设备 | 说明 |
| --- | --- | --- | --- |
| TV 版 | `com.coocaa.iptv` | 电视 / 盒子 / 投影 | 遥控器操作，可覆盖升级旧版本 |
| 手机版 | `com.mytv.iptv` | 手机 / 平板 | 竖屏触摸，可与 TV 版共存 |

- 更新清单：`MyTV/latest.json`（TV 版）、`MyTV/latest-mobile.json`（手机版）
- 安装包：`MyTV/myTV_1.9.51.apk` / `MyTV/myTV_1.9.51_Mobile.apk`（同时挂在 Releases `v1.9.51`）
- 当前版本：**1.9.51**（versionCode 491）

## CooTV

- 更新清单：`CooTV/cootv.json`
- 安装包：`CooTV/CooTV-0.6.13.apk`（同时挂在 Releases `v0.6.13`），包名 `com.coocaa.iptv`
- 设置 → 关于与按键说明 → 检测更新，可检查并下载最新版
- 当前版本：**0.6.13**（versionCode 45）

## MusicTV

电视端音乐播放器，源码仓库 `Chanjie028/MusicTV`（私有）。

- 包名：`com.carmusic.tv`，遥控器操作，七个板块：首页 / 推荐 / 分类 / 曲库 / 儿歌 / K歌 / MV
- 更新清单：`MusicTV/musictv.json`
- 安装包：`MusicTV/MusicTV-5.1.39.apk`
- 当前版本：**5.1.39**（versionCode 99）

## CarMusic

车机 / 手机音乐播放器，源码仓库 `Chanjie028/CarMusic`（私有），一套代码两个包：

| 版本 | 包名 | 适用设备 |
| --- | --- | --- |
| 手机版 | `com.jie.carmusic` | 手机 / 平板 / 普通 Android |
| 车机版 | `com.hcn.AutoMediaPlayer` | 车机原厂媒体壳（并入内置媒体进程） |

- 更新清单：`CarMusic/carmusic.json`（手机版）、`CarMusic/carmusic-hcn.json`（车机版）
- 安装包：`CarMusic/CarMusic-4.6.0-phone.apk` / `CarMusic/CarMusic-4.6.0-hcn.apk`
- 当前版本：**4.6.0**（versionCode 38）

## URL

不放安装包，只放地址：`URL/download-urls.txt` 是所有 App 的清单与直链索引，另有 m3u 播放源等。

## SmsForwarder

短信转发器（`cn.ppps.forwarder`）通道图标，统一放 `SmsForwarder/icons/`，直接按 raw 地址配到通道上：

| 文件 | 内容 | 用途 |
| --- | --- | --- |
| `idlefish.png` | 闲鱼（黄底，512×512） | 本体闲鱼通道 |
| `idlefish-cat.jpg` | 闲鱼 + 小猫（1024×1024） | 分身闲鱼通道 |
| `wechat.png` | 微信（绿底，512×512） | 微信通道 |
| `wechat-home.jpg` | 微信 + 小房子（蓝底，1600×1600） | 家庭/家庭群通道 |
| `xiaohongshu.png` | 小红书（红底，512×512） | 小红书通道 |
| `call.png` | 电话听筒（绿底，512×512） | 通话通道 |
| `sms.png` | 消息气泡（蓝底，512×512） | 短信通道 |

raw 前缀：`https://raw.githubusercontent.com/Chanjie028/App-Releases/main/SmsForwarder/icons/`

## 更新清单格式（myTV）

```json
{
  "version": "1.9.35",
  "versionCode": 475,
  "downloadUrl": "https://raw.githubusercontent.com/Chanjie028/App-Releases/main/MyTV/myTV_1.9.51.apk",
  "description": "版本说明"
}
```

其余 App 清单同结构（CooTV 为 `versionName/versionCode/apkUrl/pageUrl`）。
