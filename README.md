# Runfast

自用的校园跑辅助工具（Android）。模拟 GPS 位置，在地图轨迹上匀速绕圈，可选多条路线、按目标距离自动切换。

> 仅供本人学习 Android 定位 API 使用。请遵守所在学校的体育考核规定。

## 版本

| 版本 | 说明 | 下载 |
|---|---|---|
| **v3.1.1** | 配速换算、三路线自动选路 | [下载](https://github.com/huerz/runfast-personal/releases/download/v3.1.1/Runfast-v3.1.1.apk) |
| v3.1.0 | 多轨迹合并、参数页精简、邀请好友 | [下载](https://github.com/huerz/runfast-personal/releases/download/v3.1.0/Runfast-v3.1.0.apk) |
| v2.9.3 | 最后一版旧包名 `com.langqi.fakegps` | [下载](https://github.com/huerz/runfast-personal/releases/download/v2.9.3/Runfast-v2.9.3.apk) |

## 安装

1. 下载 APK（包名 `com.runfast.app`）
2. 允许「安装未知应用」
3. 装完在开发者选项 →「选择模拟位置信息应用」里选 **Runfast**

## 使用流程

```
参数页 → 浏览选 tracks.kml（内含三条路线）
       → 填目标距离（自动选路）
跑步页 → 开始
```

| 目标距离 | 自动选用的路线 | 一圈 |
|---|---|---|
| < 2.2 km | 内圈 | 419 m |
| 2.2–4.5 km | 外沿 | 469 m |
| > 4.5 km | 运动场 | 657 m |

## 更新

App 内「更多 → 检查更新」，读取本仓库的 `update.json`。

## 仓库结构

```
.
├── README.md              本文件
├── update.json            更新清单（App 读取）
├── index.html             下载页（GitHub Pages）
├── Runfast-v3.1.1.apk     当前版本安装包
└── docs/
    ├── qr-page.png        下载页二维码
    └── qr-apk.png         APK 直链二维码
```
