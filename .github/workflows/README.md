# CI：自动构建 Android Debug APK

GitHub Actions builds an installable, Gradle debug-signed arm64-v8a APK. It does not use release signing secrets or create GitHub Releases.

**文件**
| 文件 | 作用 |
| --- | --- |
| `.github/workflows/build-apk.yml` | GitHub Actions workflow (triggers, caches, and artifact) |
| `scripts/ci-build-android.sh` | Checks the installed toolchain, builds dependencies and OBS, and packages the APK |
| `scripts/package-android-apk.py` | Packages either the Debug or Release variant |

The workflow currently builds the Debug variant only. Android Gradle Plugin signs it with its standard debug key; this APK is for testing, not for publishing.

---

## 触发构建（节省 CI 配额）

| 方式 | 结果 |
| --- | --- |
| push 到 `main`（commit 含 `[build-apk]`） | 构建 Debug APK（普通提交跳过，不消耗分钟数） |
| push 一个 `v*` tag | 构建 Debug APK；不会创建 GitHub Release |
| Pull Request（非 Draft） | 构建 Debug APK |
| 每周一凌晨 `schedule`（`0 3 * * 1` UTC） | 自动刷新 `main` 上的 `obsdeps` / `obsqt` / `ccache` / Gradle 基线缓存，防止 7 天过期与 PR 冷编 |
| 手动 `workflow_dispatch` | 构建 Debug APK |

APK is available under **Artifacts** in the Actions run (retained for 3 days), named `obs-android-debug-apk-<commit sha>`. Its SHA-256 is included in the run **Summary**.

日常提交如确需直接构建 APK，在 commit message 中带上 `[build-apk]`：

```sh
git commit -m "fix(uvc): ... [build-apk]"
```

---

## 二、构建耗时与缓存

仓库**不含**任何依赖二进制（`deps-android/prebuilt/`、`frontend/cmake/android/libs/`
都被 `.gitignore` 排除），所以 CI 从源码构建全部 14 个依赖，FFmpeg 与 x264 是大头。

| 场景 | 大致耗时 |
| --- | --- |
| 首次（缓存全空） | **35–50 分钟** |
| 依赖 + 工具链 + ccache 命中 | **6–10 分钟** |

CI 复用 runner 上的 Android SDK、NDK 和 CMake，使用 JDK 21（工具链版本号统一定义在 `scripts/toolchain-versions.env`），通过 `setup-gradle` 安装 Gradle 9.5.1（开启 `--parallel`），OBS 主构建使用 `-O2 -g0 -DNDEBUG` 并关闭 IPO（最终 `.so` 都会被 strip，免去无谓的调试符号生成以提速并压小缓存）。缓存如下：

| 缓存 | 内容 | 失效条件 / 策略 |
| --- | --- | --- |
| `obsdeps-v3-…` | `deps-android/prebuilt`（仅预编产物，不含 `src/`） | `deps-android/*.sh` / `scripts/android-native-deps/*` / `relocate-android-pkgconfig.sh` 内容变了 |
| `obsqt-v3-…` | `~/Qt`（Qt 宿主、Android arm64 套件与 `qtbase` 源码包） | Qt 版本变了 |
| `obsccache-v2-…` | `~/.ccache`（仅缓存 OBS 主构建，上限 512M；PR 只读不回写） | 首选当前提交和构建次数，按 NDK 与 Qt 版本回退 |
| `setup-gradle` | Gradle 用户目录中的缓存 | 由 `gradle/actions/setup-gradle` 管理，PR 只读 |

> GitHub 的 Actions 缓存**约 7 天不用会被回收**，且仓库总量有配额。每周一 `schedule` 会自动刷新 `main` 上的基线缓存。想强制作废：改 `deps-android/versions.sh` 或删缓存的 key 前缀。

---

## 三、本地复现（和 CI 同样的路径）

在 Linux 或 WSL 上，先按 [BUILDING.md 的工具链安装步骤](../../BUILDING.md#ci-toolchain-setup) 准备环境，再在仓库根目录运行。

```sh
# 只跑 CMake configure，快速验证 CMake 改动 —— 几分钟
bash scripts/ci-build-android.sh configure

# 与 workflow 一样构建可安装的 Debug APK
APK_BUILD_TYPE=debug bash scripts/ci-build-android.sh
```

产物：`build-fe-arm64-v8a-ci/OBS-Android-arm64-v8a-debug.apk`。脚本默认 `APK_BUILD_TYPE=release`，设置为 `debug` 可生成与 workflow 相同的变体。

### 可覆盖的环境变量

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `NDK_VERSION` | `r30` | 与仓库 Windows 构建一致 |
| `QT_VERSION` | `6.12.0` | 由 aqt 按版本解析官方仓库 |
| `ANDROID_SDK_ROOT` | 自动查找 | 指向已安装的 SDK，脚本也检查 `ANDROID_HOME` 和 runner 的 SDK 目录 |
| `GRADLE_VERSION` | `9.5.1`（来自 `toolchain-versions.env`） | 校验 `PATH` 中的 Gradle 版本；传 `system` 可放宽为 `>= 9.0` |
| `GRADLE_BIN` | `PATH` 中的 `gradle` | 可显式指定 Gradle 可执行文件的完整路径 |
| `BUILD_TOOLS` | `36.0.0` | 也用于 zipalign / apksigner |
| `PLATFORM` | `android-36` | Qt 6.12.0 的 Gradle 模板要 platform 36 |
| `JOBS` | `nproc` | |
| `QT_ROOT` | `$HOME/Qt` | Qt 安装根目录，包含版本子目录 |
| `DL_ROOT` | 仓库同级的 `obs-dl` | 下载物落盘（**不**缓存） |

---

## 四、已知限制

- CI 构建 Debug APK 并校验其 debuggable 标志、包名、版本、原生库、插件和 Gradle debug 签名。
- Debug APK 仅用于测试；Debug 签名不能代替 release signing key，也不能用于发布。
- **只有 arm64-v8a**。与本仓其余构建路径一致（x86_64 需要改 ABI 与依赖构建参数）。
- **Qt 由 `aqt install-qt` 安装**（`all_os/android` + `linux/desktop`），不需要 Qt 账号。
  aqt 按 `QT_VERSION` 选择官方包。升级时需同步更新 Android 运行时补丁、校验值和 Gradle。
- **依赖构建是源码级**：`fetch.sh` 里 `x264`/`rnnoise` 用的是分支（`master`）而不是 tag，
  所以不同时间构建出来的依赖**不是逐字节可复现**的。要严格复现请把版本钉到具体 commit。

---

## 五、排错

| 现象 | 原因 / 处理 |
| --- | --- |
| `找不到 7-Zip 解包器` | Ubuntu 24.04 要装 `7zip`（`p7zip-full` 已变 transitional 包，不提供 `7z`） |
| `autoreconf: not found` | 装 `autoconf automake libtool` |
| `CMake 版本过低` | 安装 CMake 3.31.6，并确保在 `PATH` 中能找到它。脚本检查的最低版本为 3.28 |
| `Unrecognized named-value: 'runner'` | job 级 `env` 里用了 `runner.*`。`runner` 上下文只在 step 级可用；job 级改用 `github.*` |
| `Could not find ... nlohmann_json` | 前端 `CMakeLists.txt:73` 无条件需要它，现已纳入 `deps-android` 清单（`defs.sh` 的 `build_nlohmann_json`）并由 `verify_deps_complete()` 校验；若报错可清依赖缓存重建 |
| `uic: error while loading shared libraries: libicui18n.so.73` / `AutoUic subprocess error` / exit 127 | **旧版 6.9.3 手工解包**漏了独立的 ICU 73 运行时包（Ubuntu 24.04 自带 74）。现在用 aqt 装完整 Qt 6.12.0 宿主包，不再缺 ICU；若换回 6.9.x 手工解包才需要重新处理 |
| `Host tool ... 跑不起来` / 工具自检 FATAL | 宿主 Qt 工具缺共享库。脚本的 `probe_host_tools()` 在装配阶段就会撞出来（秒级），不必等构建 |
| 构建成功但 APK 没插件 | 看日志里"已暂存"那一行；`package_apk` 缺插件会直接 FATAL，不会静默出空壳 |
| 依赖构建每次都重来 | 缓存被回收了（约 7 天不用）。属预期，等一次"首次"耗时 |

### 关于"工具链缺件"这类失败

CI 在这里失败过三次，都是**脚本装的东西少了**，而不是 OBS 源码的问题：

| 次数 | 缺什么 | 为什么本地没暴露 |
| --- | --- | --- |
| 1 | `runner` 上下文用错位置 | YAML 语法能过，PyYAML 查不出；后来用 actionlint 才拦下 |
| 2 | `nlohmann_json` | 本机**恰好**装了 conda 的版本（`CMakeCache` 里指向 `miniconda3`） |
| 3 | Qt 宿主要的 ICU 73 | 仓库的 Windows 构建用 `msvc2022_64` 宿主，Linux 宿主是 CI 才第一次真正跑起来 |

共同点：**本地"能过"不代表 CI 能过，因为本地工具链带着机器上的偶发状态。**
因此脚本里加了装配阶段的 `probe_host_tools()` 自检——宿主工具跑不起来就在这里失败（秒级），
而不是跑完几十分钟的依赖构建后才在 `AutoUic` 报 exit 127。

改 CI 工具链相关的东西时，请跑 `actionlint .github/workflows/*.yml`，并优先信 CI 的实际日志。

