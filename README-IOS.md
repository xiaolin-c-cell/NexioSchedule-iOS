# Nexio 课程表 for iOS（云构建仓库）

本仓库源自上游开源项目 [HaoZai000/NexioSchedule](https://github.com/HaoZai000/NexioSchedule)（AGPL-3.0），仅用于通过 GitHub Actions 的免费 macOS runner 编译 iOS 端安装包，无需本地 macOS 设备。

## 出包步骤

1. 打开本仓库 **Actions → Build iOS IPA (unsigned) → Run workflow**。
2. 等待构建完成，在底部 **Artifacts** 下载 `NexioSchedule-ios-unsigned-ipa`。
3. 解压得到 `NexioSchedule-unsigned.ipa`，在 Windows 上用 [Sideloadly](https://sideloadly.io) 以你自己的 Apple ID 重签安装到 iPhone（免费 Apple ID 签名有效 7 天，可自动刷新）。
4. 若免费 Apple ID 签名时报 App Groups 错误，重跑 workflow 时勾选 `strip_widget=true`（会移除桌面小组件与实时活动）。

详细步骤、命令行构建与报错处理见 [`iosApp/BUILD_IPA.md`](iosApp/BUILD_IPA.md)。

## 重要说明

- 设备要求：iOS 26.1 及以上（iPhone 11 及更新机型）。
- 本仓库产出的是**未签名 IPA**，不会在云端持有或代管任何 Apple 账号凭据；签名与安装完全在你自己的电脑上完成。
- 遵循上游 **AGPL-3.0** 协议：完整源码与许可证随仓库保留；分发修改版须同样开放对应源码。
