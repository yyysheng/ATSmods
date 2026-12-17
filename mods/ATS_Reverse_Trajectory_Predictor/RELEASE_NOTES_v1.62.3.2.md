# ATS Reverse Posture Assistant v1.62.3.2

**倒车姿态助手 · 仅支持 ATS 1.62.3.2 Steam Windows x64（25ba9cb527ff）**

挂倒挡时，蓝线显示牵引车轨迹，橙线显示挂车轨迹，预测距离为 5 米。暂停时隐藏。轨迹用于估计车辆走向，无法检测障碍物。

## 选择一种安装方式

| 使用方式 | 下载 | 在模组管理器中启用 |
|---|---|---|
| 已订阅[创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3792042919) | [Runtime_for_Workshop](https://github.com/yyysheng/ATSmods/releases/download/reverse-trajectory-predictor-v1.62.3.2/ATS_Reverse_Posture_Assistant_v1.62.3.2_Runtime_for_Workshop.zip) | 仅启用工坊版 |
| 本地独立安装 | [Full](https://github.com/yyysheng/ATSmods/releases/download/reverse-trajectory-predictor-v1.62.3.2/ATS_Reverse_Posture_Assistant_v1.62.3.2_Full.zip) | 仅启用包内的本地 .scs |

**工坊订阅只更新资源，升级时请同步更新 DLL。** 备份存档，退出游戏，对照 [SHA256SUMS.txt](https://github.com/yyysheng/ATSmods/releases/download/reverse-trajectory-predictor-v1.62.3.2/SHA256SUMS.txt) 核对压缩包。完整解压后运行 `Install-Update.cmd`，核对路径及备份清单，再输入 Y。`Reinstall.cmd` 可强制覆盖相同文件。`Workshop_Content.zip` 是工坊资源存档，普通玩家无需下载。

卸载时退出游戏，运行对应安装包的 `Uninstall.cmd`。工坊用户另行退订。只退订或停用资源，插件仍可能加载。脚本受限时可按[手动安装说明](https://github.com/yyysheng/ATSmods/tree/reverse-trajectory-predictor-v1.62.3.2/mods/ATS_Reverse_Trajectory_Predictor#手动安装)复制 DLL，无需关闭安全软件。

## 更新与注意事项

- 使用 MinHook 1.3.4，仅保留车辆绘制和退出清理两处 Hook。启动时检查游戏程序 SHA-256 和相关函数签名，构建不符时保留遥测，停用原生轨迹。
- 移除旧挂件、冗余模型和模型路径跟踪，暂停时复用模型。保留美卡乘用车过滤。安装器支持预览、备份、覆盖更新和卸载。
- 本版 DLL 未签名，在游戏进程内运行。助手和安装器无需账号，不自动下载，不改写磁盘上的游戏主程序或存档。
- 按本版美卡支持的轮位注册 136 个遥测通道，避免旧版启动时的 120 条无效索引错误。升级时安装器会备份旧 DLL，并尽量保留存档引用的资源包名称。

## English

**ATS 1.62.3.2 Steam Windows x64 only (25ba9cb527ff).** In reverse, blue lines show the tractor path and orange lines show the trailer path for the next 5 m. The lines hide when paused and cannot detect obstacles.

- **[Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3792042919) subscribers** need [Runtime_for_Workshop](https://github.com/yyysheng/ATSmods/releases/download/reverse-trajectory-predictor-v1.62.3.2/ATS_Reverse_Posture_Assistant_v1.62.3.2_Runtime_for_Workshop.zip). Steam updates the assets only. Update the DLL separately and disable local copies.
- **Standalone players** need [Full](https://github.com/yyysheng/ATSmods/releases/download/reverse-trajectory-predictor-v1.62.3.2/ATS_Reverse_Posture_Assistant_v1.62.3.2_Full.zip) with the DLL and local .scs. Enable only the local copy. Workshop_Content.zip is provided as an archive of the Workshop assets.
- Back up profiles, close ATS, verify the ZIP against [SHA256SUMS.txt](https://github.com/yyysheng/ATSmods/releases/download/reverse-trajectory-predictor-v1.62.3.2/SHA256SUMS.txt) and extract it fully. Run `Install-Update.cmd`, review the paths and backups, then type Y. `Reinstall.cmd` forces replacement. To remove the DLL, close ATS and run `Uninstall.cmd` from the matching package. Unsubscribe separately.
- MinHook 1.3.4 uses two in-memory hooks for drawing and exit cleanup. Executable or signature mismatches leave telemetry only. The release removes the experimental accessory, unused models and model tracing. Pauses retain the model pool. Road Trip cars are filtered out.
- The unsigned DLL runs inside ATS. The mod and installer require no login or automatic downloads and do not rewrite the game EXE or saves. If scripts are blocked, use [manual installation](https://github.com/yyysheng/ATSmods/tree/reverse-trajectory-predictor-v1.62.3.2/mods/ATS_Reverse_Trajectory_Predictor#english).
- Register 136 wheel channels for this ATS build to avoid 120 invalid-index errors on startup. Setup backs up legacy DLLs and preserves a recognized local resource name where possible.

## 许可与支持 / Rights and support

© 2026 yyysheng（幽笙）。允许个人非商业使用、源码审查、私下编译和自用修改，欢迎分享官方链接。除法律或已有授权另有允许，商用或对外分发 B1-NC 所列运行时和安装器的受限部分及对应编译内容，均须事先取得书面许可。免费转载、改名移植、修改后公开发布和整合包同样受限。历史 MIT 授权、第三方权利和平台权限保留。游戏资源不适用本代码许可。

© 2026 yyysheng (幽笙). Personal noncommercial use, inspection and private builds and modifications are welcome. Please share official links. Commercial use or redistribution of the runtime and installer portions covered by B1-NC, including compiled copies, requires prior written permission unless otherwise authorized by law or license. This includes free reuploads, renamed ports, modified releases and bundles. Existing MIT grants, third-party rights and platform permissions remain intact. Game assets are outside this code license.

[源码 / Source](https://github.com/yyysheng/ATSmods/tree/reverse-trajectory-predictor-v1.62.3.2/mods/ATS_Reverse_Trajectory_Predictor) · [安全及校验 / Security](https://github.com/yyysheng/ATSmods/blob/reverse-trajectory-predictor-v1.62.3.2/mods/ATS_Reverse_Trajectory_Predictor/SECURITY.md) · [卸载与恢复 / Removal](https://github.com/yyysheng/ATSmods/blob/reverse-trajectory-predictor-v1.62.3.2/mods/ATS_Reverse_Trajectory_Predictor/UNINSTALL.md) · [许可 / License](https://github.com/yyysheng/ATSmods/blob/reverse-trajectory-predictor-v1.62.3.2/mods/ATS_Reverse_Trajectory_Predictor/LICENSE) · [B1-NC](https://github.com/yyysheng/ATSmods/blob/reverse-trajectory-predictor-v1.62.3.2/mods/ATS_Reverse_Trajectory_Predictor/licenses/Source-Available-B1-NC.txt) · [反馈与授权 / Issues](https://github.com/yyysheng/ATSmods/issues)


[SCS 安全提醒 / Think Before You MOD](https://store.steampowered.com/news/app/227300/view/711167402164880997)
