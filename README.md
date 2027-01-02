# 浮光 · 公开成品仓库

Windows + Android 双端第三方短剧 / 短视频客户端「浮光」的公开成品仓库，仅分发安装包与校验文件。

## 最新版本：Windows v0.0.8 / Android v0.0.7（2027-01-02）

| 平台 | 版本 | 下载 | 说明 |
| --- | --- | --- | --- |
| Windows x64 单文件版 | 0.0.8 | [fuguang-v0.0.8-win-x64.exe](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.8-win-x64/fuguang-v0.0.8-win-x64.exe) | 免安装单文件 exe，运行目录需能访问 ffmpeg 或使用安装版；支持自动更新（自替换重启） |
| Windows x64 安装版 | 0.0.8 | [fuguang-v0.0.8-win-x64-setup.exe](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.8-win-x64/fuguang-v0.0.8-win-x64-setup.exe) | 默认安装到 `D:\Program Files\浮光`，随包附带 ffmpeg.exe；支持自动更新（静默升级并重启） |
| Android arm64 | 0.0.7 | [fuguang-v0.0.7-android-arm64.apk](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.7-android-arm64/fuguang-v0.0.7-android-arm64.apk) | 包名 `dev.zqan.fuguang`，versionCode 7，Android 7.0+（minSdk 24），arm64-v8a；支持自动更新（下载后调系统安装） |

GitHub 原始直链（明文）：

- Windows 单文件：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.8-win-x64/fuguang-v0.0.8-win-x64.exe>
- Windows 安装版：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.8-win-x64/fuguang-v0.0.8-win-x64-setup.exe>
- Android：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.7-android-arm64/fuguang-v0.0.7-android-arm64.apk>

校验值见对应 Release 的 `.sha256` 附件。

## 本版更新

- **手机模式左右旋转 90°**（Windows 0.0.8 / Android 0.0.7）：
  - 播放页手机模式右上角新增左旋 90° / 右旋 90° 两枚悬浮按钮，每点按一次按 0/90/180/270° 循环旋转
  - Windows：竖屏保持 432×768 窗口，旋转横屏自动切换为 768×432 并完整等比显示画面不裁切，180° 整屏翻转；返回退出手机模式恢复原窗口尺寸、位置与正常布局
  - Android：横屏自动锁定方向并进入无系统栏真全屏（隐藏状态栏与导航栏、画面铺满含挖孔区）；退出手机模式恢复系统默认方向、系统栏与正常布局
- **12 站源与联合推荐**（Windows 0.0.7 / Android 0.0.6 起）：
  - 站源包含红果、番茄短剧、番茄畅听、西饭、河马、七猫、星芽、抖音、B站、人人视频、聚合直播、喜马拉雅
  - 播放页「联合推荐」聚合 B站拆分视频同主题 / 同 UP 主片段，并跨站推荐喜马拉雅、人人、抖音、红果、番茄等同主题内容
  - 登录态持久化原子写入加固；桌面端支持官方网页账号 / 密码 / 手机号登录（红果、B站、抖音、喜马拉雅），保留扫码与 Cookie 登录
  - 修复番茄短剧详情偶发空响应；顶部搜索栏与站源菜单整体吸顶固定
- **双端自动更新**（Windows 0.0.4 / Android 0.0.3 起）：
  - 启动 1.5 秒后静默检查更新，更新清单按 GitHub Pages → ghproxy 代理 → GitHub 直连三级回退
  - 「我的」页更新卡片显示当前版本、更新说明、下载进度与检查更新 / 立即更新 / 安装更新 / 重试按钮；下载流式写入并校验大小与 SHA-256 后安装
  - Windows 安装版静默运行安装程序并自动重启，单文件版等旧进程退出后覆盖自身并按原参数重启；Android 下载 APK 后调用系统安装界面
- **既有的播放与内容能力**：本机观看记录断点续播与封面、B站官方 CDN 优先与共享媒体代理连接、首页混合推荐、红果全量分类（筛选默认折叠、滚动自动加载）、离线下载与预缓存下一集、自动换源、云同步与弹幕、手机模式满屏与整体返回、后台自动暂停、电脑播放页返回按钮与播放快捷键

## 说明

未购买商业代码签名证书，Windows 安装包首次运行可能出现 SmartScreen 提示，属正常现象，可点「更多信息 → 仍要运行」。软件仅自用与学习，不提供、不存储任何视频内容。