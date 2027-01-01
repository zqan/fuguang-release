# 浮光 · 公开成品仓库

Windows + Android 双端第三方短剧 / 短视频客户端「浮光」的公开成品仓库，仅分发安装包与校验文件。

## 最新版本 v0.0.1（2027-01-01）

| 平台 | 版本 | 下载 | 说明 |
| --- | --- | --- | --- |
| Windows x64 安装版 | 0.0.1 | [fuguang-v0.0.1-win-x64-setup.exe](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.1-win-x64/fuguang-v0.0.1-win-x64-setup.exe) | 用户级安装到 `%LOCALAPPDATA%\Programs\浮光`，无需管理员权限；随包附带 ffmpeg.exe |
| Android arm64 | 0.0.1 | [fuguang-v0.0.1-android-arm64.apk](https://ghproxy.io/https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.1-android-arm64/fuguang-v0.0.1-android-arm64.apk) | 包名 `dev.zqan.fuguang`，Android 7.0+（minSdk 24），arm64-v8a |

GitHub 原始直链（明文）：

- Windows：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.1-win-x64/fuguang-v0.0.1-win-x64-setup.exe>
- Android：<https://github.com/zqan/fuguang-release/releases/download/fuguang-0.0.1-android-arm64/fuguang-v0.0.1-android-arm64.apk>

校验值见对应 Release 的 `.sha256` 附件。

## 本版功能

- **多站源聚合**：红果、西饭、河马、七猫、星芽、福利（密码保护）；首页「全部」为五源混合个性化推荐，福利只在自己的页面展示
- **自动换源**：当前站源锁定、付费或取流失败时自动匹配同剧同集其他站源继续播放
- **账号与弹幕**：红果扫码登录、云端追剧与观看记录海报瀑布流、弹幕开关（仅红果源）；福利记录隐藏，福利页已看剧集变色
- **离线与缓存**：离线下载队列、当前集就绪自动预缓存下一集、离开播放页自动清理播放缓存、Windows 退出自动清理 WebView 缓存且无 cmd 黑窗
- **手机模式**：桌面 9:16 竖屏窗口满屏播放；安卓沉浸式全屏隐藏系统栏、顶部返回键与系统返回键整体返回；离开手机模式继续播放
- **播放体验**：退到后台自动暂停；播放页按钮顺序为「弹幕 / 上一集 / 下载本集 / 下一集」；列表滑到底自动加载
- **福利密码**：启动密码验证采用 SHA-256 密文（密钥藏于图标），兼容安卓与 Windows 中文输入法

## 说明

未购买商业代码签名证书，Windows 安装包首次运行可能出现 SmartScreen 提示，属正常现象，可点「更多信息 → 仍要运行」。软件仅自用与学习，不提供、不存储任何视频内容。
