# 倒车姿态助手 / ATS Reverse Posture Assistant

[下载 / Downloads](https://github.com/yyysheng/ATSmods/releases/tag/reverse-trajectory-predictor-v1.62.3.2) · [工坊 / Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3792042919) · [许可范围 / Licensing](LICENSE) · [B1-NC](licenses/Source-Available-B1-NC.txt) · [文件清单 / Scope](LICENSE_SCOPE.json) · [联系 / Issues](https://github.com/yyysheng/ATSmods/issues)

© 2026 yyysheng（幽笙）。允许个人非商业使用、源码审查、私下编译和自用修改，欢迎分享官方链接。除法律或已有授权另有允许，商用或对外分发 B1-NC 所列运行时和安装器的受限部分及对应编译内容，均须事先取得书面许可。免费转载、改名移植、修改后公开发布和整合包同样受限。历史 MIT 授权、第三方权利和平台权限保留。游戏资源不适用本代码许可。

© 2026 yyysheng (幽笙). Personal noncommercial use, inspection and private builds and modifications are welcome. Please share official links. Commercial use or redistribution of the runtime and installer portions covered by B1-NC, including compiled copies, requires prior written permission unless otherwise authorized by law or license. This includes free reuploads, renamed ports, modified releases and bundles. Existing MIT grants, third-party rights and platform permissions remain intact. Game assets are outside this code license.

**yyysheng · 1.62.3.2 · ATS Steam Windows x64**

仅适配游戏 1.62.3.2（25ba9cb527ff）。倒挡显示蓝色牵引车和橙色挂车轨迹，预测距离 5 米。无需安装挂件。轨迹根据车辆运动估计，不检测墙体或障碍物。

仅适用于卡车及第一节挂车，保留 Road Trip 乘用车过滤。

## 安装或更新

1. 退出游戏，备份存档。下载来源请核对 [GitHub Releases](https://github.com/yyysheng/ATSmods/releases/tag/reverse-trajectory-predictor-v1.62.3.2) 与[工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3792042919)。核对外部 SHA256SUMS.txt 中的压缩包哈希，完整解压，勿直接在 ZIP 内运行。
2. 只选一种安装包。**Full** 含 DLL 和本地 .scs。**Runtime_for_Workshop** 只安装 DLL，需要另行订阅同版本工坊资源。
3. 双击 **Install-Update.cmd**。青色是进度，黄色是待处理项或提醒，绿色表示成功，红色说明失败。确认游戏和文档路径后输入 Y。备份路径显示在窗口中，操作结束后按键关闭。
4. 进入模组管理器，只启用一种资源来源。工坊用户请停用本地副本。Full 版更新后如文件名变化，请重新选择新版本。

如果 Windows 限制脚本运行，直接手动安装即可。无需关闭杀毒软件、更改系统策略或安装证书。

## 覆盖、修复与卸载

| 入口 | 行为 |
|---|---|
| Install-Update.cmd | 新装或覆盖旧文件，哈希相同则跳过。 |
| Reinstall.cmd | 备份后强制覆盖，即使版本和哈希相同也重新写入。 |
| Uninstall.cmd | 备份后移除匹配本包的文件，遇到其他版本或改过的文件会停下。 |

Full 升级会尽量保留已有资源包文件名，以维持存档引用。文件名中的 1.61 可能是旧标识，以模组管理器中的版本号为准。多份旧包只保留一个，其余移到备份目录。两种安装方式均将旧安装器放在 bin/win_x64/ 下的同名 DLL 移到备份，实际运行的 DLL 位于 plugins/。工坊资源由 Steam 管理。

## 手动安装

- 将 runtime/ATSReverseTrajectoryRuntime.dll 复制到游戏根目录的 bin/win_x64/plugins/。替换前把旧文件备份到游戏外。
- Full 版另将 mod/ 下的 .scs 复制到文档/American Truck Simulator/mod/，把旧版同名系列 .scs 备份到 mod 外。工坊版跳过这一步。
- 脚本检测到游戏目录错误时可在解压目录用 PowerShell 运行下列预览。确认后去掉 -Preview 重新运行。DocumentsRoot 指向“文档”目录。

```powershell
.\installer\Setup.ps1 -GameRoot 'D:\SteamLibrary\steamapps\common\American Truck Simulator' -DocumentsRoot ([Environment]::GetFolderPath('MyDocuments')) -Preview
```

若旧版还在 bin/win_x64/ 留有同名 DLL，手动安装时请先将它移到游戏目录外。

文件属性中作者为 yyysheng。DLL 未签名。参阅 [安全及校验](SECURITY.md) 和 [卸载与恢复](UNINSTALL.md)。

## English

For ATS 1.62.3.2 Steam Windows x64 only. Blue tractor and orange trailer lines predict 5 m in reverse. For trucks and the first trailer. Road Trip cars are filtered out. No accessory is required. The lines cannot detect obstacles.

Close ATS, back up profiles, compare the ZIP digest against the published SHA256SUMS.txt, and extract everything. Use only one package. Full includes a local .scs. Runtime_for_Workshop needs the matching Steam subscription. Run **Install-Update.cmd**, review paths and changes, and type Y to proceed. Cyan shows steps, yellow lists actions, green indicates success and red indicates failure. The window stays open until a key is pressed. Enable only your chosen mod source.

**Install-Update.cmd** backs up and overwrites existing files, skipping identical copies. **Reinstall.cmd** replaces even identical files after backup. Full preserves a recognized legacy resource filename where possible and archives older duplicates. A 1.61 filename may contain the current version. Both packages archive a stray legacy DLL beside amtrucks.exe. The active copy belongs in plugins/. Workshop runtime leaves local resources alone. **Uninstall.cmd** removes matching copies only.

For manual setup, back up previous copies outside the live folders. Move any old copy next to amtrucks.exe outside the game. Copy the DLL from runtime/ to the game's bin/win_x64/plugins/ folder. For Full also copy the .scs from mod/ to Documents/American Truck Simulator/mod/. If scripts are blocked, use manual setup. Do not disable security software or import certificates. This DLL is unsigned. See SECURITY.md and UNINSTALL.md.
