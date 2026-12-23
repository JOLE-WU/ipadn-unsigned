# Fork 说明 · iPadn v2.3.5 云编译

本目录是 [mengangs/ipadn](https://github.com/mengangs/ipadn) `v2.3.5` 官方开源源码归档的副本（GPL-2.0-or-later，见 `LICENSE`），在其上做了少量适配，使 GitHub 免费托管 runner 能编译出**未签名 IPA**。

## 与原仓库的差异

- 移除原 `.github/workflows/`（原配置依赖容量紧张的 `xcode-27` arm64 托管 runner 与模拟器测试）；
- 新增 `.github/workflows/build-unsigned-ipa.yml`（`macos-26-intel` + Xcode 26.6）：
  - 安装 Go 1.26.x（编译 Mac App Store PKG 桥接 `MacPKGBridge`）
  - 安装 Rust stable + `aarch64-apple-ios` 目标（编译原生安装库 `NativeInstall`）
  - 运行 `assemble_runtime.py` / `verify_project.py` / `runtime_smoke_test.cjs` 静态校验
  - `build_unsigned_ipa.sh` 编译并打包 **标准版 + 精简版** 两个未签名 IPA，并校验
  - 上传 artifact；推送 `v*` tag 时自动创建 Release
- 仓库内全部文本文件由 CRLF 统一为 LF（原压缩包换行符导致 `bash` 报 `set: pipefail`），并加 `.gitattributes`；
- `iPadn-iOS/scripts/build_mac_pkg_bridge.sh`：在 x86_64 主机上为 `clang` 加包装脚本，过滤 `qemu/configure` 注入的 `-arch x86_64 -m64 -mcx16` 等宿主参数，统一按 `arm64-apple-ios16.0` 交叉编译；
- `iPadn-iOS/iPadn/App/ToolStore.swift`：`diagnosticsText()` 的数组字面量拆成逐行 `append`，规避 Xcode 26.6 下 Swift 类型检查超时（语义与输出不变）。

## 已发布产物

- Release：<https://github.com/JOLE-WU/ipadn-unsigned/releases/tag/v2.3.5>
- `iPadn-unsigned.ipa`（标准版）SHA-256：`542af06df70a4d1f67f5b86217639c814e174c985c8a9034be1be4ad07b49454`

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
