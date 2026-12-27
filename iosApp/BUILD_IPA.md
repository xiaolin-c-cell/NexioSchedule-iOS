# Nexio 课程表 iOS 端：拿到真 IPA 并安装到 iPhone

## 先说结论

- 仓库里 **iOS 端源码是完整的**（Xcode 宿主 + Compose Multiplatform 共享 framework + 小组件 + 通知 / 实时活动），但官方 Releases **只发 Android APK**，没有 iOS 安装包。
- `.ipa` 必须由 **macOS + Xcode** 编译并签名，Windows 本机无法产出可安装的 iOS 包（这是 Apple 的工具链与签名限制，不是配置问题）。
- 最省事的办法：**用 GitHub Actions 的免费 macOS 云主机编译出未签名 IPA → 在 Windows 上用 Sideloadly 以你自己的 Apple ID 重签安装**。全程不需要 Mac，也不需要付费开发者账号。

## 设备要求

| 项目 | 要求 |
| --- | --- |
| iPhone / iPad | iOS **26.1 及以上**（iPhone 11 及更新机型；Config.xcconfig 的 `IPHONEOS_DEPLOYMENT_TARGET = 26.1`） |
| Windows 电脑 | 安装网页版 iTunes（不是 Microsoft Store 版）+ [Sideloadly](https://sideloadly.io) |
| Apple ID | 免费账号即可；签名有效期 7 天，Sideloadly 可自动刷新重签 |
| USB 数据线 | 首次安装需要连机信任 |

## 路线 A：GitHub Actions 云编译 + Sideloadly 侧载（推荐）

### 1. 准备你自己的仓库

1. 在 GitHub 打开 `https://github.com/HaoZai000/NexioSchedule`，点 **Fork**（或从 Release / 源码 zip 推到一个自己的新仓库）。
2. 在 Fork 的仓库里新增文件 `.github/workflows/ios-build.yml`，内容见本仓库同路径文件。
3. 进入仓库 **Settings → Actions → General**，把 Workflow permissions 设为允许运行，并确认 Actions 已启用（Fork 的 Actions 默认是关闭的，需要手动打开）。

### 2. 触发构建

1. 打开仓库的 **Actions** 标签 → 左侧选择 **Build iOS IPA (unsigned)** → 右侧点 **Run workflow**。
2. 默认直接跑即可（包含桌面小组件与实时活动）。
3. 等 10～30 分钟，跑完后在本次运行页面底部 **Artifacts** 下载 `NexioSchedule-ios-unsigned-ipa`（zip 包，解压得到 `NexioSchedule-unsigned.ipa`）。

> 若第 1 次编译成功但 Sideloadly 签名时报 **App Groups 不可用**：重新运行 workflow，勾选 `strip_widget = true`。这会移除小组件扩展与 App Group 授权（灵动岛/实时活动与小组件不可用），主课表、导入、备份、提醒全部保留。

### 3. 在 Windows 上装进 iPhone

1. iPhone 开启 **设置 → 隐私与安全性 → 开发者模式**（iOS 16+ 必需，开启后会要求重启）。
2. USB 连接 iPhone，解锁并点「信任此电脑」。
3. 打开 Sideloadly，把 `NexioSchedule-unsigned.ipa` 拖进去，填入你的 Apple ID 邮箱与密码（建议用应用专用密码或备用 Apple ID）。
4. 点 **Start**，出现 `Done` 后桌面就有「Nexio课程表」了。
5. 免费 Apple ID 签名 **7 天过期**；保持 Sideloadly 自动刷新开启，或每 7 天重签一次。重装时 IPA 与 Apple ID 保持一致即可保住课表数据。

## 路线 B：有 Mac，本机 Xcode 直接出包

1. 安装 Xcode 26.1+（含 iOS 26.1 SDK）、JDK 25、Rust（`rustup target add aarch64-apple-ios`）。
2. 打开 `iosApp/iosApp.xcodeproj`，选择 `iosApp` scheme 和你的 iPhone 作为 Destination。
3. **签名配置坑**：`Config.xcconfig` 注释说「改团队只改这里」，但 `project.pbxproj` 里 4 处硬编码了作者的 `DEVELOPMENT_TEAM = N3SWXX6Z7C`，会覆盖 xcconfig。本机构建需把这 4 处改成你自己的 Team ID，或在命令行传 `DEVELOPMENT_TEAM=你的TeamID`。
4. 在 Apple Developer 后台为 `com.haooz.iosschedule` 与 `com.haooz.iosschedule.CourseWidget` 开启 **App Groups**（`group.com.haooz.iosschedule`）与 **Live Activities**；免费个人账号不支持 App Group，勾选 Automatic Signing 会失败。
5. 命令行出包示例（签名版）：

```sh
cd NexioSchedule
xcodebuild -project iosApp/iosApp.xcodeproj -scheme iosApp \
  -configuration Release -sdk iphoneos -destination 'generic/platform=iOS' \
  -derivedDataPath build/ios-derived \
  DEVELOPMENT_TEAM=你的TeamID \
  CODE_SIGN_STYLE=Automatic \
  archive -archivePath build/NexioSchedule.xcarchive

xcodebuild -exportArchive -archivePath build/NexioSchedule.xcarchive \
  -exportOptionsPlist iosApp/ExportOptions-adhoc.plist \
  -exportPath build/export
```

## 路线 C：分发到 TestFlight（需付费 Apple Developer，$99/年）

在路线 B 的 Apple Developer 后台创建 App Store 描述文件与 App Store Connect 记录，把 `ExportOptions-adhoc.plist` 的 `method` 改为 `app-store` 后用 `xcrun altool` / `xcrun notarytool` 或 Transporter 上传；或者把证书 P12、描述文件、Team ID 作为 GitHub Actions Secrets，在云主机里完成签名导出。TestFlight 无需每周重签，适合长期使用。

## 构建链路与常见报错

| 现象 | 原因与处理 |
| --- | --- |
| `Unable to locate a Java Runtime` | Xcode 构建阶段脚本找不到 JDK；设置 `JAVA_HOME` 指向 JDK 25 |
| `Unable to resolve module dependency 'NexioShared'` | framework 软链路径不对；`iosApp/Frameworks/` 下的软链须每次构建后指向当前 SDK 的产物 |
| `undefined symbols: sqlite3_*` | `OTHER_LDFLAGS` 少了 `-lsqlite3`（Config.xcconfig 已配） |
| `No such file: libnexio_native.a` | Rust iOS target 未编译；需 `cargo build --release --target aarch64-apple-ios` |
| `App Groups 不可用` | 免费账号不提供 App Group；用 workflow 的 `strip_widget=true` 或升级付费开发者 |
| 安装后 7 天打不开 | 免费签名过期；Sideloadly 重签即可，课表数据保留 |
| 什么都不显示 / 闪退 | 确认系统 ≥ iOS 26.1；该版本依赖 iOS 26 的液态玻璃与实时活动框架 |

## 开源协议提醒

项目为 **AGPL-3.0**：自己编译安装没问题；如果把修改版 IPA 通过网络提供给他人，需同时开放对应完整源码。

## 本目录附带的自动化文件

- `.github/workflows/ios-build.yml`：GitHub Actions 云编译未签名 IPA 的完整流水线（macos-26 / JDK 25 / Rust / Xcode）。
- `iosApp/ExportOptions-adhoc.plist`：Ad-Hoc 导出配置模板（付费开发者路线使用）。
