# BA视频识轴

从战斗视频整理出牌轴，逐张校对，再用悬浮音符跟着打。

[下载 Android 版 3.0.22](https://github.com/jackatls/BA-Video-Axis/releases/download/v3.0.22/BA-Axis-3.0.22-arm64.apk) · [查看发布说明](https://github.com/jackatls/BA-Video-Axis/releases/tag/v3.0.22) · [查找玩家分享的音符轴](https://ba-axis-notes.pasionjingzhun.chatgpt.site/)

[Windows x64 便携版 3.0.22](https://github.com/jackatls/BA-Video-Axis/releases/download/v3.0.22/BA-Video-to-Text-Windows-x64-3.0.22-Portable.zip) · [实操教程（6 分 50 秒）](https://github.com/jackatls/BA-Video-Axis/releases/download/v3.0.10/BA-Axis-3.0-Guide.mp4) · [双端安装包校验](https://github.com/jackatls/BA-Video-Axis/releases/download/v3.0.22/SHA256SUMS.txt)

[实战切片与三份音符轴](releases/v3.0.10.md)

## 安装和更新

Windows 支持中文安装目录和中文视频路径。请把 ZIP 完整解压到新文件夹，保留 `app` 和 `runtime`，双击 `BA-Video-to-Text.exe`，运行需要 WebView2。Windows 包未作代码签名。YouTube 登录扩展可在软件内按需安装。

下载 `BA-Axis-3.0.22-arm64.apk`，在支持 ARM64 的 Android 设备上点开安装。已有同一签名版本的用户可以直接覆盖。遇到签名冲突时先保留原应用和数据。

第一次使用带更新功能的版本需要手动安装。之后可以在首页点「更新」查看公告、手动检查、查看 APK 下载量和下载安装包。应用冷启动时检查一次，同一新版本只提醒一次。确认下载后才取安装包，最后由你确认安装。

## 找轴、分享和撤回

- 在「音符库 → 查找」粘贴 BV 号、含分 P 的链接或 8 位分享码。预览后点「下载到本机」，再开「悬浮音符」。
- 离线也可以在「音符库 → 本机」导入 `.baxis` 文件。分享点位只作画面提示，不会触发自动点击。
- 打开校对好的记录，进「音符库 → 分享」，检查名称、BV 号和分 P。先预览，再确认公开。文件只包含编队、音符和文字等结构化信息，不附原片、截图或本机路径。请确保可以公开并检查自己的备注。
- 原手机可以在「本机」打开自己的投稿并撤回。**卸载或清除数据会丢失撤回凭证**。已下载的副本仍可使用。
- 下载量按每次安装对同一分享码首次成功保存计数。预览、网页另存及同一安装重复下载不重复计数。APK 显示 GitHub 对应安装包的统计，镜像的缓存命中可能不计入。

## 文件校验

3.0.22 的两个安装包可用下列 SHA-256 校验。发布页还附有签名更新清单。

| 平台 | SHA-256 |
| --- | --- |
| Android ARM64 | `dc8ea31c6c7cb06e746bfeb1a8a6bc1b6de2def8549c1e063855e50f1200bd88` |
| Windows x64 | `d7177e08f67e4ce2ed1596283b68441482023f13a794feb9fa6b917dbbc12401` |

本仓库发布双端软件包、教程、公开示例、公告和校验文件。
