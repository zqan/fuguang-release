# 浮光 · 公开成品仓库

Windows + Android 双端第三方短剧 / 短视频客户端「浮光」的公开成品仓库，仅分发安装包与校验文件。

## 最新版本：Windows v0.0.6 / Android v0.0.5（2027-01-01）

| 平台 | 版本 | 下载 | 说明 |
| --- | --- | --- | --- |
| Windows x64 单文件版 | 0.0.6 | [fuguang-v0.0.6-win-x64.exe](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.6-win-x64/fuguang-v0.0.6-win-x64.exe) | 免安装单文件 exe，运行目录需能访问 ffmpeg 或使用安装版；支持自动更新（自替换重启） |
| Windows x64 安装版 | 0.0.6 | [fuguang-v0.0.6-win-x64-setup.exe](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.6-win-x64/fuguang-v0.0.6-win-x64-setup.exe) | 默认安装到 `D:\Program Files\浮光`，随包附带 ffmpeg.exe；支持自动更新（静默升级并重启） |
| Android arm64 | 0.0.5 | [fuguang-v0.0.5-android-arm64.apk](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.5-android-arm64/fuguang-v0.0.5-android-arm64.apk) | 包名 `dev.zqan.fuguang`，versionCode 5，Android 7.0+（minSdk 24），arm64-v8a；支持自动更新（下载后调系统安装） |

GitHub 原始直链（明文）：

- Windows 单文件：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.6-win-x64/fuguang-v0.0.6-win-x64.exe>
- Windows 安装版：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.6-win-x64/fuguang-v0.0.6-win-x64-setup.exe>
- Android：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.5-android-arm64/fuguang-v0.0.5-android-arm64.apk>

校验值见对应 Release 的 `.sha256` 附件。

## 本版更新

- **本机观看记录断点续播**（Windows 0.0.6 / Android 0.0.5）：
  - 打开本机观看记录中的条目会自动从上次播放位置继续，并提示「已从 mm:ss 继续播放」
  - 距结尾 3 秒内视为已看完，从头播放；「我的」页记录进度以 `mm:ss / mm:ss` 显示
  - 支持直连 MP4、红果安卓明文 MP4 与 HLS（hls.js / 原生 HLS）
- **B站播放卡顿修复**（Windows 0.0.5 / Android 0.0.4 起）：
  - 播放地址汇总主链与备用线路，优先官方 CDN（`*.bilivideo.com` 等），第三方 PCDN 仅作兜底
  - 媒体代理复用连接并增大缓冲，拖进度条与连续播放更稳、减少暂停缓冲
- **双端自动更新**（Windows 0.0.4 / Android 0.0.3 起）：
  - 启动 1.5 秒后静默检查更新，更新清单按 GitHub Pages → ghproxy 代理 → GitHub 直连三级回退
  - 「我的」页更新卡片，显示当前版本、更新说明、下载进度与检查更新 / 立即更新 / 安装更新 / 重试按钮；下载流式写入并校验大小与 SHA-256 后安装
  - Windows 安装版静默运行安装程序并自动重启，单文件版等旧进程退出后覆盖自身并按原参数重启；Android 下载 APK 后调用系统安装界面
- **Windows 0.0.3 起**：桌面版手机模式支持横版视频自动等比缩放（横版视频完整显示不裁切，竖版视频继续铺满窗口）
- **站源**：聚合抖音、B站、人人视频、聚合直播、喜马拉雅等共 10 个站源入口（福利固定排在最后）
- **站源登录**：B站扫码 / Cookie 登录、抖音 Cookie 登录、喜马拉雅 Cookie 登录
- **既有的播放与内容能力**：多站源自动换源、首页红果 / 河马 / 西饭混合个性化推荐、红果全量分类（筛选默认折叠、滚动自动加载）、红果扫码云同步与弹幕、离线下载与预缓存下一集、本机观看记录封面、手机模式满屏与整体返回、后台自动暂停、电脑播放页返回按钮与播放快捷键

## 说明

未购买商业代码签名证书，Windows 安装包首次运行可能出现 SmartScreen 提示，属正常现象，可点「更多信息 → 仍要运行」。软件仅自用与学习，不提供、不存储任何视频内容。
