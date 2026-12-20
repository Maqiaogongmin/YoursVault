# 有思 1.12.4 Android · 11185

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
