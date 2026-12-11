# Runfast

Android 校园跑轨迹模拟工具。模拟 GPS 位置，在跑道轨迹上匀速绕圈，支持多路线自动选路、配速直填、历史记录与在线更新。

> 仅供个人学习 Android 定位接口使用。请遵守所在学校的体育考核规定。

---

## 目录结构

```
Runfast/
├── README.md                  本文件
├── index.html                 官网落地页（GitHub Pages 入口）
│
├── source/                    Android 工程源码
│   ├── app/
│   │   ├── src/main/java/com/runfast/app/
│   │   │   ├── MainActivity.java          权限入口，跳转主界面
│   │   │   ├── FakeGPSActivity.java       主界面：跑步/参数/更多 三页
│   │   │   ├── RunEngine.java             轨迹引擎：匀速插值、定时广播
│   │   │   ├── LocationMockService.java   位置注入（只写 GPS provider）
│   │   │   ├── FloatingService.java       悬浮窗服务
│   │   │   ├── TileMapView.java           高德瓦片地图 + 轨迹绘制
│   │   │   ├── TrackMapView.java          简化轨迹视图
│   │   │   ├── Gcj.java                   WGS-84 → GCJ-02
│   │   │   ├── HistoryStore.java          历史记录存储
│   │   │   ├── UpdateChecker.java         更新检查 + 多源下载
│   │   │   └── CrashHandler.java          崩溃日志
│   │   ├── src/main/res/                  布局、图标、字符串
│   │   └── build.gradle.kts               版本号、依赖
│   ├── gradle/
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   └── local.properties                   SDK 路径（不入库）
│
├── release/                   发布产物
│   ├── Runfast-v2.1.5.apk     当前版本
│   ├── Runfast-v2.1.4.apk     上一版
│   └── _archive/              历史版本
│
├── kml/                       轨迹文件
│   ├── tracks.kml             三路线合集（App 内置默认）
│   ├── 01-田径跑道.kml        外沿 469 m
│   ├── 01-田径跑道-内圈.kml   内圈 419 m
│   └── 02-运动场区域.kml      运动场 657 m
│
├── web/
│   └── index.html             官网源码（发布时复制到根目录）
│
├── docs/                      文档图片
│   ├── icon-1024.png          图标源图
│   ├── qr-page.png            官网二维码
│   └── qr-apk.png             APK 直链二维码
│
└── tools/                     辅助脚本
    ├── publish.ps1
    ├── serve-update.ps1
    └── update.template.json
```

---

## 构建

```powershell
cd D:\Runfast\source
.\gradlew.bat assembleDebug --no-daemon --offline
```

产物：`source\app\build\outputs\apk\debug\app-debug.apk`

发布前改 `source\app\build.gradle.kts`：

```kotlin
versionCode = 33        // 必须严格递增
versionName = "2.1.6"   // 显示用
```

---

## 关键参数

| 项 | 值 | 说明 |
|---|---|---|
| 包名 | `com.runfast.app` | 改包名需同步改 layout 里的自定义 View 全限定名 |
| minSdk | 26 | Android 8.0 |
| targetSdk | 34 | Android 14 |
| 位置 provider | **只写 GPS** | 同时写 NETWORK 会导致地图出现两个光标 |

---

## 轨迹选路规则

| 目标距离 | 路线 | 一圈 |
|---|---|---|
| < 2.2 km | 内圈 | 419 m |
| 2.2 – 4.5 km | 外沿 | 469 m |
| > 4.5 km | 运动场 | 657 m |

---

## 更新分发

`update.json` 放在仓库根，App 读取后比对 `versionCode`。

```json
{
  "versionCode": 32,
  "versionName": "2.1.5",
  "url": "主下载源",
  "urls": ["源1", "源2", "源3", "源4"],
  "changelog": "更新说明"
}
```

App 会依次尝试 `urls` 里的地址，第一个成功的就用。

---

## 官网

`web/index.html` 是源码，发布时复制到仓库根目录 `index.html`，由 GitHub Pages 提供服务。

访问：https://huerz.github.io/runfast-personal/

---

## 版本历史

| 版本 | 说明 |
|---|---|
| v2.1.5 | 更新红点、启动静默查版本 |
| v2.1.4 | 修复地图双光标（只写 GPS provider） |
| v2.1.3 | 二维码改直链 |
| v2.1.1 | 下载支持 4 源自动切换 |
| v2.1.0 | 版本号重置基准；配速直填 |

## NFC 读卡器（独立小工具）

15 KB 的极简 NFC 读卡器，纯系统 API，零第三方依赖。

| 项 | 值 |
|---|---|
| 包名 | `com.rf.nfc` |
| 大小 | 15 KB |
| minSdk | 21 |
| 下载 | [NFC-Reader-v1.1.apk](https://github.com/huerz/runfast-personal/raw/main/tools/NFC-Reader-v1.1.apk) |

碰卡显示：UID、协议栈、芯片型号（Ultralight type / Classic 容量）、
全部 NDEF 记录（网址 / 扩展记录含 `android.com:pkg` 包名 / MIME / 文本）。

连续读多张会追加不覆盖，支持一键复制全部。

## 源码架构

```
com.runfast.app
├── core/            数据处理
│   ├── Route        路线值对象（不可变，自带按里程取点）
│   ├── GeoMath      距离/方位角（Haversine）
│   └── KmlReader    KML 解析（多路线）
├── data/            存储
│   ├── Params       参数（配速/距离/精度）
│   └── RunLog       跑步记录
├── net/             联网
│   ├── UpdateManifest  更新清单
│   └── UpdateFetcher   多源拉取
├── service/         定位
│   └── MockEngine   双 provider 注入
├── ui/              界面
│   └── TileLoader   瓦片加载
└── nfc/             卡片
    ├── CardLauncher   跳转策略
    ├── SyntheticTag   Tag 构造
    └── HostResolver   入口解析
```
