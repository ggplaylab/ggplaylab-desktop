# GGPlayLab Desktop

Official desktop launcher distribution repository for **GGPlayLab Desktop** (Windows x64) — a lightweight, security-first launcher and DirectX 12 hardware compatibility checker for community PC port builds.

[中文说明](#中文说明) · [Official Download Portal](https://ggplaylab.com/launcher) · [GTA VI Port Observatory](https://gtavi.ggplaylab.com/?lang=en)

---

## Official Download

Always download installers from the official GGPlayLab portal:

- **Windows x64 Installer**: **[https://ggplaylab.com/launcher](https://ggplaylab.com/launcher)**
- **Live Port Tracker & PC Compatibility Checker**: [https://gtavi.ggplaylab.com/can-i-run?lang=en](https://gtavi.ggplaylab.com/can-i-run?lang=en)

## Update & SHA-256 Verification

- **Signed update feed**: Updates are served from `https://updates.ggplaylab.com` and verified with **Ed25519 / Minisign** signatures before installation.
- **Mandatory SHA-256 checks**: Every installer and downloaded package is verified against its published SHA-256 checksum; mismatched or withdrawn builds are blocked automatically.
- **Zero unverified execution**: GGPlayLab Desktop does not silently run unreviewed scripts or unverified DLLs.

Before running a manually downloaded installer, verify its checksum on Windows PowerShell:

```powershell
Get-FileHash .\<installer-file>.exe -Algorithm SHA256
```

Compare the output hash against the official SHA-256 checksum listed on [ggplaylab.com/launcher](https://ggplaylab.com/launcher) or the corresponding release checksum file.

## Disclaimer

- GGPlayLab Desktop contains **no copyrighted game files**, builds, or assets.
- GGPlayLab is an independent community tool and observatory with **no affiliation, endorsement, or partnership with Rockstar Games or Take-Two Interactive**.
- Optional telemetry and playtest reports are sent only after explicit user opt-in and preview.

## Issues & Support

- **Bug reports & feature requests**: [https://github.com/ggplaylab/ggplaylab-desktop/issues](https://github.com/ggplaylab/ggplaylab-desktop/issues)
- **Email support**: [support@ggplaylab.com](mailto:support@ggplaylab.com)

---

## 中文说明

**GGPlayLab Desktop** 是面向 Windows x64 的官方轻量级安全桌面启动器与 DirectX 12 硬件体检工具。

- **官方下载入口**：**[https://ggplaylab.com/launcher](https://ggplaylab.com/launcher?lang=zh)**（实时进度榜与配置检测：[gtavi.ggplaylab.com](https://gtavi.ggplaylab.com/?lang=zh)）
- **更新与 SHA-256 校验**：客户端更新源为 `https://updates.ggplaylab.com`，所有更新均经过 **Ed25519 / Minisign** 签名强校验；所有安装包与下载文件均执行 **SHA-256** 校验并在发现坏包时自动阻断；不暗中执行任何未审核脚本或未校验 DLL。
- **合规声明**：本客户端与仓库**不包含任何受版权保护的游戏文件**；GGPlayLab 为独立社区工具与观测站，与 **Rockstar Games、Take-Two Interactive 无任何隶属、授权或合作关系**。
- **问题反馈与支持**：请前往 [GitHub Issues](https://github.com/ggplaylab/ggplaylab-desktop/issues) 提交反馈，或发送邮件至 [support@ggplaylab.com](mailto:support@ggplaylab.com)。
