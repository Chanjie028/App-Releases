# App-Releases

各 App 的成品 APK 与更新清单都集中放在这个仓库，源码仓库转为私有，不影响自动更新。

## myTV

Android IPTV 直播播放软件，一套代码两个版本，功能一致：

| 版本 | 包名 | 适用设备 | 说明 |
| --- | --- | --- | --- |
| TV 版 | `com.coocaa.iptv` | 电视 / 盒子 / 投影 | 遥控器操作，可覆盖升级旧版本 |
| 手机版 | `com.mytv.iptv` | 手机 / 平板 | 竖屏触摸，可与 TV 版共存 |

- 更新清单：`latest.json`（TV 版）、`latest-mobile.json`（手机版），两个版本各读各的，不会互相装错包
- 安装包：`myTV_<版本>.apk` / `myTV_<版本>_mobile.apk`，同时放在 GitHub Releases
- 当前版本：**1.9.17**（versionCode 457）
- 发布页：<https://github.com/Chanjie028/App-Releases/releases>

## CooTV

- 更新清单：`cootv.json`
- 安装包：`CooTV-<版本>.apk`（GitHub Releases），包名 `com.coocaa.iptv`
- 设置 → 关于与按键说明 → 检测更新，可检查并下载最新版

## MusicTV

电视端音乐播放器，源码仓库 `Chanjie028/MusicTV`（私有）。

- 包名：`com.carmusic.tv`，遥控器操作，七个板块：首页 / 推荐 / 分类 / 曲库 / 儿歌 / K歌 / MV
- 更新清单：`musictv.json`
- 安装包：`MusicTV-<版本>.apk`
- 当前版本：**5.1.39**（versionCode 99）

## CarMusic

车机 / 手机音乐播放器，源码仓库 `Chanjie028/CarMusic`（私有），一套代码两个包：

| 版本 | 包名 | 适用设备 |
| --- | --- | --- |
| 手机版 | `com.jie.carmusic` | 手机 / 平板 / 普通 Android |
| 车机版 | `com.hcn.AutoMediaPlayer` | 车机原厂媒体壳（并入内置媒体进程） |

- 更新清单：`carmusic.json`（手机版）、`carmusic-hcn.json`（车机版）
- 安装包：`CarMusic-<版本>-phone.apk` / `CarMusic-<版本>-hcn.apk`
- 当前版本：**4.6.0**（versionCode 38）

## 更新清单格式（myTV）

```json
{
  "version": "1.9.17",
  "versionCode": 457,
  "downloadUrl": "https://raw.githubusercontent.com/Chanjie028/App-Releases/main/myTV_1.9.17.apk",
  "description": "版本说明"
}
```
