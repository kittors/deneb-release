<p align="center">
  <strong>Deneb</strong>
</p>

<h1 align="center">Deneb Official Releases</h1>

<p align="center">
  <strong>Connect your computers, servers, and your friends' devices into one private mesh network.</strong><br>
  <strong>将你的电脑、服务器和朋友的设备连进同一个私有局域网，拖拽即用。</strong>
</p>

<p align="center">
  <a href="https://deneb.app/">Official Website / 官方网站</a> ·
  <a href="https://github.com/kittors/deneb-release/releases/latest">GitHub Releases / 发行归档</a> ·
  <a href="CHANGELOG.md">Changelog / 更新记录</a>
</p>

---

## Download / 官方下载

- **GitHub Releases / 发行归档与校验和**：[https://github.com/kittors/deneb-release/releases/latest](https://github.com/kittors/deneb-release/releases/latest)
- **Official Website / 官方网站**：[https://deneb.app/](https://deneb.app/)

### Packages / 平台安装包说明

| Platform / 平台 | Package / 安装包 | Notes / 说明 |
| --- | --- | --- |
| **macOS** (Apple Silicon) | `Deneb.dmg` / `deneb-<ver>-darwin-arm64.dmg` | Native macOS app with bundled system engine and in-app Ed25519-verified auto-updates.<br>原生 macOS 应用，内置系统引擎与 Ed25519 验签在线更新。 |
| **Windows** (x64) | `deneb-setup-<ver>-amd64.exe` | Windows installer with bundled service engine and in-app Ed25519-verified auto-updates.<br>Windows 安装程序，内置系统服务引擎与 Ed25519 验签在线更新。 |
| **Linux Desktop** (x64 / Arm64) | `deneb_<ver>_<arch>.deb` + `denebd_<ver>_<arch>.deb` | Install both packages together on Debian / Ubuntu:<br>`sudo apt install ./denebd_<ver>_amd64.deb ./deneb_<ver>_amd64.deb` |
| **Linux Server** (x64 / Arm64, headless) | `deneb-server_<ver>_<arch>.deb` | User-space engine and CLI for headless servers (`deneb login`).<br>无桌面服务器专用用户态引擎与命令行。 |

---

## Security & Integrity Verification / 完整性与签名校验

Every official release ships with a `SHA256SUMS` file and Ed25519-signed update manifests (`update-darwin-arm64.json`, `update-windows-amd64.json`).

每次正式发版均附带 `SHA256SUMS` 校验清单以及 Ed25519 签名的更新清单。下载安装包后，可通过以下命令核对文件完整性：

```sh
# macOS
shasum -a 256 -c SHA256SUMS --ignore-missing

# Linux
sha256sum -c SHA256SUMS --ignore-missing
```

---

## About This Repository / 关于本仓库

This repository hosts official Deneb binary releases, release checksums, and multilingual changelogs.  
本仓库用于托管 Deneb 官方跨平台发行安装包、校验清单与多语言更新记录。

For full release history in English, Simplified Chinese, and Japanese, see [CHANGELOG.md](CHANGELOG.md).  
完整的中文、English、日本語版本更新记录请查阅 [CHANGELOG.md](CHANGELOG.md)。
