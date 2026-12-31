<div align="center">
  <img src="shelf.png" width="88" alt="PluginShelf">
  <h1>PluginShelf</h1>
  <p><strong>Organize your audio plugins and compare libraries across Windows and Mac.</strong></p>
  <p>
    <a href="https://github.com/agneyuan/PluginShelf/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/agneyuan/PluginShelf?label=release&amp;color=278265"></a>
    <a href="https://github.com/agneyuan/PluginShelf/releases"><img alt="Total asset downloads" src="https://img.shields.io/github/downloads/agneyuan/PluginShelf/total?color=3679ab"></a>
    <img alt="Windows x64 and macOS" src="https://img.shields.io/badge/platform-Windows%20x64%20%7C%20macOS-475569">
  </p>
  <p><a href="README.md">简体中文</a> · English &nbsp;·&nbsp; <a href="https://github.com/agneyuan/PluginShelf/releases/latest">Release notes</a> &nbsp;·&nbsp; <a href="https://github.com/agneyuan/PluginShelf/issues">Issues</a></p>
</div>

Moving a session to another computer? Export a plugin list, then import it in PluginShelf on the second machine. See which plugins are missing, which formats differ and which versions have changed. You can also find an installed file without opening your DAW.

## Download the latest release

| Platform | Download | Install and update |
| --- | --- | --- |
| Windows x64 installer | [PluginShelf-Setup.exe](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-Setup.exe) | Recommended for most users. Quit the app and rerun the installer to update. |
| Windows x64 portable | [PluginShelf-Portable.zip](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-Portable.zip) | Extract to a writable folder and run `PluginShelf.exe`. Keep the `Data` folder when updating. |
| Mac · Apple silicon | [PluginShelf-arm64.dmg](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-arm64.dmg) | Open the DMG and drag the app into Applications. Quit before replacing an older copy. |
| Mac · Intel | [PluginShelf-intel.dmg](https://github.com/agneyuan/PluginShelf/releases/latest/download/PluginShelf-intel.dmg) | Follow the same DMG steps. Check About This Mac for your processor. |

No separate Python installation is needed. Check your download against [SHA256SUMS.txt](https://github.com/agneyuan/PluginShelf/releases/latest/download/SHA256SUMS.txt). Current builds lack Windows publisher and Apple Developer ID signatures and have not been notarized by Apple. Your system may warn you or block startup.

![PluginShelf 0.2.4 Studio interface with hardware faceplates, sidebar filters and inspector](images/studio-0.2.4.png)

*Real desktop app screenshot. No audio plugins are bundled.*

## New in 0.2.13

- **Zero-risk static metadata extraction** reads plugin descriptions (AU `AudioComponents`, `CFBundleGetInfoString`, PE `FileDescription`, CLAP description) and AAX `PageTable` XML full names and parameter IDs during normal scans without executing plugin binaries.
- **Accuracy fixes & cross-format unification** fixes alphabetical tie-breaking and AU cross-domain utility/MIDI overrides, unifies missing vendor aliases, and normalizes edition/abbreviation variants across formats.
- **Upgraded parameter probing & scoring** reads VST3 `IUnitInfo` parameter groups, adds isolated macOS AudioUnit parameter probing (with pre-instantiation bundle verification), preserves trailing-space AU FourCC IDs, and adds confidence-aware scoring.
- **Built-in offline tags & preset clues** bundles a compact offline plugin ID baseline and reads local NKS / `.vstpreset` category tags as low-weight secondary clues—100% offline.

## Explore your library

- **Browse by product.** Click a plugin to inspect the version, architecture, size, and path of each installed copy in the right-hand inspector, click its folder button to reveal the file on disk, or mark favorites.
- **Identify makers.** PluginShelf checks local identifiers, copyright details and other formats of the same plugin. You can correct the maker manually for plugins that do not share a file.
- **Compare computers.** Check products, formats, versions and favorites side by side. A format in use here but set aside on the other computer is marked **Set aside there**.
- **Set aside or remove specific copies.** Select files across one or multiple plugins by format, version and path. Setting a file aside moves it to a `*.PluginShelf-Disabled` folder beside the scan root. Restore it from **Set aside**. Removing an existing file sends it to the system Recycle Bin or Trash.

**Supported formats** include VST3, VST2, AAX and CLAP on both platforms, plus AU (Audio Units) on macOS.

> [!IMPORTANT]
> Close your DAW, check the paths and back up your files first. When several products share a file, moving, restoring or removing it affects the entire group, even when a filter shows only one product. Favorites also apply to the group. You cannot assign separate makers to products in a shared file.

Hosts that scan subfolders may still discover plugins you set aside.

## Quick start

1. **Scan.** PluginShelf checks common locations on first launch. Add custom paths in **Folders**. After an update or a folder change, press `F5` to rescan. On Mac, `⌘R` also works.
2. **Find and organize.** Press `Ctrl+K` / `⌘K` (or `Ctrl+F` / `⌘F`) to search by name, maker or type, filter by format, inspect file details on the right, or drag plugins onto the sidebar to categorize them.
3. **Check another computer.** Export a JSON list from **Compare**, then choose **Import list** in **Compare** on the second computer. The list carries inventory details only. It does not transfer plugins or licenses.

## FAQ

**Why is an uninstalled plugin still listed?**

PluginShelf opens the last saved inventory. Rescan with `F5` or `⌘R` on Mac. If the entry remains, expand the plugin, check the format and path, and select only the missing copy. Choose Remove and proceed only if the confirmation button says **Remove from list**. If a drive is offline or access is denied, reconnect it or restore access before scanning again.

Removing a missing entry also clears its favorite and manual maker correction. PluginShelf does not search for or delete presets or registry entries.

**Why do the format counts add up to more than the total?**

A compressor installed as both VST3 and AAX counts as one product and appears once in each format. Conversely, when PluginShelf recognizes several products in a shared file, you can search and compare each product individually. Disk usage counts the file once.

**Does a scan run plugin code?**

A regular scan reads files without running plugins or relying on DAW caches. For incomplete entries, open **Settings → Fill missing info…** and approve trusted folders for one scan. This loads VST3 and CLAP plugins with missing details in a separate process with your user permissions. Only approve folders whose entire contents, including subfolders, you trust.

**How do I keep my portable settings?**

Keep the entire `Data` folder. Extract the complete update, including its `_internal` folder and `portable.ini`. The portable edition keeps separate settings. The Windows installer edition and Mac app copy existing data when first using a new data location, leaving the originals intact.

**Can I install, activate or uninstall plugins?**

Use the vendor’s tools for installation, licensing and full removal. Removing a plugin file can break existing sessions while leaving other components behind.

## Feedback

This is the official download and support repository for PluginShelf. Share ideas or report bugs in [Issues](https://github.com/agneyuan/PluginShelf/issues). Include your app version, operating system, plugin format and steps to reproduce. Hide personal paths and license details in screenshots.
