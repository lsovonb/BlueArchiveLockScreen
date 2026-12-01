# 蔚蓝档案锁屏动画

macOS 锁屏动画工具。可先预览一次，或开启后台覆盖，在系统锁屏时显示动态海面和居中的时钟。锁屏和解锁仍由 macOS 处理。

## 安装

适用于支持 Metal 的 macOS 13 或更新版本。安装包支持 Apple Silicon 和 Intel。从 [Releases](../../releases) 下载 DMG，将应用拖进「应用程序」。第一次打开时，可以选择开启后台运行，也可以跳过授权直接预览。DMG 使用本地签名，尚未通过 Apple 公证。

## 构建

安装 Xcode 命令行工具和 CMake 3.21 或更新版本，再在源码目录运行：

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
open build/BlueArchiveControl.app
```

公开版不附带游戏素材。锁屏覆盖依赖 macOS 私有接口，系统更新可能影响兼容性。第三方署名在源码包的 `Docs/ThirdParty.md`。
