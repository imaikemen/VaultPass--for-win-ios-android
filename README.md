# VaultPass

> **跨三端（Windows / Android / iOS）纯单机离线密码管理器 · 免费非盈利闭源发布**  
> 本仓库仅用于发布官方三端成品安装包、版本说明与用户反馈（Issues），不含软件源代码。

---

## 下载最新安装包

请前往右侧或下方 [**Releases 页面**](https://github.com/imaikemen/VaultPass--for-win-ios-android/releases/latest) 下载最新版本：

| 平台 | 安装包 | 系统要求 | 安装方式 |
| :--- | :--- | :--- | :--- |
| **Windows（安装版）** | `VaultPass-vX.Y.Z-Windows-Setup.exe` | Windows 10 / 11 (64 位) | 双击安装，无需管理员权限；后续版本可直接覆盖安装保留原密码库 |
| **Windows（便携版）** | `VaultPass-vX.Y.Z-Windows-x64-Portable.zip` | Windows 10 / 11 (64 位) | 解压后运行 `vault_pass.exe` |
| **Android** | `VaultPass-vX.Y.Z-Android.apk` | Android 7.0+ (API 24+) | 直接安装 APK；使用固定正式签名，后续版本可直接覆盖升级保留数据 |
| **iOS（无签名 IPA）** | `VaultPass-vX.Y.Z-iOS-Unsigned.ipa` | iOS 13.0+ (ARM64) | 通过 **Sideloadly** 或 **SideStore** 使用个人免费 Apple ID 自签安装 |
| **完整性校验** | `SHA256SUMS.txt` | 全平台 | 下载后请核对文件 SHA-256 哈希值 |

---

## 核心功能与安全设计

### 1. 三大专属分类
* **SNS 社交账号**：记录平台名、登录账号、绑定手机/邮箱、密码（支持切换为“仅文字提示模式”）及备注。
* **银行卡**：支持发卡银行、银行卡号（默认中间脱敏展示 `6225 •••• •••• 5678`）、有效期、CVV 安全码、取款/交易密码（或提示语）、预留手机号与备注。
* **数字币交易所**：记录交易所、登录账号、登录密码提示、资金密码提示、2FA 备份提示及助记词/冷钱包存放位置提示。**内置安全警示：强烈建议仅填写自己能看懂的提示语，切勿将完整助记词明文存放在任何联网设备中。**

### 2. 三端独立安全解锁（严禁回退系统锁屏密码 / PIN）
* **Windows**：强制仅使用独立主密码解锁，与 Windows 开机密码/PIN 完全隔离；启动即应用 `SetWindowDisplayAffinity` 防截屏/录屏，复制敏感字段时禁用 `Win+V` 剪贴板历史及微软云同步。
* **Android**：`BiometricPrompt` + `AndroidKeyStore` AES-GCM 硬件密钥强制 `BIOMETRIC_STRONG`（禁止回退锁屏密码/图案，系统录入新指纹自动失效）；全局开启 `FLAG_SECURE` 禁止截屏与录屏。
* **iOS**：通过 Keychain `.biometryCurrentSet` 硬件隔离保存解密密钥，禁止 Face ID / Touch ID 失败后回退 iPhone 锁屏密码；内置安全渲染容器与录屏监听双层防截屏/录屏保护，切后台自动模糊遮罩。

### 3. 离线加密与助记词恢复
* **零联网、零云端上传**：当前 v1.x 版本为纯单机离线存储，所有条目均以 `Argon2id` + `AES-256-GCM` 全量加密为单文件 `vault.v1.enc`（头部元数据绑定为 AEAD AAD 防篡改）。
* **BIP-39 12 词助记词恢复**：建库时生成标准 12 个英文助记词并做随机抽查核对；忘记主密码时，输入纸质抄录的 12 个单词即可本地无损重设主密码。
* **防输入法剪贴板残留**：支持自定义 15/30/60 秒真实墙钟剪贴板自动清空；对于 Gboard 等自带剪贴板历史的输入法，敏感字段旁提供 **🔍「大字分色对照手输」** 模式，完全不经过剪贴板。

---

## iOS 免费自签安装简明指南（免越狱、免 99 美元开发者账号）

1. 在电脑安装官方版 iTunes 与 [Sideloadly](https://sideloadly.io/)（或无线续签工具 [SideStore](https://sidestore.io/)）。
2. 数据线连接 iPhone，将下载的 `VaultPass-vX.Y.Z-iOS-Unsigned.ipa` 拖入 Sideloadly，使用免费 Apple ID 完成签名安装。
3. 在 iPhone 上依次开启 **设置 -> 隐私与安全性 -> 开发者模式**，并在 **设置 -> 通用 -> VPN 与设备管理** 中信任你的证书。
4. 免费账号每 7 天到期前直接覆盖重签一次即可，本地加密密码库数据会完整保留。

---

## 完整性校验示例（PowerShell）

```powershell
Get-FileHash .\VaultPass-v1.0.1-Windows-Setup.exe -Algorithm SHA256
```
将输出哈希值与 Release 中附带的 `SHA256SUMS.txt` 对比一致即可放心安装。

---

## 安全提醒与免责声明

* 请务必将建库时生成的 **12 词英文助记词手写抄录在离线纸张上**妥善保管。本软件采用离线零知识加密，如同时遗忘主密码且丢失助记词，**开发者本人也无法为您找回数据**。
* 如在 Android 上使用 Gboard 等第三方输入法，建议在输入法设置中关闭“剪贴板历史”，或对银行卡/交易所密码优先使用软件内的「大字对照手输」功能。
* 本项目为免费非盈利个人作品，按“现状（AS IS）”提供，不对因设备丢失、忘记助记词、系统环境异常或人为操作造成的数据损失承担责任。

如遇到 Bug 或有功能建议（如未来的可选云同步/2FA 方案），欢迎在本仓库 [**Issues**](https://github.com/imaikemen/VaultPass--for-win-ios-android/issues) 提交反馈。
