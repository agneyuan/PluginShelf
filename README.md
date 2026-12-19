<div align="center">
  <img src="shelf.png" width="96" alt="PluginShelf 图标">

  <h1>PluginShelf</h1>

  <p><strong>为音乐制作人打造的跨平台音频插件管理工具</strong></p>
  <p>Scan, organize and compare your audio plugin libraries.</p>
  <p>Windows x64 · macOS Apple Silicon · macOS Intel</p>

  <p>
    <a href="https://github.com/agneyuan/PluginShelf/releases">正式版本 / Releases</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/agneyuan/PluginShelf/issues">问题反馈 / Issues</a>
  </p>
</div>

## 关于 PluginShelf

此仓库是 PluginShelf 的官方软件下载与问题反馈仓库，不包含软件开发源码。

当电脑上安装了大量 VST、AU、AAX 和 CLAP 插件时，逐个寻找插件文件、检查版本、清理重复格式，或者在更换电脑时核对缺少的插件，都很耗费时间。

PluginShelf 将这些工作集中在一个独立的桌面应用中。无需打开 DAW，即可浏览和管理本机已安装的音频插件，并对比 Windows 与 macOS 电脑之间的插件库。

## 主要功能

| 功能 | 说明 |
| --- | --- |
| 插件扫描 | 自动扫描常见插件目录，也可添加自定义扫描路径。 |
| 插件库 | 在主页快速搜索，查看插件名称、厂商、版本、格式、架构、日期、大小及文件路径；按关键词搜索、分类和排序。 |
| 厂商管理 | 按厂商集中浏览插件；同一插件的不同格式和版本可合并查看，也可手动修正厂商名称。 |
| 统计与收藏 | 查看插件数量、格式分布、厂商分布和磁盘占用，收藏常用插件。 |
| 暂时停用与恢复 | 将插件文件移入旁边的 `_unused` 目录，之后可将其恢复到原位置。 |
| 批量整理 | 多选插件或同一插件的多个格式进行处理；移除时将文件送入系统回收站或废纸篓。 |
| 跨电脑对比 | 导出本机插件清单为 JSON，在另一台电脑导入或直接拖入清单，对比缺失插件、缺失格式、版本差异及双方共有的插件。 |
| 个性化 | 简体中文 / English、浅色与深色主题、自定义界面颜色及列表密度。 |

## 支持的插件格式

| 插件格式 | Windows | macOS |
| --- | :---: | :---: |
| VST3 | ✓ | ✓ |
| VST2 | ✓ | ✓ |
| AAX | ✓ | ✓ |
| CLAP | ✓ | ✓ |
| AU (Audio Units) | — | ✓ |

> PluginShelf 管理的是已安装的插件文件，并非音频插件宿主或厂商安装管理器。不提供插件本体、授权激活或自动安装功能。部分插件未提供完整的文件元数据，因此可能无法识别厂商或版本。

## 下载与使用

**[下载最新正式版本 / Latest release](https://github.com/agneyuan/PluginShelf/releases/latest)**

当前已发布版本：[PluginShelf 0.0.13](https://github.com/agneyuan/PluginShelf/releases/tag/v0.0.13)。

| 平台 | 下载文件 | 使用方式 |
| --- | --- | --- |
| Windows x64 | [PluginShelf-windows-x64.zip](https://github.com/agneyuan/PluginShelf/releases/download/v0.0.13/PluginShelf-windows-x64.zip) | 解压整个目录，保留 `_internal`，运行 `PluginShelf.exe` |
| macOS Apple Silicon（M 系列） | [PluginShelf-macos-arm64.zip](https://github.com/agneyuan/PluginShelf/releases/download/v0.0.13/PluginShelf-macos-arm64.zip) | 解压，将 `PluginShelf.app` 放到应用程序目录 |
| macOS Intel | [PluginShelf-macos-intel.zip](https://github.com/agneyuan/PluginShelf/releases/download/v0.0.13/PluginShelf-macos-intel.zip) | 解压，将 `PluginShelf.app` 放到应用程序目录 |

已打包版本无需另外安装 Python。首次启动时不会附带任何用户的插件、扫描缓存或设置，请扫描自己电脑的插件目录。

从 0.0.13 开始，下载文件和应用名称不再包含版本号；应用内仍显示实际版本。macOS 建议始终在 `/Applications/PluginShelf.app` 原位置覆盖升级。

### 首次使用

1. 启动 PluginShelf，扫描电脑上的音频插件。
2. 在「主页」「插件」或「厂商」页面浏览，使用搜索和格式筛选定位目标插件。
3. 如有非标准安装路径，在「文件夹」页面添加目录并重新扫描。
4. 如需核对另一台电脑的插件，在「对比」页面导出 JSON 清单，再到目标电脑导入并对比。

**注意：** 停用和移除属于实际文件操作，可能影响 DAW 工程中使用的插件。操作前请关闭 DAW，确认所选插件，并在必要时保留备份。移除插件文件不等同于完整卸载厂商软件。macOS 当前发布包可能尚未经过 Apple 公证，Windows 当前发布包未配置 Authenticode 签名，系统可能显示安全提示。

## 问题反馈

发现 Bug 或有新功能建议，欢迎在 [Issues](https://github.com/agneyuan/PluginShelf/issues) 反馈。建议附上 PluginShelf 版本、操作系统、插件格式、复现步骤及相关截图。
