巨魔多开系统通知开关修复

使用方法：TrollFools 注入对应应用即可

通知开关出现后，可以在 iOS「设置 → 通知」里核对目标应用是否允许显示通知。**开关出现不等于消息已送达。**

[Apple 的通知文档](https://developer.apple.com/documentation/uikit/uiapplication/registerforremotenotifications%28%29)将显示通知的系统授权与接收 APNs 的注册分开说明。通知开关不会替应用完成 APNs 注册，也不会维持应用自身的网络连接；本项目不保证后台或进程退出后的消息送达。

如需区分这两类问题，先用一条消息验证前台能正常收件，再用同一账号和设备单独测试锁屏或后台。没有收到消息时，不能单凭开关判断问题出在系统授权、应用连接还是远程推送。

本仓库提供预编译的 `NotificationFix.dylib`，不包含构建源码。文件为 arm64 / arm64e 通用 Mach-O，SHA-256 为 `e11de18af19b2d807173c1c490324640f1ba7dc58f4a38b65a4617677ef0ac68`。这些信息可用于核对文件，不代表已验证设备兼容性。
