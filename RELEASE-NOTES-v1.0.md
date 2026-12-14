# APK 工具链 x86_64 v1.0 / APK Toolchain x86_64 v1.0

发布日期 / Release date: 2026-12-15
平台 / Platform: **普通 Linux x86_64（glibc）专用**，实测 Ubuntu 24.04 / glibc 2.39 / Python 3.12，无需 root，离线可用。
**For plain Linux x86_64 (glibc) only.** Tested on Ubuntu 24.04 / glibc 2.39 / Python 3.12. No root, works offline.

## 本版内容 / What's included

- **A 包 逆向 / Pack A Reverse**：androguard 4.1.4 依赖链、keystone 0.9.2、capstone 6.0.0a11、frida 17.26.2、unicorn 2.1.4（43 wheel）、jadx 1.5.7、radare2 6.2.6、.NET 8.0.22 运行时、用户原有五件。
- **B 包 构建 / Pack B Build**：Temurin JDK 17.0.21.1 / 21.0.13.1 / 27.0.1.1（深检完整）、Gradle 9.9.4 + 8.14.9、Android platform 35/36/37、build-tools 三版、NDK r30、apktool 3.0.3、bundletool 1.18.3、kotlinc 2.5.0、离线 Maven 仓 753 模块、Python wheel 72 个。断网构建双线验收通过，改包重签闭环通过。
- **C 包 测验 / Pack C Tests**：122 项检查套件，参考实跑 **122/122 PASS**。

## 附件 / Assets

附件为 90MB 分片（上传通道限制），拼回后校验。分片与整包 SHA-256 全在 `SHA256SUMS.txt`。
Assets are 90 MB parts (upload-channel limit); join, then verify. All part and whole-file SHA-256 hashes are in `SHA256SUMS.txt`.

| 包 Pack | 分片 Parts | 拼回文件 Joined file | 大小 Size (B) | SHA-256（拼回后 / joined） |
|---|---|---|---|---|
| A 逆向 Reverse | `apk-reverse-tools-x86_64.zip.000`–`.002`（3 片） | `apk-reverse-tools-x86_64.zip` | 238,482,148 | `49f1b77e9dfd6912f8e202f8ae29ef1953a045ce42f915b8a5603fbcc4987fec` |
| B 构建 Build 卷1 Vol.1 | `apk-build-tools-x86_64.zip.001.000`–`.001.019`（20 片） | `apk-build-tools-x86_64.zip.001` | 1,835,008,000 | `0ecd24f5fe0a223722f288efda55736a11c5be8e285115c1965502a20f03e782` |
| B 构建 Build 卷2 Vol.2 | `apk-build-tools-x86_64.zip.002.000`–`.002.017`（18 片） | `apk-build-tools-x86_64.zip.002` | 1,686,341,960 | `48a79399254cc3f2e48b46bcd06423d8e5bb0a85634b42ed8a7008d2f74a8a49` |
| C 测验 Tests | 整包 whole | `apk-toolchain-tests-x86_64.zip` | 29,678 | `b0a79c729650a337c1ee52896d425057c2f1fa74a1655013028e73050bb80d2e` |

B 包两卷再拼 / Pack B fully joined: `apk-build-tools-x86_64.zip`，3,521,349,960 B，
SHA-256 `6d0c4cb0d5e3cf09fff8258eddbaa23a28d0ae223351e0898c7b9580e28d16a4`。

## 拼包 / Joining

下载全部附件到同一目录后 / Download all assets into one directory, then:

```sh
cat apk-reverse-tools-x86_64.zip.000 apk-reverse-tools-x86_64.zip.001 apk-reverse-tools-x86_64.zip.002 > apk-reverse-tools-x86_64.zip
cat apk-build-tools-x86_64.zip.001.* > apk-build-tools-x86_64.zip.001
cat apk-build-tools-x86_64.zip.002.* > apk-build-tools-x86_64.zip.002
cat apk-build-tools-x86_64.zip.001 apk-build-tools-x86_64.zip.002 > apk-build-tools-x86_64.zip
sha256sum -c SHA256SUMS.txt   # 分片与整包全校验 / verifies parts and joined files
unzip apk-reverse-tools-x86_64.zip
unzip apk-build-tools-x86_64.zip
unzip apk-toolchain-tests-x86_64.zip
```

注意通配符顺序：分片编号三位补零，`cat ...001.*` 的字典序即正确顺序。
Part numbers are zero-padded to three digits, so shell glob order is the correct join order.

## 快速开始 / Quick start

```sh
unzip apk-reverse-tools-x86_64.zip && unzip apk-toolchain-tests-x86_64.zip
# B 包拼卷解压后 / after joining & unzipping Pack B:
cd apk-build-tools-x86_64 && source ./deploy.sh && gradle --version
cd ../apk-toolchain-tests && ./run-all.sh   # 测验 A/B / verify packs A/B
```

## 已知说明 / Known notes

- Python wheel 为 cp312，需系统 Python 3.12。/ Wheels are cp312; system Python 3.12 required.
- capstone 6.0.0a11 为 alpha（对齐原 arm64 包版本）。/ capstone 6.0.0a11 is an alpha, matching the original arm64 set.
- Il2CppDumper（net7）在 .NET 8 上用 `DOTNET_ROLL_FORWARD=LatestMajor` 跑。/ Run Il2CppDumper (net7) on .NET 8 with `DOTNET_ROLL_FORWARD=LatestMajor`.
- 线A（AGP 9.5.3）不要加 Kotlin Android 插件；线B（AGP 8.13.2）AndroidX 版本上限见 B 包 deps.txt。/ Line A: no Kotlin Android plugin (AGP 9 bundles it). Line B AndroidX caps: see deps.txt in Pack B.
- B 包 `android-sdk/android-cli/` 本体勿删（cmdline-tools 离线首跑靠它）。/ Do not delete `android-sdk/android-cli/` in Pack B (offline first run needs it).
