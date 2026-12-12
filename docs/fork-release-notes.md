# Nodus 0.25.5

新增生产预检、语言包管理和 DWG 文件支持，改进后台保存、渐变油墨取样、PDF 栅格图像处理与原生文档压缩。

本版合入 [上游 vectorcraft](https://github.com/storytold/vectorcraft/commit/fdc42f4acd2a6a001038370d5b6a5a7b46e03b75)，保留色带图标和三色共用标志，更新简体和繁体中文。界面可自动跟随系统语言，也可在设置中指定。本项目为独立维护的 Apple Silicon 版本，原作者与贡献者的署名和许可随包提供。

修复新版 macOS 预装苹方字体的查找路径。中英文界面优先使用 Mac 自带的 SF 和苹方（简体 SC、繁体 TC），苹方不可用时优先使用对应地区的系统黑体，再回退到随包的 Noto Sans CJK。文档字体和导出排版保持原样。

## 手动升级

1. 下载 `nodus-0.25.5-macos-aarch64.dmg` 和 `SHA256SUMS.txt`，在下载目录运行 `shasum -a 256 nodus-0.25.5-macos-aarch64.dmg`，核对同名文件的摘要。
2. 保存文档并退出 Nodus。打开 DMG，将 Nodus.app 拖入“应用程序”，确认替换旧版，再推出磁盘映像。
3. 从“应用程序”启动，打开“关于”核对 0.25.5。本版本采用 ad-hoc 签名，未经 Apple 公证。若系统拦截，请先确认下载来源和摘要，再按 macOS“系统设置 → 隐私与安全性”中的提示选择“仍要打开”。

旧版安装器会核验上游 Apple Team ID，无法用它自动替换此独立签名包。更新检查和源代码均指向 [本分支](https://github.com/frangled123/vectorcraft/tree/macos-arm64)。保留原有文档格式和 `vectorcraft-cli` 命令。
