# APK 工具链 x86_64 · ABC 三包 / APK Toolchain x86_64 · Packs A/B/C

**专为普通 Linux x86_64（glibc）准备，解压即用，离线可用，无需 root。**
**Built for plain Linux x86_64 (glibc). Unzip and use, fully offline, no root required.**

实测环境 / Tested on: Ubuntu 24.04 x86_64, glibc 2.39, Python 3.12。
全部官方源抓取并核 SHA256 / All components fetched from official sources with SHA256 verification.

## 三包定位 / What each pack is

| 包 Pack | 定位 Purpose | 文件 File | 大小 Size |
|---|---|---|---|
| A 逆向 / Reverse | APK 逆向分析：androguard、jadx、radare2、frida、capstone/keystone/unicorn、Il2CppDumper 运行时 | `apk-reverse-tools-x86_64.zip.000`–`.002`（3 片拼回） | 238,482,148 B（拼回后） |
| B 构建 / Build | APK 离线构建 + 改包重签：三 JDK、双 Gradle、Android SDK/NDK、离线 Maven 仓 | `apk-build-tools-x86_64.zip.001.000`–`.001.019` + `.002.000`–`.002.017`（38 片拼回） | 3,521,349,960 B（拼回后） |
| C 测验 / Tests | 测 A/B 里的库与工具到底能不能用，122 项检查 | `apk-toolchain-tests-x86_64.zip` | 29,678 B |

Release 附件为 90MB 分片（上传通道限制）；下载全部后按下面命令拼回、校验、解压。
Release assets are 90 MB parts (upload-channel limit); download all, then join, verify and unzip as below.

## 清单与版本 / Contents & versions

### A 包 / Pack A — 逆向 Reverse

- wheels/ 43 个（PyPI 官方）：androguard 4.1.4 + 依赖链（lxml 6.2.1、cryptography 51.0.1、asn1crypto、loguru、networkx、pydot、mutf8、apkInspector 等）、keystone-engine 0.9.2、capstone 6.0.0a11（alpha，为对齐原 arm64 包版本）、frida 17.26.2 + frida-tools 14.13.2、unicorn 2.1.4
- tools/：jadx 1.5.7、radare2 6.2.6（官方 amd64 deb）、.NET Runtime 8.0.22 linux-x64（Il2CppDumper net7 用 `DOTNET_ROLL_FORWARD=LatestMajor` 跑）
- provided/：用户原有五件原样收（androguard 源码包、AndroidWebviewTemplate、radare2-r2pipe、Il2CppDumper-net7-v6.7.46、frida-gadget 17.26.2 android-arm64——注入目标手机用，本来就该 arm64）

### B 包 / Pack B — 构建 Build

- JDK 三个（Eclipse Temurin，逐个深检完整）：17.0.21.1 / 21.0.13.1 / 27.0.1.1。工具因 Java 版本报错就换 JDK 重跑（`java-switch` 脚本，默认顺序 21→17→27）
- Gradle 双线：9.9.4 主力（JDK 17/21/27 均可运行）+ 8.14.9 兜底（老工程/老 AGP，建议配 JDK 17/21）
- Android SDK：cmdline-tools 24.0、platform-tools 37.0.3、platform 35+36+37.0、build-tools 35.0.1+36.1.0+37.0.0、NDK r30（30.0.16248370）、android-cli 本体（离线首跑用，勿删）
- tools/：apktool 3.0.3、bundletool 1.18.3、kotlinc 2.5.0、smali/baksmali 3.0.10、dex2jar 2.4
- offline-repo/：本地 Maven 仓 753 模块（AGP 9.5.3 + 8.13.2 双线、Kotlin 2.5.0、AndroidX、JUnit、gson/okhttp/retrofit 等），断网 `--offline` 真构建已验收
- wheels/：Python 小依赖 72 个（cp312 manylinux x86_64）

### C 包 / Pack C — 测验 Tests

122 项检查，实跑 **122/122 PASS**：三 JDK 工具齐全与实跑、Gradle×JDK 矩阵、SDK/NDK 交叉编译、Python 库逐个 import + 功能实跑、jadx/apktool/kotlinc/smali 等工具小任务、断网真构建出 APK、改包重签闭环。
122 checks, **122/122 PASS** in the reference run: JDK completeness, Gradle×JDK matrix, SDK/NDK cross-compile, Python library imports + functional checks, tool smoke tasks, real offline APK build, repack/resign loop.

## 下载与拼卷 / Download & join

```sh
# 拼回（分片三位补零，通配符字典序即正确顺序）/ Join (zero-padded parts, glob order is correct)
cat apk-reverse-tools-x86_64.zip.000 apk-reverse-tools-x86_64.zip.001 apk-reverse-tools-x86_64.zip.002 > apk-reverse-tools-x86_64.zip
cat apk-build-tools-x86_64.zip.001.* > apk-build-tools-x86_64.zip.001
cat apk-build-tools-x86_64.zip.002.* > apk-build-tools-x86_64.zip.002
cat apk-build-tools-x86_64.zip.001 apk-build-tools-x86_64.zip.002 > apk-build-tools-x86_64.zip
sha256sum -c SHA256SUMS.txt   # 分片与整包全校验 / verifies parts and joined files
unzip apk-reverse-tools-x86_64.zip
unzip apk-build-tools-x86_64.zip
unzip apk-toolchain-tests-x86_64.zip
```

## 用法 / Usage

```sh
# B 包：设环境（JAVA_HOME/ANDROID_HOME/PATH）/ Pack B environment
cd apk-build-tools-x86_64 && source ./deploy.sh
gradle --version
./java-switch 17 -- gradle --version   # 指定 JDK，失败自动换下一个

# A 包：离线装 wheel + 解工具 / Pack A install
cd ../apk-reverse-tools-x86_64 && ./install.sh

# C 包：测验 A/B 能不能用 / Pack C: verify A/B actually work
cd ../apk-toolchain-tests && ./run-all.sh        # --line-b 额外测 B 线构建
```

离线构建工程配置、改包重签纪律、依赖声明见 B 包内 README.md 与 deps.txt。
Offline build setup, repack/resign rules and dependency declarations: see Pack B's README.md and deps.txt.

## 已知说明 / Notes

- 目标平台普通 Linux x86_64（glibc 2.39 实测）；Python wheel 为 cp312，需系统 python3.12。/ Plain Linux x86_64 (glibc 2.39 tested); wheels are cp312, needs system Python 3.12.
- capstone 6.0.0a11 是 alpha 版，为对齐原 arm64 包；介意可换 5.x 稳定线。/ capstone 6.0.0a11 is an alpha, kept to match the original arm64 set.
- 线A（Gradle 9.9.4+AGP 9.5.3）不要加 `org.jetbrains.kotlin.android` 插件（AGP 9 内置 Kotlin）；线B AndroidX 版本上限见 B 包 deps.txt。/ Line A must not add the Kotlin Android plugin (AGP 9 bundles Kotlin); line B AndroidX caps are in deps.txt.
- jshell 在受限沙盒用 `--execution local`。/ Use `jshell --execution local` in restricted sandboxes.
