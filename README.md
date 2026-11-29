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

## 更新清单格式（myTV）

```json
{
  "version": "1.9.17",
  "versionCode": 457,
  "downloadUrl": "https://raw.githubusercontent.com/Chanjie028/App-Releases/main/myTV_1.9.17.apk",
  "description": "版本说明"
}
```
