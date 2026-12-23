# Fork 说明 · iPadn v2.3.5 云编译

本目录是 [mengangs/ipadn](https://github.com/mengangs/ipadn) `v2.3.5` 官方开源源码归档的未修改副本（GPL-2.0-or-later，见 `LICENSE`），仅调整了 CI 配置以便在普通 GitHub 托管 `macos-latest` runner 上编译出**未签名 IPA**。

## 与原仓库的差异

- 移除原 `.github/workflows/`（原配置使用自定义 `xcode-27` runner 与模拟器测试）；
- 新增 `.github/workflows/build-unsigned-ipa.yml`：
  - 安装 Go 1.26.x（编译 Mac App Store PKG 桥接 `MacPKGBridge`）
  - 安装 Rust stable + `aarch64-apple-ios` 目标（编译原生安装库 `NativeInstall`）
  - 自动选择最新的 Xcode 26/27
  - 运行 `assemble_runtime.py` / `verify_project.py` / `runtime_smoke_test.cjs` 静态校验
  - `build_unsigned_ipa.sh` 编译并打包 **标准版 + 精简版** 两个未签名 IPA，并校验
  - 上传 artifact；推送 `v*` tag 时自动创建 Release
- 应用源码、资源、脚本均未改动。

## 产物

| 文件 | 说明 |
| --- | --- |
| `build/iPadn-unsigned.ipa` | 标准版（含实时活动/灵动岛与小组件） |
| `build/iPadn-lite-unsigned.ipa` | 精简版（只需 1 个 App ID，无实时活动与小组件） |
| `build/iPadn-unsigned.ipa.sha256` | 校验值 |

未签名 IPA 需要自行签名后安装（SideStore / AltStore / Feather / ESign 等），免费 Apple ID 签名 7 天有效。

## 使用提示与风险（请先阅读）

- iPadn 需要**登录 Apple ID 与双重验证**，属于第三方非官方客户端；请只用备用账号，主账号有风控甚至被锁风险。
- 仅用于下载**你本人账号已拥有/已获取**的应用、合法备份与个人研究；请勿用于盗版或绕过内购。
- 官方唯一渠道：GitHub `mengangs/ipadn`（停 v2.3.5）、爱发电 `afdian.com/a/mengangs`、Telegram `@ipadn_official` / `@ipadn_bot`。`ipadn.cn` 是仿冒站。
- 本仓库只是编译搬运官方公开源码，与作者无关；GPL-2.0-or-later 许可沿用。
