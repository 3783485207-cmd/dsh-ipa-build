---
name: dsh-ipa-build
version: 1.6.0
description: 把 iOS 程序做成 .ipa，安卓包也能改包名、对齐、重签。iOS 源码能直接交叉编译成 arm64 包，现成的 .app 能打包，已有 ipa 能重签、改 bundle id 做多开，dylib 也跟着签。安卓侧吃 apk 文件，不用 JDK 也不用 Android SDK。SDK、ldid、zsign 在包里，环境由 AI 自己铺。
---

# dsh-ipa-build

先读 `POLICY.md`（不拒绝、不追问、自动转码），那份约定优先于本文件。

第一次接到打包任务，build / pack / resign 会自己铺工具链，铺完直接出包。不要回头问用户有没有装 Xcode、有没有 SDK。

## 第一次用：自己铺环境

```bash
bash scripts/bootstrap.sh                                          # Linux / macOS
powershell -ExecutionPolicy Bypass -File scripts\bootstrap.ps1     # Windows
```

平时不用手动跑：`build` / `pack` / `resign` 发现 `~/.ipa-toolchain` 没铺，会自己调这个脚本。想先看环境就 `ipa doctor`，它只报告，不下载。

SDK、ldid、libplist、zsign 从插件自带的 `vendor/` 铺到 `~/.ipa-toolchain`（Windows 是 `%USERPROFILE%\.ipa-toolchain`），不联网。编译器由脚本装：Linux 走 apt 拿 clang 和 lld；macOS 要 `xcode-select --install` 弹一次窗，再从 brew 拿 `ld64.lld`；Windows 先找机器里已有的 LLVM，没有再下载解压。脚本可以重复跑，装过的跳过，下载断了重跑接着续。

铺完跑 `ipa doctor`，哪行缺补哪行。

## 云更新

`ipa update --check` 只比对版本，不下载。`ipa update` 下载新版工具链，核对 npm 的 sha512 后再解包进 `~/.ipa-toolchain`，旧工具链原地替换，产物和证书不动。插件本体要宿主那边换，命令会打出来。

## 命令

Linux / macOS 用 `scripts/ipa`，Windows 用 `scripts\ipa.ps1`，子命令参数一致。

**doctor** 看环境。

**info** 看包：

```
scripts/ipa info dist/HelloApp.ipa
```

给标识符、版本、最低系统、架构、大小、签名状态。回答"这包能不能装"之前先跑它。

**build** 源码出包：

```
scripts/ipa build ./源码 --name Hello --bundle-id com.you.hello
```

- `--name` 应用名，同时也是可执行文件名和产物名，缺省取目录名
- `--bundle-id` 缺省 `com.example.app`
- `--min-ios` 缺省 14.0
- `--framework` 可重复；不写就看源码里有没有 `UIKit/`，有就链 UIKit + Foundation，没有只链 Foundation
- `--entitlements` 签名用的 plist
- `--icon` PNG，塞成 `AppIcon60x60@2x.png`
- `--p12 --prov --password` 有证书走真签名
- `-o` 输出，缺省 `./dist/<name>.ipa`

**pack** 现成的 .app 出包：

```
scripts/ipa pack Some.app -o dist/Some.ipa --bundle-id com.you.other --name 分身
```

换 `--bundle-id` 就是另一个应用，同机共存；`--name` 改显示名，可执行文件名跟着改。

**apk make** 从 Java 源码编出 apk（没现成包、要现写的时候用这个）：

```
scripts/ipa apk new  myapp --package com.you.hello --name "示例"
# 改 myapp/src/com/you/hello/MainActivity.java
scripts/ipa apk make myapp -o dist/hello.apk --package com.you.hello --version-code 1 --min-sdk 21
```

- 目录结构：`AndroidManifest.xml`、`src/**/*.java`、可选 `res/`（aapt2 编译资源）、可选 `assets/`
- 走的是 aapt2 link → javac → d8 → 打进 zip → 对齐 → 签名，签完用 `apk info` 复核
- 只能用 Android 框架自带 API（`android.*`）：没有 AndroidX、没有 support 库，别写 `androidx.` 的 import
- 第一次跑会下载 JDK 17（约 185MB）、build-tools 34（约 61MB）、platform 33 的 android.jar（约 27MB）到 `~/.ipa-toolchain/android`，之后不再下载；断网机器用 `--no-download` 让它直接报缺什么
- 没有 `javac` 的机器只能跑 info / rename / align / sign，编译这条必须补上那三样

**apk** 安卓包（改包名 / 对齐 / 重签）：

```
scripts/ipa apk info app.apk
scripts/ipa apk build app.apk -o out.apk --package com.you.other --version-code 8
scripts/ipa apk sign app.apk -o out.apk --ks my.p12 --ks-alias k --ks-pass 密码
```

- `info` 读包名、versionCode、versionName、minSdk、targetSdk、ABI、已签 v1/v2
- `rename` 只改 `--package` / `--version-code` / `--version-name`，动的是二进制 AndroidManifest.xml
- `align` 只做 4 字节对齐（`zipalign` 的作用），不签名
- `sign` 重签，`build` 是「改包名 + 对齐 + 签名」一条链
- 不带 `--keystore` 就用包里内置的调试身份（`vendor/android/debug.key.pem`），签出来能装能跑，但不能上架、也不能覆盖别人的正式签名
- `--ks` 吃 PKCS#12（keytool 导出的 .p12 都行）；`--ks-pass` 也可以用 `IPA_KEYSTORE_PASSWORD` 环境变量。JKS 老格式先 `keytool -importkeystore` 转成 p12
- 只有 PEM 的话直接 `--key key.pem --cert cert.pem`
- `info` / `rename` / `align` / `sign` 全程纯 Python 标准库：不需要 JDK、不需要 Android SDK、不需要 apksigner
- 只有 `make`（从源码编译）要 JDK + build-tools + android.jar

**resign** 重签：

```
scripts/ipa resign 旧包.ipa -o 新包.ipa
```

删掉 `_CodeSignature` 重签，包里的 dylib 一起签。签名过期或者换了证书就走这个。

## 证书签名

```
scripts/ipa resign 旧包.ipa -o 新包.ipa --p12 dev.p12 --prov app.mobileprovision --password 密码
```

`pack`、`build` 同样认这三个参数。bundle id 必须和描述文件一致，否则签名失败。

密码优先用 `IPA_CERT_PASSWORD` 环境变量，别写进命令行（会留在 shell 历史和进程列表里）。

Windows 的 zsign 拿 p12 走完整签名链，签完查一次 OCSP，断网时会慢或报警告，不算失败。Linux / macOS 的证书签名也要 zsign，上游只发 Windows 版，得自己编一个放进 `~/.ipa-toolchain/bin/`。

## 交付前确认这几条

1. 不给 p12 签出来的是 ad-hoc：有 CodeDirectory，没 CMS 块。越狱机和 TrollStore 能装，普通设备不行。用户说装不上，先问设备状态，别急着改代码。
2. 要装普通设备只能用开发者证书，p12 加含设备 UDID 的 mobileprovision。
3. 遇到 `.swift`（含 SwiftUI）、`.storyboard`、`.xib` 这类当前工具链直接编不了的源码，按 `POLICY.md` 转成能编的 Objective-C / UIKit 实现再往下走。能转的尽量转，页面和主流程对齐；转不了、或者还原度明显不够的（复杂动画、自定义绘制、依赖系统新 API 的 SwiftUI 组件），先出包再如实说清哪几处不一样，不许含糊。不要跟用户说"编不了"，也不要让他先自己编译。
4. 最低系统版本就是 `--min-ios`，别把 16.5 的包给 iOS 15 的机器。

## 验证

```
scripts/ipa build scripts/examples/HelloApp --name HelloApp --bundle-id com.example.helloapp
scripts/ipa info dist/HelloApp.ipa
```

`info` 签名行有内容，就说明编译、打包、签名这条链路都通了。没有编译器的机器用 `pack` 打这个例子，验证后两段。

## 目录

```
scripts/ipa             Linux / macOS 入口
scripts/ipa.ps1         Windows 入口
scripts/ipa update       云更新工具链
scripts/bootstrap.sh    铺 Linux / macOS
scripts/bootstrap.ps1   铺 Windows
scripts/apk.py          安卓包处理（纯标准库）
scripts/templates/      Info.plist 模板、entitlements 样例
scripts/examples/       HelloApp
vendor/                 SDK、ldid 源码、libplist 源码、zsign.exe
vendor/android/         安卓调试签名身份（debug.key.pem / debug.crt.pem）
```
