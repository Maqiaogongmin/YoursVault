# 有思发布状态与下载验证

2026-12-20 · Android 1.12.4 已在[GitHub](https://github.com/Maqiaogongmin/YoursVault/releases/tag/v1.12.4%2B11185) 和官网发布。已核对应用内更新清单，官网下载包与正式签名包逐字节一致。

## 有思 1.12.4 Android · 11185

- 优化首页天气与心情动画、分享海报帧率及光栅缓存，大幅降低高刷屏待机与浏览时的 CPU 占用和耗电。
- 修复首页切换心情闪烁与偶发布局异常，优化训练卡片切换、分享海报首开速度及内存占用。

## 下载与验证

[官网下载](https://yours-app.uk/downloads/android) · [公开源码](https://github.com/Maqiaogongmin/yours-app/tree/v1.12.4-public-source.1)

Android arm64-v8a · com.ly.yours · versionCode 13185 · 产品构建号 11185

源码提交 232e73acf5abc040d0b4dbea746fb7e7e37724d0，标签 v1.12.4-public-source.1。

静态分析、251 项 Flutter 测试、3 项 Android 原生单元测试和 Android Lint 通过。行覆盖率 79.03%（关键模块均超过 80%：备份归档 82.69%、训练持久化 86.18%、YoursVault 80.60%、训练会话 90.38%）。

已在 Android 16 真机（M2007J3SC · 144 Hz）从 1.12.3 覆盖安装并完成实测，签名一致；首页天气激活态从 143.6 fps / ~92.5% CPU 降至 30.3 fps / ~37.5% CPU，分享海报（心情前台）从 143.6 fps / ~105% CPU 降至 30.2 fps / ~40.5% CPU，滑至空白照片海报降至 0 fps / 0.0% CPU，logcat 无 `SEVERE` 布局异常。

## SHA-256

    7b8feb2cef39b75782a93b52964a4079426f37de9d809081666c89977622e39f  Yours-android-arm64-v8a-1.12.4+11185.apk
    808cc0bd87cb79398538f8c0b5744150f844032f9c48f5baaf2c3fd48e07e87d  Yours-source-1.12.4+11185-public.1.tar.gz

## 历史记录 · Android 1.12.3

2026-12-16 · Android 1.12.3 已在[GitHub](https://github.com/Maqiaogongmin/YoursVault/releases/tag/v1.12.3%2B11183) 和官网发布。已核对应用内更新清单，官网下载包与正式签名包逐字节一致。

## 有思 1.12.3 Android · 11183

- 修改中断训练的心情或备注时，不再要求补填结束时间。
- 优化训练卡片切换和分享海报的显示效果。

## 下载与验证

[官网下载](https://yours-app.uk/downloads/android) · [公开源码](https://github.com/Maqiaogongmin/yours-app/tree/v1.12.3-public-source.1)

Android arm64-v8a · com.ly.yours · versionCode 13183 · 产品构建号 11183

源码提交 48ce32298d9b3a67c727a83180dea195bec50aa9，标签 v1.12.3-public-source.1。

静态分析、245 项 Flutter 测试、3 项 Android 原生单元测试和 Android Lint 通过。行覆盖率 78.65%。

Android 16 模拟器从 1.12.2 覆盖安装，签名一致。升级后首次启动和再次冷启动均进入首页。未做真机测试。

## SHA-256

    6b819a97ea3bdc6f4d6686fc487853aa18106e49599f472097ca38b6d719fc91  Yours-android-arm64-v8a-1.12.3+11183.apk
    473497d050827abcd26f53face0652bb8b9d29045c2e82beaaa320f1a7c204c7  Yours-source-1.12.3+11183-public.1.tar.gz

## 历史记录 · Android 1.12.2

2026-12-13 · Android 1.12.2 已在[GitHub](https://github.com/Maqiaogongmin/YoursVault/releases/tag/v1.12.2%2B11181) 和官网发布。已核对应用内更新清单，官网下载包与正式签名包逐字节一致。

## 有思 1.12.2 Android · 11181

- 改进训练记录的保存和恢复，撤销已完成组时同步更新训练进度。
- 调整训练卡片的显示效果，优化分享海报。

### 下载与验证

[官网下载](https://yours-app.uk/downloads/android) · [公开源码](https://github.com/Maqiaogongmin/yours-app/tree/v1.12.2-public-source.1)

Android arm64-v8a · com.ly.yours · versionCode 13181 · 产品构建号 11181

源码提交 db3e888670653730ac9aba1b2bcb70f6e9b214c7，标签 v1.12.2-public-source.1。

静态分析、240 项 Flutter 测试、3 项 Android 原生单元测试和 Android Lint 通过。行覆盖率 78.85%。

Android 16 模拟器从 1.12.1 覆盖安装，签名一致。升级后首次启动和再次冷启动均进入首页。未做真机测试。

### SHA-256

    b4be23f8f7df9ce773098c18f5cdb7a57024b229dcf58a3646da22be0b31ece8  Yours-android-arm64-v8a-1.12.2+11181.apk
    95b2b6f1af0e56e4e75544980cb79c2ea11d0f7e2c58d136c57ff4d1bd19723e  Yours-source-1.12.2+11181-public.1.tar.gz

## 历史记录 · Android 1.12.1

2026-12-13 · Android 1.12.1 已在官网及 GitHub 发布。官网下载包与正式签名包逐字节一致，已验证应用内更新清单。

## 有思 1.12.1 Android · 11180

- 修复同步训练计划时漏掉其他设备训练记录的问题。
- 升级后首次服务器同步会从服务器保留的历史事件中补回遗漏的训练。
- 修复旧版客户端更新训练时清空练后心情的问题。

多台设备共用服务器时，请先将各设备更新到新版，再打开「我的」→「数据管理」→「服务器同步」→「立即同步」。首次同步可能比平时稍久。

### 下载与验证

[官网下载](https://yours-app.uk/downloads/android) · [公开源码](https://github.com/Maqiaogongmin/yours-app/tree/v1.12.1-public-source.1) · [发布附件](https://github.com/Maqiaogongmin/YoursVault/releases/tag/v1.12.1%2B11180)

2026-12-13 · LY · com.ly.yours · arm64-v8a · versionCode 13180 · 产品构建号 11180

源码提交 00fda184ef6e76bcdda59309b578572f08994d7f，标签 v1.12.1-public-source.1。

静态分析、240 项 Flutter 测试、3 项 Android 原生单元测试和 Android Lint 通过。行覆盖率 78.30%。

Pixel 8 模拟器（Android 16 / API 36）从 1.12.0 覆盖安装，签名一致。在本地测试服务器复现旧版遗漏后，新版自动补回训练与心情。已验证旧版更新兼容、重复同步、四个主页面、后台恢复和二次冷启动。未发现崩溃或 ANR，未做真机测试。

### SHA-256

    4c488ac7eb572c010789cc93b822cf89db3eb289a2b32d8f4633159a4578b851  Yours-android-arm64-v8a-1.12.1+11180.apk
    3ee98045add817d50f42b82c6a7c9fc4748696132f5ceb4eb82e7cc2e7f7fe3b  Yours-source-1.12.1+11180-public.1.tar.gz

## 历史记录 · Android 1.12.0

2026-12-13 · Android 1.12.0 已发布至官网和 GitHub。官网回下载与正式签名 APK 逐字节一致，应用内更新清单已核对。此次仅发布 Android。

## 有思 1.12.0 Android · 11179

- 首页展示训练心情和当日训练摘要，更新分享海报。
- 训练中支持滑动切换训练组，更新计时和休息界面。
- 更新底部导航、动作库、个人页与数据管理页面。

### 下载与验证

[官网下载](https://yours-app.uk/downloads/android) · [公开源码](https://github.com/Maqiaogongmin/yours-app/tree/v1.12.0-public-source.1) · [发布附件](https://github.com/Maqiaogongmin/YoursVault/releases/tag/v1.12.0%2B11179)

2026-12-13 · LY · com.ly.yours · arm64-v8a · versionCode 13179 · 产品构建号 11179

源码提交 a986f0b97bcb5d068cb70ff46e8f7e4c9adb5294，标签 v1.12.0-public-source.1。

Flutter 静态分析、238 项测试和 3 项 Android 原生单元测试通过，行覆盖率 78.24%，Android Lint 零问题。

Pixel 8 模拟器（Android 16 / API 36 / arm64-v8a）从 1.11.7 覆盖安装，签名一致。两次冷启动、四个主页面、后台恢复、原有计划和训练保存通过。重启后心情、三组记录、组备注与练后备注均保留。验收期间未发现崩溃或 ANR，未做真机测试。

### SHA-256

    739df671812c46291947930c805fade6c32c7dbdcf07e984298b4d8920075669  Yours-android-arm64-v8a-1.12.0+11179.apk
    ac7a582ecce71bf02cf9f4c6abb2159823b3e6c285542136ca0830bcdcf4f921  Yours-source-1.12.0+11179-public.1.tar.gz

## 历史记录 · 2026-10-25

状态记录：2026-10-25。商店审核状态可能变化，请以实际状态为准。

| 平台 | 本次版本 | 状态 |
| --- | --- | --- |
| Android | 1.11.7+11178 | 已发布至官网和 GitHub Releases，arm64-v8a |
| HarmonyOS | 1.11.7 (11178) | 正式签名包已成功提交华为应用市场审核；查询在架版仍为 1.11.6 (11176) |
| iOS | 本次不调整 | Android／鸿蒙已同步到 iOS 1.11.7 共享业务代码；实际版本以 App Store 为准 |

## 下载与校验

- [官网下载](https://yours-app.uk/downloads/android)
- [GitHub 发布包、源码和 SHA256SUMS](https://github.com/Maqiaogongmin/YoursVault/releases/tag/v1.11.7%2B11178)
- [App 更新清单](https://yours-app.uk/latest.json)
- APK：`Yours-android-arm64-v8a-1.11.7+11178.apk`，28,087,220 字节。
- SHA-256：`4033873dbf5a72086345224f2bb2f337ed39b741d9759eb58fce099889d063c4`。

官网回下载文件已核对与 GitHub 发布包一致。APK 的 Android versionCode=13178，对应 Flutter arm64 ABI 拆包后的产品 build 11178；更新清单使用产品 build，与 App 现有归一化逻辑一致。

## 本次更新与验证

- 修复重复同名动作记录覆盖，持久化替换动作的参数和动作快照。
- 同步备份、服务器同步的动作身份、训练快照和训练记录标题显示。
- Flutter 静态分析通过，182 项测试通过；完整 Android health gate 通过，覆盖率 72.12%，关键模块均超过 80%，原生单元测试通过，lint 零问题。
- [公开源码 .2 CI](https://github.com/Maqiaogongmin/yours-app/actions/runs/40173575195) 已通过。
- Android 16／Pixel 8／arm64 模拟器覆盖安装、冷启动、四个主页面、训练记录、Vault 导入导出和后台恢复通过；导出结果确认两个卧推分别保留 40 kg 和 55 kg。
- 鸿蒙 Pura 90／HarmonyOS 6.1.1 模拟器使用正式 APP 内的签名 HAP 安装，完成启动、四个主页面、计划编辑、训练保存、冷启动和后台恢复。
- 两端均确认：替换后的深蹲 70 kg、6 次、休息 30 秒在冷启动后保留。鸿蒙记录页显示对应值。
- 本次未做 Android／鸿蒙真机验证。鸿蒙有框架／模拟器非致命日志，未观察到崩溃或记录失败。

## 源码与华为提交

- [公开源码标签 v1.11.7-public-source.2](https://github.com/Maqiaogongmin/yours-app/tree/v1.11.7-public-source.2)
- [Android 发布验收记录](https://github.com/Maqiaogongmin/yours-app/blob/main/docs/releases/android-1.11.7%2B11178.md)
- 141 个 lib/assets 文件与构建工作区一致；源码 .2 修正旧鸿蒙版本断言，业务代码不变。
- 鸿蒙 APP SHA-256：`00a9e337b20fb000cff6d8e9ea84084a5bf405257c115079733c73d0d02fcc7b`。
- AGC 包 ID：`2068983789152913920`。提交返回 ret.code=0，随后查询 versionCode=11178、releaseState=12；这不代表审核通过或已上架。
- zh-CN、en-US、ja-JP 更新说明已写入并回读核对。
- 未配置 `.bugly_env`，未上传 Bugly 符号表；堆栈还原需要另行配置。
