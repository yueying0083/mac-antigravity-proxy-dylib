# AntigravityX for macOS

<p align="center">
  <img src="icon.png" width="160" alt="AntigravityX icon">
</p>

为 macOS 版 Antigravity 提供免 TUN 的本机代理注入，并在 runtime 副本中合成中文汉化和上下文查看器。

项目参考 Windows 项目 [yuaotian/antigravity-proxy](https://github.com/yuaotian/antigravity-proxy) 的注入思路，但 macOS 版使用 `DYLD_INSERT_LIBRARIES` 注入本地 dylib，不修改 Google 原版应用。

[下载最新 Release](https://github.com/yueying0083/mac-antigravity-proxy-dylib/releases/latest) · [反馈问题](https://github.com/yueying0083/mac-antigravity-proxy-dylib/issues)

## 三个 App 的区别

| App | 位置 | 用途 |
| --- | --- | --- |
| 原版 Antigravity | `/Applications/Antigravity.app` | Google 官方应用，本工具不会修改 |
| Builder | `/Applications/Antigravity-Proxy.app` | 配置代理、生成 runtime、合成汉化和上下文查看器 |
| 注入产物 | `~/Library/Application Support/Antigravity Proxy/Runtime/AntigravityX.app` | 日常运行的代理版 Antigravity |

Builder 和注入产物使用不同名称，避免在 Finder、Launchpad 和 Dock 中混淆。

## 功能

- 不使用 TUN，只让 Antigravity 的 runtime 副本走本机代理端口。
- 支持 SOCKS5、HTTP mixed port，以及独立 SOCKS5 端口。
- 通过 FakeIP 和 SOCKS5 domain CONNECT 保留原始域名。
- 为不走 libc hook 的 Go/Node 子进程设置代理环境变量。
- 自动匹配并下载当前 Antigravity 客户端版本对应的中文汉化包。
- 在汉化后的 `app.asar` 中注入上下文查看器。
- 校验下载资产和 SHA-256，版本不匹配时安全停止。
- 重新生成 runtime 时自动清理旧的 `Antigravity-Proxy.app` runtime。

## 系统要求

- Apple Silicon Mac（arm64）。
- macOS 13.0 或更高版本。
- 原版 Antigravity 安装在 `/Applications/Antigravity.app`。
- 本机代理软件开放可用端口。Clash Verge 的默认 mixed port 通常是 `7890`。
- 构建需要 Xcode Command Line Tools；普通用户只使用 Release 时不需要自行构建。

## 快速开始

### 1. 准备原版 Antigravity

先安装并至少启动一次官方 Antigravity，确认本机存在：

```text
/Applications/Antigravity.app
```

### 2. 下载 Builder

从 [Releases](https://github.com/yueying0083/mac-antigravity-proxy-dylib/releases/latest) 下载 DMG 或 ZIP，得到：

```text
Antigravity-Proxy.app
```

Release 中的 Builder 是 ad-hoc 签名。如果首次打开被系统拦截，请在 Finder 中右键 App，选择“打开”。

### 3. 配置代理

启动 Clash、Mihomo、Surge、V2Ray 或其他代理客户端后，填写：

| 字段 | Clash mixed port 示例 | 独立 SOCKS5 示例 |
| --- | --- | --- |
| Host | `127.0.0.1` | `127.0.0.1` |
| SOCKS5 端口 | `7890` | `7891` |
| 环境变量协议 | `http` | `socks5` |
| 环境变量端口 | `7890` | `7891` |

说明：

- “SOCKS5 端口”供注入 dylib 使用，必须是 SOCKS5 协议。
- “环境变量协议/端口”供 Node、Go 等子进程使用。
- Clash 的 mixed port 同时支持 HTTP 和 SOCKS5，因此 mixed port 通常配置为 HTTP 环境变量。
- Host 建议使用数字 IP，例如 `127.0.0.1`。

### 4. 生成并启动 AntigravityX

点击“保存并启动”后，Builder 会：

1. 检查代理端口。
2. 复制原版 Antigravity 到用户目录。
3. 下载并检查当前版本对应的汉化包。
4. 注入上下文查看器和代理 dylib。
5. 更新 `ElectronAsarIntegrity`。
6. 对 runtime 做 ad-hoc 重新签名。
7. 启动：

```text
~/Library/Application Support/Antigravity Proxy/Runtime/AntigravityX.app
```

原版 `/Applications/Antigravity.app` 不会被替换。

## 日常使用

首次生成成功后，可以直接从 Finder、Launchpad 或 Dock 启动 `AntigravityX.app`，不必每次先打开 Builder。

Builder 只在以下情况使用：

- 第一次生成 runtime。
- 修改代理端口或协议。
- 官方 Antigravity 更新后重新生成。
- 需要重新下载匹配版本的汉化包。
- runtime 损坏，需要重建。

不要同时运行原版 Antigravity 和 AntigravityX。两者可能共用用户数据和单实例锁。

## 启动复用

Builder 每次启动时会读取上次注入时写入的收据：

```text
~/Library/Application Support/Antigravity Proxy/Runtime/AntigravityX.injection.json
```

收据记录以下内容：

- 上次注入时的原始 Antigravity 版本；
- 原始 `app.asar` 的 MD5；
- 注入后的 `AntigravityX.app/Contents/Resources/Antigravity.app/Contents/Resources/app.asar` MD5；
- 代理配置指纹。

如果这些值都与当前状态一致，Builder 不再复制、下载和重新签名，而是直接启动已有的 AntigravityX。以下任一情况都会触发重建：

- 官方 Antigravity 更新；
- 原始 `app.asar` 内容变化；
- AntigravityX 的目标 `app.asar` 被修改或损坏；
- 代理 Host、端口或协议变化；
- 收据或 AntigravityX 不存在。

MD5 仅用于本地复用判断；汉化包和上下文查看器的下载完整性仍使用 SHA-256 校验。

## 更新流程

官方 Antigravity 更新后：

1. 退出 AntigravityX。
2. 用原版完成更新。
3. 双击 Builder。
4. Builder 根据新的客户端版本重新下载匹配汉化包并生成新的 AntigravityX。

如果当前客户端版本没有对应的汉化 Release，流程会停止，不会用旧版本覆盖新客户端。

## 汉化与版本匹配

汉化包来源：

- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization)

匹配规则：

- GitHub Release tag 可能带 `v`，例如 `v2.37.0`。
- 内部客户端版本可能不带 `v`，例如 `2.37.0`。
- 支持四段版本，例如 `v2.36.0.1`。
- 下载前会规范化客户端版本和 release tag，避免 `vv2.37.0` 这类错误。
- 只接受内部 `app.asar` 版本与当前客户端完全一致的包。
- 下载完成后校验 `SHA256SUMS.txt`。

上下文查看器来源：

- [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer)

默认使用 `v0.9.3`，并与汉化包一起注入 runtime，不修改原版应用。

## 运行数据

| 路径 | 内容 |
| --- | --- |
| `/Applications/Antigravity.app` | Google 官方原版 |
| `/Applications/Antigravity-Proxy.app` | Builder |
| `~/Library/Application Support/Antigravity Proxy/config.json` | 代理配置 |
| `~/Library/Application Support/Antigravity Proxy/Runtime/AntigravityX.app` | 注入后的运行 App |
| `~/Library/Application Support/Antigravity Proxy/Runtime/AntigravityX.injection.json` | 注入版本、MD5 和代理配置收据 |
| `~/Library/Application Support/Antigravity Proxy/ComposeCache/` | 汉化包、Node 和上下文查看器缓存 |
| `~/Library/Logs/Antigravity/language_server.log` | Antigravity language server 日志 |

`ComposeCache` 可以安全删除，下一次运行 Builder 时会重新下载。

## 工作原理

Builder App 包含：

- `AntigravityProxyBuilder`：SwiftUI 配置和 runtime 生成器。
- `AntigravityProxyLauncher`：runtime App 的启动入口。
- `libantigravity_proxy.dylib`：网络 hook。
- `compose-runtime.sh`：汉化包和上下文查看器合成。
- `icon.png` / `.icns`：Builder 和 runtime 图标。

注入库主要拦截：

- `getaddrinfo()`：为目标域名分配 `198.18.0.0/15` 范围内的 FakeIP。
- `connect()`：把 FakeIP 连接转换为 SOCKS5 domain CONNECT。
- `freeaddrinfo()`：释放自定义解析结果。

launcher 还会设置：

```text
AG_PROXY
HTTP_PROXY
HTTPS_PROXY
ALL_PROXY
NO_PROXY
```

用于覆盖不走 libc socket hook 的 Node、Go 子进程。

### 为什么不直接注入原版 App

官方 Antigravity 使用 hardened runtime，无法直接通过环境变量注入 dylib。项目因此复制一份官方 App 到用户目录，重新签名并只修改这份 runtime 副本。

## 本地构建

安装 Xcode Command Line Tools：

```bash
xcode-select --install
```

构建：

```bash
./build.sh
```

产物：

```text
build/Antigravity-Proxy.app
build/AntigravityProxyLauncher
build/libantigravity_proxy.dylib
build/test_client
```

`build/Antigravity-Proxy.app` 是 Builder，不包含 Google 原版 Antigravity。

指定版本号构建：

```bash
VERSION=0.3.3 BUILD_NUMBER=3 ./build.sh
```

## 本地测试

测试不依赖 Antigravity，只验证 FakeIP 和 SOCKS5 domain CONNECT：

```bash
./build.sh
./tests/socks5_capture.py 18081
```

另开一个终端：

```bash
AG_PROXY=socks5://127.0.0.1:18081 \
AG_PROXY_LOG=1 \
DYLD_INSERT_LIBRARIES="$PWD/build/libantigravity_proxy.dylib" \
./build/test_client login.example.test 443
```

成功时会看到：

```text
captured login.example.test:443
```

## Release 构建

仓库使用 GitHub Actions 的 `.github/workflows/release.yml`：

- 构建 Apple Silicon 版本。
- 执行 SOCKS5 smoke test。
- 生成 ZIP、DMG 和 `SHA256SUMS.txt`。
- 创建对应 GitHub Release。

手动触发：

```bash
gh workflow run release.yml \
  --repo yueying0083/mac-antigravity-proxy-dylib \
  --ref main \
  -f tag=v0.3.3
```

也可以推送 `v*` 标签触发。

## 故障排查

### 打开 Builder 后不断显示配置窗口

说明配置的代理端口不可连接。确认：

- 代理客户端已启动。
- mixed port 或 SOCKS5 端口填写正确。
- Host 使用 `127.0.0.1` 或其他数字 IP。
- 代理端口没有被防火墙阻止。

### 提示找不到对应汉化

当前 Antigravity 版本可能还没有对应汉化 Release。请确认：

- 官方客户端版本与汉化 Release 一致。
- Release tag 带 `v` 前缀。
- 代理可以访问 GitHub API。
- 四段版本号没有被错误截断。

不要用旧汉化包覆盖新客户端。

### 登录或网络仍然失败

检查以下域名是否出现在代理日志中：

- `accounts.google.com`
- `oauth2.googleapis.com`
- `www.googleapis.com`
- `daily-cloudcode-pa.googleapis.com`
- `generativelanguage.googleapis.com`

如果 language server 仍然直连：

```bash
tail -n 120 ~/Library/Logs/Antigravity/language_server.log
```

必要时把环境变量协议切换为 HTTP mixed port。

### App 被 macOS 拦截

Builder 和 runtime 都是 ad-hoc 签名。首次运行可在 Finder 中右键选择“打开”。

### 原版 Antigravity 无法打开

先完全退出 AntigravityX，再打开原版。不要同时运行两个实例。

### 旧版本出现 `default_app.asar` 或白屏

使用最新版本。不要再使用旧版 ASAR 图标重写逻辑，也不要手工替换 `app.asar`。

## 限制

- 仅支持 Apple Silicon，不支持 Intel。
- 只代理 TCP `connect()`，不处理 UDP/QUIC。
- dylib hook 只支持 SOCKS5；环境变量代理支持 HTTP/SOCKS5。
- 代理 Host 建议使用数字 IP，不支持任意主机名。
- 使用 Network.framework、内置 DoH、私有 DNS 或非 libc 网络栈的流量可能绕过 hook。
- 汉化必须与官方客户端版本精确匹配。
- 自定义图标只保证作用于外层 Bundle 和 runtime 图标；不会重写 Electron 内部 `app.asar` 图标。
- ad-hoc 签名不等同于 Google 官方签名，不能恢复官方代码签名。

## 致谢与许可证

感谢：

- [yuaotian/antigravity-proxy](https://github.com/yuaotian/antigravity-proxy)
- [Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization)
- [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer)

本项目使用 MIT License，详见 [LICENSE](LICENSE)。

如果这个项目对你有帮助，可以通过仓库中的支付宝二维码支持维护。
