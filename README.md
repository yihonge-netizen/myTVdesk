# myTVdesk

Windows 原生轻量工程骨架：aardio + WebView2 + 官方 `mpvPlayer`（libmpv）。

## 运行

1. 使用 aardio IDE 打开 `default.aproj`。
2. 编译并运行 `main.aardio`。
3. 首次运行会加载本地静态前端演示页；可拖动顶栏空白区域移动窗口，使用最大化/还原和关闭按钮，最小化时窗口收至托盘；双击托盘图标可恢复，右键可恢复或退出。未配置媒体源时可浏览推荐、切换分类与主题，并打开影片详情和线路/选集布局；未连接媒体流时不会伪装真实播放。

## 结构

```text
main.aardio                 主窗口、WebView2、libmpv 窗口合成与 IPC
lib/myTVdesk/player.aardio  项目本地播放器适配层
lib/mpvPlayer/              aardio 官方 mpvPlayer 绑定源码副本
bin/                        外置 libmpv-2.dll 放置目录
res/index.html              零构建双视图前端演示页：首页、数据源栏、详情与选集
default.aproj               aardio 工程与资源嵌入配置
THIRD-PARTY-NOTICES.txt     复用的海报图加载兜底逻辑之 MIT 许可
```

## 基线

- WebView2 工程基线参考：`krissss/aardio-webview2-template`
- 无边框窗口桥接与托盘行为参考 aardio 自带的 `examples/WebUI/web.view/frameless.aardio`、`examples/Windows/TrayIcon/tray.aardio`；窗口操作复用 `hitCaption()`、`hitMin()`、`hitMax()`，托盘使用 `win.util.tray`
- libmpv 绑定采用项目内的 aardio 官方 `mpvPlayer` 库源码；不再依赖开发机全局库
- 首页海报网格、详情/选集交互参考 MIT 项目 `hgtuj5688/tvbox-desktop`；海报加载失败时的占位处理基于其 `Poster.tsx` 适配，许可见 `THIRD-PARTY-NOTICES.txt`
- 播放器二进制不打入仓库；将所选构建的 `libmpv-2.dll` 放入 `bin/` 后启用播放
- 播放器库和前端不内置任何第三方影视源、解析接口或内容数据

官方 mpvPlayer 库随附 GPLv3 许可证与 NOTICE。随发行版分发播放器二进制时，需核对该构建的许可证并履行对应义务。