# Runfast v2 · 使用说明

> 编译于 2026-12-09 21:07，包名 `com.langqi.fakegps`，minSdk 26（Android 8+），target 34。
> 基于开源项目 dlut-FakeRun 改造，应用名改为 **Runfast**：加了高德地图悬浮窗、平滑变速、路径记忆、航向角。

---

## 一、这一版新增了什么

| 功能 | 说明 |
|---|---|
| **高德地图悬浮窗** | 悬浮窗里直接看地图 + 蓝色轨迹 + 青绿已跑段 + 白色位置点 + 蓝色朝向三角，拖动标题栏可移动 |
| **主界面地图** | 「实时轨迹」卡片也是高德地图，自动缩放到整条路线 |
| **平滑变速** | 速度不再是死板的匀速，按两条低频正弦 + 微小随机抖动起伏（幅度可调） |
| **路径记忆** | 导入过一次 KML 后，启动自动加载，不会退回内置大连路线 |
| **航向角** | 按轨迹切线每 0.3 秒算一次 bearing，写进 GPS，支持的地图箭头会跟着弯道转 |
| **后台保活** | 前台服务 + `START_STICKY` + 电池优化白名单引导 |

---

## 二、安装（手机端，5 分钟）

1. 把 `Runfast-v2.apk` 传到手机（微信/数据线都行），点开安装，允许「未知来源」
2. **设为模拟位置应用**：设置 → 系统 → 开发者选项 → **选择模拟位置信息应用** → 选 `Runfast`
   （不开开发者选项：设置 → 关于手机 → 连点「版本号」7 次）
3. **位置权限**：首次打开 App 弹授权 → 允许，并选「**精确位置**」
4. **悬浮窗权限**：设置 → 应用 → Runfast → 权限 → **悬浮窗 / 显示在其他应用上层** → 允许
5. **通知权限**：同上 → 通知 → 允许
6. **电池无限制**：设置 → 电池 → 应用耗电管理 → Runfast → **无限制 / 允许后台活动**

---

## 三、跑一次

1. 打开 App → 点「浏览」→ 选 `kml\` 里的文件（推荐 `track-1500m-dorm-west.kml`）
2. 界面灰条会显示「路径点数量 / 路径总距离」，地图上能看到整条路线
3. 参数按下表填
4. 点「**开始**」→ 点「**开启悬浮窗**」
5. 切到支付宝小程序，悬浮窗会一直在跑（可暂停/继续/停止）

| 参数 | 建议值 | 说明 |
|---|---|---|
| 速度 (m/s) | **3.00** | = 5'33"/km，落在计划要求的 3'00"–11'00" 中间 |
| 重复次数 | 1 | 单圈距离 × 次数 = 目标总距离 |
| 广播间隔 (s) | 0.3 | 越小越耗电、点越密 |
| 海拔值 (m) | 20 | 别填 0 |
| 加速度值 | **5–10** | 它其实写进 `setAccuracy()`，填 0 = 精度 0 米，一眼假 |
| **变速幅度 (%)** | **15** | 配速会在 4'50"–6'30" 自然起伏 |

---

## 四、KML 文件说明

| 文件 | 内容 | 适用 |
|---|---|---|
| `track-1500m-dorm-west.kml` | 武鸣校区西北角宿舍区，1500 m | **懒人首选**，出门不用走 |
| `track-1500m-track-west.kml` | 西操场（松园体育馆旁），1500 m | 轨迹最像真跑 |
| `track-1500m-track-east.kml` | 东操场（兰园体育馆旁），1500 m | 东区用 |
| `track-1500m-108.29_23.19.kml` | 你给的那个点（23.19,108.29），1500 m | ⚠️ 推算在围栏北界外约 700 m，仅供参考 |
| `track-3000m / 5000m / 8000m.kml` | 同中心，3/5/8 km | 想跑更远用 |
| `track-wuming-west / east.kml` | 操场版，3086 m（原始形状搬运） | 跑一圈 |
| `track-mingxiu / wuhe.kml` | 明秀 / 五合校区估算点 | 换校区用 |
| `原始-大连开发区操场-3086m.kml` | App 内置的那条 | 备份留档 |

**这些都还能自己生成**（见第五节脚本）。坐标仅供参考，用前先确认轨迹压在跑道上。

---

## 五、工具脚本（电脑上跑）

| 脚本 | 用途 | 示例 |
|---|---|---|
| `make-track.ps1` | 按目标距离生成精确 KML，支持随机 | `pwsh -File make-track.ps1 -Dist 1800 -Lat 23.18 -Lon 108.29` |
| | 随机 1.5–15 km | `pwsh -File make-track.ps1 -Random -Min 1500 -Max 15000 -Lat 23.18 -Lon 108.29` |
| `gcj2wgs.ps1` | 高德坐标(GCJ-02) → GPS坐标(WGS-84) | `pwsh -File gcj2wgs.ps1 -Lng 108.29 -Lat 23.19` |
| `kml-relocate.ps1` | 把任意 KML 平移到新中心，保持地面米数 | `pwsh -File kml-relocate.ps1 -Lat 23.18 -Lon 108.29 -Out D:\Cache\t.kml` |
| `dlut-FakeRun-build.ps1` | 一键装 SDK 并重编 APK | `pwsh -File dlut-FakeRun-build.ps1`（可不带 `-Proxy`，直连即可） |

> `make-track.ps1` 实测误差 0 m（1500/3000/5000/15000 全部精确）。

---

## 六、常见问题

| 现象 | 原因 / 处理 |
|---|---|
| 悬浮窗不出现在别的 App 上 | 没给「显示在其他应用上层」权限 |
| 地图是灰块 | 瓦片在下载（1–2 秒）；完全没网就一直是灰底但轨迹仍会画 |
| 数字不动 | 开发者选项里没选中 `Runfast`；日志 tag `langqi_log` |
| 高德 App 里箭头不转 | 高德首页多用手机罗盘；切「步行导航」才用 GPS 航向 |
| 重启后又跑大连 | 没导入过 KML；导入一次后会记住（`last.kml`） |
| 锁屏后停 | 电池优化白名单没加，或系统「应用启动管理」限制了自启动 |
| 导入 KML 时找不到文件 | 用系统「文件」App 打开，部分选择器按 MIME 过滤 |

---

## 七、已知限制（务必知道）

1. **步频是 0**：这套方案只改 GPS，手机加速度计没有数据，带步频校验的系统会判「步数未达标」。
2. **跑中人脸核验**：你学校的计划要求 0.5–0.8 km 之间再认证一次，必须本人在场。
3. **NFC 触碰**：小程序需要先碰线圈才能进入打卡页，软件层伪造不了（无 root）。
4. **后台审计**：手册写明后台可枚举应用、读前后台切换、识别模拟工具；查实取消全部成绩并反馈校方老师，且不予申诉。
5. 高德瓦片是 Web 端公开地址，非官方 SDK，可能变更或限流。
6. 轨迹坐标是按卫星图和公开资料推算的，**用前务必确认落在围栏内、压在跑道上**。

---


## 九、联网实时更新

### 原理

点 App 里的「**检查更新**」→ 请求一个 `update.json` → 比对 `versionCode` → 比本机大就提示 → 下载 APK → 拉起系统安装器。不需要应用商店，也不需要开发者账号。

`update.json` 格式：

```json
{
  "versionCode": 3,
  "versionName": "2.1",
  "url": "http://192.168.1.10:8765/Runfast-v2.apk",
  "changelog": "1. 修复悬浮窗遮挡\n2. 新增跟随模式"
}
```

| 字段 | 含义 |
|---|---|
| `versionCode` | 整数，必须比手机里的大才会提示更新 |
| `versionName` | 显示用的版本号 |
| `url` | APK 的**直链**（能被手机直接下载） |
| `changelog` | 更新说明，支持 `\n` 换行 |

### 方式一：局域网（最简单，电脑上一条命令）

1. 手机和电脑连**同一个 WiFi**
2. 电脑上执行：

```powershell
pwsh -File D:\Runfast\serve-update.ps1
```

3. 脚本会自动：读 APK 版本 → 生成 `update.json` → 起 HTTP 服务 → 打印手机要填的地址，形如
   `http://192.168.1.10:8765/update.json`
4. 手机 App → 点「**检查更新**」→ 把这个地址粘进去 → 「保存并检查」
5. 以后发版：把新 APK 覆盖 `D:\Runfast\Runfast-v2.apk`，再点一次检查即可（地址会被记住，**长按按钮**可修改）

> 停止服务：在电脑终端按 `Ctrl + C`。

### 方式二：公网（GitHub + jsDelivr，一条命令）

**为什么要套一层 jsDelivr**：GitHub 的 `raw.githubusercontent.com` 和 `releases/download` 直链在国内手机上经常打不开；jsDelivr 会把仓库文件镜像到全球 CDN，国内可正常访问，而且是纯直链、免登录。

#### 一次性准备（只做一次）

1. 注册 GitHub 账号（github.com）
2. 生成 token：
   - 右上角头像 → **Settings** → 最下面 **Developer settings**
   - **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**
   - Note 随便写 `runfast`，Expiration 选 90 days，勾选 **repo**
   - 拉到底点 Generate token → 复制那串 `ghp_xxxx`（**只显示一次**）
3. 记下你的 GitHub 用户名

#### 发布（每次发新版）

```powershell
pwsh -File D:\Runfast\publish.ps1 -Token ghp_你的token -Owner 你的GitHub用户名
```

脚本会自动完成：

| 步骤 | 说明 |
|---|---|
| 1 | 读 APK 的真实 versionCode / versionName（aapt2 解析） |
| 2 | 检查仓库 `用户名/runfast`，没有就自动创建（公开） |
| 3 | 上传 `Runfast-v2.apk` |
| 4 | 生成并上传 `update.json`，`url` 已指向 jsDelivr 直链 |
| 5 | 刷新 CDN 缓存 |
| 6 | 打印要填进 App 的地址 |

输出示例：

```
版本      : v2.0 (code 2)
APK 直链  : https://cdn.jsdelivr.net/gh/yourname/runfast@main/Runfast-v2.apk
update.json: https://cdn.jsdelivr.net/gh/yourname/runfast@main/update.json
```

把 **update.json** 那条地址填进手机 App 的「检查更新」即可（长按按钮可改）。

#### 手动方式（不想配 token）

1. GitHub 新建**公开**仓库 `runfast`
2. 网页上传 `Runfast-v2.apk` 到仓库根
3. 新建文件 `update.json`，照 `update.template.json` 改两个字段：
   - `url`：`https://cdn.jsdelivr.net/gh/你的用户名/runfast@main/Runfast-v2.apk`
   - `versionCode`：要比手机里的大
4. App 里填：`https://cdn.jsdelivr.net/gh/你的用户名/runfast@main/update.json`

#### 注意

- jsDelivr **首次发布要 1–10 分钟**才生效，之后很快；改完迟迟不生效可等一会儿或用 `?v=2` 加参数绕过缓存
- 单文件上限 20 MB（当前 APK 5.4 MB，够用）
- 仓库必须**公开**
- 发新版三步：改 `build.gradle.kts` 的 `versionCode` 加 1 → 重新编译 → 再跑一次 `publish.ps1`
- Gitee / 对象存储也能用，思路一样：保证 `update.json` 是**纯 JSON 直链**、`url` 是 **APK 直链**


### 装的时候会要权限

第一次下载完会提示「允许安装未知应用」→ 去设置里给 Runfast 打开这个开关 → 回来再点一次「检查更新」。

---

## 十、图标

`mipmap-*/ic_launcher.webp`、`ic_launcher_round.webp` 已全部替换成新图标：**深蓝渐变底 + 青色跑道环 + 白色起点 + 青色方向箭头**。

源文件 `icon-1024.png` 就在本目录，想换配色/加字，基于它改完重新导出各尺寸即可。

## 八、项目源码位置

`D:\LocalGit\dlut-FakeRun`（git 仓库，改动可回滚）

| 文件 | 作用 |
|---|---|
| `RunEngine.java` | 跑步引擎：插值、计时、变速、航向、广播 |
| `FloatingService.java` | 前台服务 + 高德地图悬浮窗 |
| `TileMapView.java` | 瓦片拼接 + 轨迹绘制（GCJ-02） |
| `Gcj.java` | WGS-84 → GCJ-02 坐标转换 |
| `FakeGPSActivity.java` | 主界面逻辑、KML 记忆 |
| `LocationMockService.java` | 注入 GPS/NETWORK 测试位置 |

回滚：`git -C D:\LocalGit\dlut-FakeRun checkout -- .`（新增的 4 个 java 文件需手动删）

## 十一、线上发布信息（2026-12-09 验证通过）

| 项 | 值 |
|---|---|
| GitHub 仓库 | `huerz/runfast-personal`（公开） |
| 当前线上版本 | **v2.1**（versionCode 3） |
| **App 里填的地址** | `https://fastly.jsdelivr.net/gh/huerz/runfast-personal@main/update4.json` |
| APK 直链 | `https://gcore.jsdelivr.net/gh/huerz/runfast-personal@main/Runfast-v2.1.apk` |

### 各节点实测（2026-12-09）

| 通道 | JSON | APK 下载 |
|---|---|---|
| `fastly.jsdelivr.net` | ✅ 0.8 s | ❌ SSL 连接失败 |
| `gcore.jsdelivr.net` | ✅ 1.7 s | ✅ 可下（5.67 MB） |
| `testingcf.jsdelivr.net` | ✅ 1.2 s | 未测 |
| `raw.githubusercontent.com` | ❌ 手机解析成 `[::1]` | — |

**结论：JSON 用 fastly（快），APK 用 gcore（能下）。**

### 发版流程（已跑通）

1. 改 `app/build.gradle.kts`：`versionCode` 加 1，`versionName` 更新
2. 编译：`gradlew assembleDebug --offline`
3. APK 复制成 `D:\Runfast\Runfast-vX.Y.apk`
4. 上传 APK 到 GitHub，并生成**新的** `updateN.json`：
   - `versionCode` = 新版本
   - `url` = `https://gcore.jsdelivr.net/gh/huerz/runfast-personal@main/Runfast-vX.Y.apk`
5. App 里长按「检查更新」→ 改成新 json 的地址

> ⚠️ **每次必须换新的 json 文件名**（update5.json、update6.json…），否则 jsDelivr 会返回旧缓存，怎么刷都刷不掉。

### 版本历史

| 版本 | code | 内容 |
|---|---|---|
| **v2.1** | 3 | 界面显示版本号；检查更新全流程验证通过 |
| v2.0 | 2 | 高德地图悬浮窗、平滑变速、路径记忆、航向角、联网更新、新图标 |
| v1.0 | 1 | 原始 dlut-FakeRun + 悬浮窗 + 后台保活 |

### 安全提醒

发布用的 GitHub token 只存在本地脚本里，**不要发到群里**；怀疑泄露就去
GitHub → Settings → Developer settings → Personal access tokens → Revoke，
下次发版重新生成即可。

