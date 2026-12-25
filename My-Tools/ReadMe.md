# 工具集（Android）

本地优先、可扩展的手机工具集合。首个工具为离线身份验证器（TOTP / HOTP），并内置应用内更新。

## 下载与安装

- 安装包：[My-Tools.apk](My-Tools.apk)
- 更新信息：[update.json](update.json)
- 系统要求：Android 11 及以上
- 首次使用身份验证器前，请先在系统设置中设置锁屏（PIN、图案、密码或生物识别）

## 应用内更新

- 每次冷启动会在后台检查 `update.json`，发现新版本时弹窗提示
- 也可以在「设置 → 软件更新 → 检查更新」手动检查
- 下载完成后会校验文件大小、SHA-256、版本与签名，再交给系统安装器，由用户确认安装
- 不会静默安装，也不会自动下载未确认的更新

## 版本信息

`update.json` 字段：

| 字段 | 说明 |
|---|---|
| `versionCode` | 整数版本号，只有大于当前安装版本才会提示更新 |
| `versionName` | 展示给用户的版本名称 |
| `apkUrl` | 安装包地址；应用只信任本目录下的 APK |
| `sha256` | 签名后 APK 的 SHA-256 |
| `size` | APK 字节数 |
| `minVersionCode` | 当前版本低于此值时强制更新 |
| `force` | 是否强制更新 |
| `changelog` | 更新说明 |

请保持 APK 与 `update.json` 同步更新；不要删除或修改 `update.json` 的字段名。
