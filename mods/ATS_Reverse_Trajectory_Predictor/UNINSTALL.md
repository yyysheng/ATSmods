# 卸载与恢复 / Removal and recovery

1. 退出游戏。使用安装时同版本、同类型的完整解压目录，双击 **Uninstall.cmd**，核对清单后输入 Y。Full 处理助手 DLL 和本版 .scs，Runtime_for_Workshop 仅处理助手 DLL。文件与安装包哈希不同会停止操作。
2. 工坊用户另行取消订阅。不想使用脚本时，退出游戏后将下列文件移到游戏外的备份目录。
   - 游戏根目录/bin/win_x64/plugins/ATSReverseTrajectoryRuntime.dll
   - 仅独立版：文档/American Truck Simulator/mod/ATS_Reverse_Posture_Assistant_1.62.3.2.scs
3. 脚本保留日志、备份、工坊缓存及其他插件。若之前安装器把同名 DLL 放在 amtrucks.exe 旁，请一并检查。升级时保留的 .scs 可能仍叫 Reverse_Posture_Assistant_For_ATS_1.61.scs 或 ATS_Reverse_Trajectory_Predictor_1.61.scs、ATS_Reverse_Trajectory_Predictor_1.60.scs。请对照备份清单辨认。
4. 失败时安装器尝试自动回滚。手动恢复时退出游戏，打开文档/American Truck Simulator/ReverseAssist_Backups/ 对应操作目录。先把新装的文件移到别处，再把 changes.json 中 Name 对应的备份复制回各自的 Path。Before 为空表示之前不存在。仅恢复与当前游戏构建对应的 DLL 与资源，随后在模组管理器确认。

## English

Close ATS, open the same extracted package and run **Uninstall.cmd**. Confirm with Y. Unknown or modified files are protected. Full removes matching local assets and DLL. Workshop runtime removes only the DLL. Unsubscribe separately. For manual removal move the exact files listed above outside the game and mod directories. An upgraded installation may use one of the older .scs filenames listed above. Check changes.json and look for a legacy DLL beside amtrucks.exe as well. Leave other plugins alone.

On failure setup attempts rollback. For manual recovery use the operation folder in Documents/American Truck Simulator/ReverseAssist_Backups/. Move new files aside and copy each saved Name to its Path in changes.json. Empty Before means the path did not exist previously. Use only a version matching your game. Logs and backups remain available.
