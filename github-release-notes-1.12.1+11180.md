# 有思 1.12.1 Android · 11180

- 修复同步训练计划时漏掉其他设备训练记录的问题。
- 升级后首次服务器同步会从服务器保留的历史事件中补回遗漏的训练。
- 修复旧版客户端更新训练时清空练后心情的问题。

多台设备共用服务器时，请先将各设备更新到新版，再打开「我的」→「数据管理」→「服务器同步」→「立即同步」。首次同步可能比平时稍久。

## 下载与验证

[官网下载](https://yours-app.uk/downloads/android) · [公开源码](https://github.com/Maqiaogongmin/yours-app/tree/v1.12.1-public-source.1) · [发布附件](https://github.com/Maqiaogongmin/YoursVault/releases/tag/v1.12.1%2B11180)

2026-12-13 · LY · com.ly.yours · arm64-v8a · versionCode 13180 · 产品构建号 11180

源码提交 00fda184ef6e76bcdda59309b578572f08994d7f，标签 v1.12.1-public-source.1。

静态分析、240 项 Flutter 测试、3 项 Android 原生单元测试和 Android Lint 通过。行覆盖率 78.30%。

Pixel 8 模拟器（Android 16 / API 36）从 1.12.0 覆盖安装，签名一致。在本地测试服务器复现旧版遗漏后，新版自动补回训练与心情。已验证旧版更新兼容、重复同步、四个主页面、后台恢复和二次冷启动。未发现崩溃或 ANR，未做真机测试。

## SHA-256

    4c488ac7eb572c010789cc93b822cf89db3eb289a2b32d8f4633159a4578b851  Yours-android-arm64-v8a-1.12.1+11180.apk
    3ee98045add817d50f42b82c6a7c9fc4748696132f5ceb4eb82e7cc2e7f7fe3b  Yours-source-1.12.1+11180-public.1.tar.gz
