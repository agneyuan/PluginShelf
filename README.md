<div align="center">
  <img src="shelf.png" width="88" alt="PluginShelf">
  <h1>PluginShelf</h1>
  <p><strong>管理本机音频插件，对比 Windows 与 Mac 上的插件库。</strong></p>
  <p>
    <a href="https://github.com/agneyuan/PluginShelf/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/agneyuan/PluginShelf?label=release&amp;color=278265"></a>
    <a href="https://github.com/agneyuan/PluginShelf/releases"><img alt="Total asset downloads" src="https://img.shields.io/github/downloads/agneyuan/PluginShelf/total?color=3679ab"></a>
    <img alt="Windows x64 and macOS" src="https://img.shields.io/badge/platform-Windows%20x64%20%7C%20macOS-475569">
  </p>
  <p>简体中文 · <a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="https://github.com/agneyuan/PluginShelf/releases/latest">更新日志</a> &nbsp;·&nbsp; <a href="https://github.com/agneyuan/PluginShelf/issues">问题反馈</a></p>
</div>

换电脑前，先导出一份插件清单。在新电脑上拖入清单，就能看到缺了哪些插件、哪些只缺某种格式，以及哪些版本不同。日常也可以直接查插件的安装位置，无需打开 DAW。

## 下载最新正式版

| 平台 | 下载 | 安装与升级 |
| --- | --- | --- |
| Windows x64 安装版 | [PluginShelf-Setup.exe](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-Setup.exe) | 日常使用推荐。退出旧版后运行安装向导，可覆盖升级。 |
| Windows x64 便携版 | [PluginShelf-Portable.zip](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-Portable.zip) | 完整解压到可写目录，运行 `PluginShelf.exe`。升级时保留 `Data` 文件夹。 |
| Mac · Apple 芯片（M 系列） | [PluginShelf-arm64.dmg](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-arm64.dmg) | 打开 DMG，将应用拖入「应用程序」。升级时先退出，再替换原应用。 |
| Mac · Intel | [PluginShelf-intel.dmg](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-intel.dmg) | 安装方式同上。在「关于本机」查看处理器类型。 |

无需另装 Python。可用 [SHA256SUMS.txt](https://github.com/agneyuan/PluginShelf/releases/latest/download/SHA256SUMS.txt) 核对下载文件。当前发行包没有 Windows 发行签名或 Apple Developer ID 签名，也未经过 Apple 公证，系统可能提示风险或阻止启动。

![PluginShelf 0.2.4 Studio 界面：展示插件库列表、60 套扁平硬件面板与右侧详情](images/studio-0.2.4.png)

*界面为真实运行截图，下载包不含任何音频插件。*

## 0.2.7 新功能

- **按格式与版本精准搁置、恢复和移除**　搁置、恢复和移入回收站/废纸篓均支持按具体格式、版本与路径单选、多选或全选，确认前清晰核对将移动的文件，不影响同款插件的其余副本；详情页与「更多操作」菜单均提供移除入口。
- **已安装格式一键定位文件夹**　点击右侧详情「已安装格式」条目右侧的文件夹图标，可直接在 Finder（Mac）或文件资源管理器（Windows）中定位对应插件文件。
- **拖拽整列跟随与分隔线对齐**　表头拖拽调列序时，下方整列数据随半透明表头同步跟手移动，修正中英文标题留白与列宽分隔线居中对齐，并统一最低列宽下限。
- **更清爽的侧边栏与详情排版**　左侧栏「插件类型」自动隐藏数量为 0 的空类型并同步更新统计，移除冗余调色板图标，对齐详情行内边距并统一各弹窗关闭按钮悬停样式。
- **延续全原生 Studio 体验**　单窗口 Studio 集成中英文实时切换、60 套超扁平硬件面板、音源与效果器严格隔离、三套等尺寸主题、虚拟滚动、跨电脑对比、扫描报告与本地配置备份恢复。

## 浏览和整理插件库

- **按款查看**　同款插件的多个格式和副本合并显示。点击插件即可在右侧详情核对每份文件的版本、架构、大小与路径，点右侧文件夹图标直接定位到系统目录，也可以收藏常用插件。
- **识别厂商**　文件信息不全时，PluginShelf 会在本机参考其他格式的同款插件、插件标识和版权信息。带 `≈` 的厂商名称是推断结果，可手动修正。
- **跨电脑对比**　按插件、格式、版本或收藏核对两台电脑的差异。搁置的副本不参与当前安装对比。
- **精准搁置与移除**　支持按格式或具体版本将指定副本移入 `_unused` 搁置目录或送入系统回收站/废纸篓，随时可放回原处。递归扫描子目录的宿主仍可能识别搁置目录中的插件。

**支持格式**　Windows 和 macOS 均支持 VST3、VST2、AAX、CLAP。macOS 还支持 AU（Audio Units）。

> [!IMPORTANT]
> 整理前请关闭 DAW、核对路径并备份。标有「共享」的多款产品共用一个文件，即使只选中其中一款，搁置、放回或移除也会影响整组。收藏和厂商修正同样由整组共享。

## 第一次使用

1. **扫描**　首次启动会扫描常见目录。自定义路径可在「文件夹」中添加。升级或添加目录后按 `F5` 重新扫描，Mac 也可用 `⌘R`。
2. **查找与归类**　按 `Ctrl+K` / `⌘K`（或 `Ctrl+F` / `⌘F`）搜索插件名、厂商或类型；按格式筛选，点击插件在右侧查看详情与路径，或直接拖拽到左侧栏归类。
3. **换机核对**　在原电脑的「对比」页导出 JSON 清单，在另一台电脑的「对比」页拖入。清单只用于核对，不会复制插件或转移授权。

## 常见问题

**为什么各格式的数量加起来比插件总数多？**

例如同一款压缩器装了 VST3 和 AAX，总览计 1 款，两个格式各计 1 款。反过来，一个共享文件里能识别出多款产品时，每款都可以单独搜索和对比，磁盘占用只计算一次。

**扫描会运行插件吗？**

常规扫描只读取文件，不运行插件，也不依赖 DAW 缓存。若信息仍有缺失，可在「设置 → 补全插件信息」中核对可信目录并授权本次加载。该操作会在子进程中运行信息不全的 VST3 和 CLAP 插件。子进程具有你的用户权限，请确认目录及子目录中的插件均可信。

**便携版如何保留设置？**

保留整个 `Data` 文件夹，更新时完整解压新版并保留随包提供的 `_internal` 和 `portable.ini`。便携版使用独立配置。安装版和 Mac 版首次使用新数据目录时会复制旧版数据，原件保留。

**可以用它安装、激活或卸载插件吗？**

插件的安装、授权和完整卸载请使用厂商工具。仅移除插件文件可能导致旧工程找不到插件，其他组件仍会保留。

## 问题反馈

这里是 PluginShelf 的官方下载与反馈仓库。欢迎在 [Issues](https://github.com/agneyuan/PluginShelf/issues) 提交建议或报告问题。请附上软件版本、操作系统、插件格式和复现步骤，截图前请遮住个人路径与授权信息。
