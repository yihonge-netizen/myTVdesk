# myTVdesk

Windows 原生轻量工程骨架：aardio + WebView2 + 官方 `mpvPlayer`（libmpv）。

## 运行

1. 使用 aardio IDE 打开 `default.aproj`。
2. 编译并运行 `main.aardio`。
3. 首次运行会加载本地静态前端演示页；未配置媒体源时可切换主题并进入播放演示界面。

## 结构

```text
main.aardio                 主窗口、WebView2、libmpv 窗口合成与 IPC
lib/myTVdesk/player.aardio  项目本地播放器适配层
lib/mpvPlayer/              aardio 官方 mpvPlayer 绑定源码副本
bin/                        外置 libmpv-2.dll 放置目录
res/index.html              零构建多主题前端演示页
default.aproj               aardio 工程与资源嵌入配置
```

## 基线

- WebView2 工程基线参考：`krissss/aardio-webview2-template`
- libmpv 绑定采用项目内的 aardio 官方 `mpvPlayer` 库源码；不再依赖开发机全局库
- 播放器二进制不打入仓库；将所选构建的 `libmpv-2.dll` 放入 `bin/` 后启用播放
- 播放器库和前端不内置任何第三方影视源、解析接口或内容数据

官方 mpvPlayer 库随附 GPLv3 许可证与 NOTICE。随发行版分发播放器二进制时，需核对该构建的许可证并履行对应义务。