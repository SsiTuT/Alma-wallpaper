# Alma-wallpaper · 棱镜

为 Windows 桌面版 Alma 添加本地图片和 MP4 动态壁纸，支持深浅主题、分区强度和清晰阅读模式。插件在 Alma 中显示为 **Alma Prism · 棱镜**。

**3.0.0-beta.8 · Windows 测试版**　动态视频通过独立的透明窗口覆盖 Alma，强度过高可能影响文字颜色。清晰阅读模式下，棱镜主题可在聊天区域使用原生静帧，两侧继续播放视频。当前版本不支持在文字下方连续播放原生视频。

## 安装

1. 在 GitHub 点击 **Code → Download ZIP**，解压后找到含有 manifest.json 的目录。
2. 如果已安装旧版，先停止动态层、还原主题并禁用旧版，将旧插件目录备份到插件目录之外。
3. 把该目录放到 %USERPROFILE%\.config\alma\plugins\alma-prism，确认 manifest.json 直接位于 alma-prism 下，避免多套一层文件夹。
4. 在 Alma 设置的插件页刷新并启用棱镜。点击输入栏的棱镜图标，先试试内置极光或本地图片，再选择视频。

无需 Steam 即可使用本地图库。安装了 Wallpaper Engine 时，插件会读取 Steam 注册表路径和 libraryfolders.vdf，选择首个包含数字项目目录的工坊库。仓库不含工坊作品、用户设置或个人壁纸。

## 调整与卸载

- 阅读时可降低中间区域的视频强度，或打开清晰阅读。侧栏收起或改宽后，可能需要手动校准分区宽度。
- 卸载前，先停止动态层并还原原有外观，再禁用插件。
- 遇到黑屏时先确认 Windows 能解码所选 MP4。图片处理依赖 Alma 默认安装目录下的 sharp，截帧和转码需要 PATH 中可用的 ffmpeg.exe。

## 运行环境与权限

依赖 Windows WPF 和系统视频解码器。插件会读写主题设置，访问本机 Alma 服务，读取所选媒体和工坊目录，管理插件存储中的图片与缓存。它会调用注册表查询工具、PowerShell、媒体工具和随附的 PrismLayer.exe。启用前请审阅权限及源码。

## 从源码构建

在仓库根目录使用 PowerShell 和 Bun 构建入口。播放器源码见 PrismLayer.cs。

```powershell
bun build main.ts --target node --format esm --external electron --external zod --outfile main.js
```

本版已在一台 Windows 电脑上进行隔离插件测试和独立播放器测试。尚未完成跨机器安装验证或 Alma 插件市场审核。
