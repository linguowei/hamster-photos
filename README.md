# Hamster Photos

[官网 / Website](https://hamsterphotos.com) · [使用文档 / Documentation](https://hamsterphotos.com/zh/docs/introduction/overview) · [在线演示 / Live Demo](https://demo.hamsterphotos.com) · [Android APK 下载 / Releases](https://github.com/linguowei/hamster-photos/releases) · [问题反馈 / Issues](https://github.com/linguowei/hamster-photos/issues)

---

## 中文说明

欢迎来到 **Hamster Photos** 的官方公开仓库。本仓库用于：

1. **Android 官方 APK 发布与校验**：每次移动端新版本发布时，CI 会自动将签名的 Android APK 与对应的 `SHA256SUMS.txt` 发布到本仓库的 [Releases 页面](https://github.com/linguowei/hamster-photos/releases)。
2. **用户问题反馈与功能建议**：如果你在部署或使用 Hamster Photos（服务端、本地 AI、Web 端、iOS / Android 客户端或官网文档）时遇到问题或有改进建议，欢迎前往 [Issues](https://github.com/linguowei/hamster-photos/issues/new/choose) 选择对应模板提交反馈。

### 客户端下载

- **iOS（App Store）**：[前往 App Store 下载 Hamster Photos](https://apps.apple.com/app/hamster-photos/id6764470759)
- **Android APK（官方直装包）**：[前往 Releases 页面下载最新版本](https://github.com/linguowei/hamster-photos/releases)
- **服务端 Docker 部署**：请查看[快速安装部署文档](https://hamsterphotos.com/zh/docs/getting-started/quick-start)

### 校验 Android APK 完整性

下载 APK 与对应的 `*-SHA256SUMS.txt` 文件后，可在终端校验文件指纹：

```bash
sha256sum -c hamster-photos-android-<version>-SHA256SUMS.txt
```

### 反馈与支持注意事项

- 提交公开 Issue 前，请先搜索是否已有相同问题，并**务必脱敏处理**服务器公网域名/IP、账号密码、令牌、激活码、Stripe 订单号及私人照片。
- 涉及**订单、退款、发票、激活码找回或安全/隐私问题**，请勿在公开 Issue 中发布，请发送邮件至：`support@hamsterphotos.com`。

---

## English

Welcome to the official public hub for **Hamster Photos**—a self-hosted, AI-powered photo management system designed for NAS and home servers. This repository hosts:

1. **Official Android APK Releases**: Signed Android APK builds and `SHA256SUMS.txt` checksums are automatically published by CI to the [Releases page](https://github.com/linguowei/hamster-photos/releases).
2. **Community Issue Tracker**: Report bugs, request features, or ask deployment/usage questions via [Issues](https://github.com/linguowei/hamster-photos/issues/new/choose) using our bilingual issue templates.

### Downloads

- **iOS (App Store):** [Download Hamster Photos on the App Store](https://apps.apple.com/app/hamster-photos/id6764470759)
- **Android APK (Direct Install):** [Download the latest APK from Releases](https://github.com/linguowei/hamster-photos/releases)
- **Server Deployment (Docker Compose):** See the [Installation Guide](https://hamsterphotos.com/en/docs/getting-started/quick-start)

### Verify Android APK Checksums

After downloading both the APK and its matching `*-SHA256SUMS.txt`, verify integrity with:

```bash
sha256sum -c hamster-photos-android-<version>-SHA256SUMS.txt
```

### Support & Privacy Notice

- Before opening an issue, please search existing issues and **redact all sensitive data** (passwords, tokens, private server URLs, license keys, Stripe order IDs, and personal photos).
- For **billing, refunds, activation key recovery, or security/privacy inquiries**, please email `support@hamsterphotos.com` instead of posting publicly.
