# 浮光 · 公开成品仓库

Windows + Android 双端第三方短剧 / 短视频客户端「浮光」的公开成品仓库，仅分发安装包与校验文件。

## 最新版本：Windows v0.0.3 / Android v0.0.2（2027-01-01）

| 平台 | 版本 | 下载 | 说明 |
| --- | --- | --- | --- |
| Windows x64 单文件版 | 0.0.3 | [fuguang-v0.0.3-win-x64.exe](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.3-win-x64/fuguang-v0.0.3-win-x64.exe) | 免安装单文件 exe，运行目录需能访问 ffmpeg 或使用安装版 |
| Windows x64 安装版 | 0.0.3 | [fuguang-v0.0.3-win-x64-setup.exe](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.3-win-x64/fuguang-v0.0.3-win-x64-setup.exe) | 默认安装到 `D:\Program Files\浮光`，随包附带 ffmpeg.exe |
| Android arm64 | 0.0.2 | [fuguang-v0.0.2-android-arm64.apk](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.2-android-arm64/fuguang-v0.0.2-android-arm64.apk) | 包名 `dev.zqan.fuguang`，Android 7.0+（minSdk 24），arm64-v8a |

GitHub 原始直链（明文）：

- Windows 单文件：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.3-win-x64/fuguang-v0.0.3-win-x64.exe>
- Windows 安装版：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.3-win-x64/fuguang-v0.0.3-win-x64-setup.exe>
- Android：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.2-android-arm64/fuguang-v0.0.2-android-arm64.apk>

校验值见对应 Release 的 `.sha256` 附件。

## 本版更新

- **Windows 0.0.3**：桌面版手机模式支持横版视频自动等比缩放（横版视频完整显示不裁切，竖版视频继续铺满窗口）

- **新增站源**：抖音、B站、人人视频、聚合直播、喜马拉雅，共 11 个站源入口；福利固定排在最后
- **站源登录**：新增 B站扫码 / Cookie 登录、抖音 Cookie 登录、喜马拉雅 Cookie 登录，「我的」页新增站源登录卡片
- **红果分类**：红果「全部」展示全量分类，筛选面板默认折叠，滚动到底自动加载
- **播放修复**：星芽 ffmpeg 自动查找兜底；抖音首页并行加载与缓存提速；B站 WBI 签名与流式代理播放；人人视频详情/播放提速与过滤
- **电脑播放页**：新增「← 返回」按钮
- **观看记录**：本机观看记录新增封面缩略图；福利记录隐藏、福利页已看变色
- **既有能力**：多站源自动换源、首页红果 / 河马 / 西饭混合个性化推荐、红果扫码云同步与弹幕、离线下载、手机模式满屏与整体返回、后台自动暂停、播放快捷键

## 说明

未购买商业代码签名证书，Windows 安装包首次运行可能出现 SmartScreen 提示，属正常现象，可点「更多信息 → 仍要运行」。软件仅自用与学习，不提供、不存储任何视频内容。