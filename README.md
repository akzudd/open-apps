# open-apps

个人 [Scoop](https://scoop.sh/) Bucket，收录自用的命令行工具和图形应用。

## 使用

```powershell
scoop bucket add open-apps https://github.com/akzudd/open-apps
scoop install open-apps/jq
scoop update
scoop update jq
scoop uninstall jq
```

`jq` 清单改自 [Scoop Main](https://github.com/ScoopInstaller/Main/blob/master/bucket/jq.json)。安装时指定 `open-apps/` 可避免选中其他 Bucket 的同名清单，不会创建独立的同名安装。

## ZPad 文本编辑器

使用 `scoop install open-apps/zpad` 安装 x64 便携版，从开始菜单启动 ZPad，或在终端使用 `zpad`。更新前请退出应用，使用 `scoop update zpad`，不要使用应用内更新。

设置、会话和草稿默认保存在 Scoop 根目录下的 `persist\zpad\zpad-data`，更新和普通卸载后保留。若已设置 `ZPAD_DATA_DIR`，ZPad 会优先使用该目录。

## GridCraft 电子表格

使用 `scoop install open-apps/gridcraft` 安装 x64 或 ARM64 便携版，从开始菜单启动 GridCraft，或在终端使用 `gridcraft-cli`。清单改自 [Scoop Extras](https://github.com/ScoopInstaller/Extras/blob/master/bucket/gridcraft.json)，两者不能作为独立安装共存。

设置和日志保存在 `%APPDATA%\GridCraft`，卸载后保留。请退出应用后用 `scoop update gridcraft` 更新，不要使用应用内更新。

## Arke 文件管理器

使用 `scoop install open-apps/arke` 安装 x64 或 ARM64 单文件版，支持 Windows 10 1809、Windows Server 2019 及更高版本。退出 Arke 后用 `scoop update arke` 更新。

Scoop 在 `arke.exe` 旁创建 `data` 目录，启用 Arke 原生便携模式。设置、索引和日志保存在 `persist\arke\data`（相对于 Scoop 根目录）。更新和普通卸载会保留这些数据，`scoop uninstall -p arke` 会将其删除。便携模式不支持文件夹接管、开机启动和安装实时搜索服务。

从旧清单切换时，先在原版 Arke 中关闭已启用的[系统集成](https://github.com/Koimsurai/Arke/blob/main/docs/system-changes.md)，再退出程序。运行 `scoop update` 刷新清单；若版本号未变，执行 `scoop update -f arke`。原有 AppData 数据不会自动迁移或删除。若要沿用旧设置，在首次启动前将 `%APPDATA%\Arke\settings.json` 复制到 `$(scoop prefix arke)\data\`，不要覆盖已有设置。

## Testrix API 客户端

使用 `scoop install open-apps/testrix` 安装 x64 独立版。应用默认将配置和工作区保存在 `~/.testrix`；卸载 Scoop 应用不会删除这些数据。使用内置代理拦截功能时，请留意该功能会涉及系统代理设置。

## Roomy 磁盘清理工具

使用 `scoop install open-apps/roomy` 安装 x64 单文件版，需要 Windows 10 2004 或更高版本。设置保存在 `%LOCALAPPDATA%\Roomy`，卸载后保留。更新或卸载前请从托盘退出 Roomy；若启用了开机启动，卸载前先关闭该选项。

## EcoPaste 剪贴板管理器

使用 `scoop install open-apps/ecopaste` 按用户安装 x64 或 ARM64 单文件版。上游的 [Scoop-EcoPaste](https://github.com/ayangweb/Scoop-EcoPaste) 也提供同名清单，两者不能作为独立安装共存。

本清单将用户环境变量 `ECOPASTE_HOME` 设为 Scoop 根目录下的 `persist\ecopaste`，也会影响该用户启动的其他 EcoPaste 副本。原有 `%LOCALAPPDATA%\com.ayangweb.eco-paste` 数据不会自动迁移。若已使用 EcoPaste，请先备份数据并确认环境变量没有指向其他目录。

更新或卸载前请从托盘退出 EcoPaste；卸载前先关闭已启用的开机启动和管理员启动。普通卸载移除环境变量，保留配置和剪贴板历史；`scoop uninstall -p ecopaste` 会删除上述 `persist` 目录中的数据。

## Argus 任务管理器

使用 `scoop install open-apps/argus` 安装 x64 或 ARM64 免安装版，需要 Windows 10 22H2 或更高版本及 DirectX 11 支持。设置保存在 `%APPDATA%\dev.argus.taskmanager`，历史记录默认保存在 `%LOCALAPPDATA%\dev.argus.taskmanager\history`。这些数据与官方安装版共用，Scoop 卸载后保留。

**不要在用户可写的 Scoop 目录中启用特权服务**，需要该服务时请使用官方安装版。更新或卸载前请退出 Argus。若需清理特权服务、任务管理器替换、管理员运行或开机自启，请在退出前确认这些组件由当前 Scoop 副本启用，且其他账户或安装版不再使用，再到「设置 → 权限」中选择「清理系统组件」。清理前两项会影响所有账户和安装版，归属不明或仍在共用时请勿执行清理。要保留数据，请勿勾选删除应用数据。

若误删程序后无法打开系统任务管理器，可运行 `C:\Program Files\Argus Privileged\argus-taskmgr-recover.exe` 恢复，详见[上游卸载说明](https://github.com/Ray-lea/Argus/blob/main/docs/start/install.md)。

## GiliGili 哔哩哔哩客户端

使用 `scoop install open-apps/giligili` 安装 x64 或 ARM64 版。Scoop 直接解包，不运行官方安装向导。更新前请退出 GiliGili，使用 `scoop update giligili` 更新。

配置保存在 `%APPDATA%\giligili`，本地数据和缓存保存在 `%LOCALAPPDATA%\giligili`。这些目录与官方独立安装版共用，卸载后保留。

## 青简输入法

[青简](https://github.com/qingjian-team/qingjian) 由 Scoop 解包到全局应用目录，不运行官方安装向导。输入法仍需向 Windows 注册 64 位和 32 位文本服务（TSF），不是免注册的便携应用。

请先卸载已有的官方安装版，确认 Scoop 全局目录仅管理员可写，再用**管理员 64 位 PowerShell** 执行：

```powershell
scoop install -g open-apps/qingjian
scoop update -g qingjian
scoop uninstall -g qingjian
```

**更新或卸载前**，先用 `Win + Space` 切换到其他输入法，退出青简 Server、设置和剪贴板程序。若 Scoop 提示应用仍在运行并跳过操作，可用 `Get-Process qingjian*` 检查，退出相关进程后再重试。

升级时若新版注册失败，清单会尝试恢复旧版注册。请先保留旧版本目录，不要执行 `scoop cleanup`。若看到 `Qingjian rollback failed`，请记录报错中的 DLL 路径和错误码，排除文件缺失或权限问题后再重试。

同版本强制更新时，Scoop 会将原目录移到 `_<版本>.old` 或带编号的备份目录。若旧清单没有标记且存在多个备份，注册失败时不会猜测使用哪个目录。请确认本次备份后，在管理员 64 位 PowerShell 中进入该目录，用 `System32\regsvr32.exe` 注册 `qingjian_tsf-<版本>.dll`，用 `SysWOW64\regsvr32.exe` 注册 `qingjian_tsf-<版本>-x86.dll`（两个工具均位于 Windows 目录下）。恢复注册不会重建 Scoop 的 `current` 链接；重新安装成功前请保留备份。

安装或更新后请注销并重新登录，再用 `Win + Space` 切换。开始菜单提供「青简设置」和「青简 Server」，不额外添加开机启动项。卸载时会注销文本服务。若旧版 DLL 仍被应用占用，请重启后再清理旧版本。

青简按 Windows 账户保存数据：`%APPDATA%\Qingjian` 存放配置、学习数据和自定义词库，`%LOCALAPPDATA%\Qingjian` 存放剪贴板历史、下载的词库和模型、缓存及日志。安装目录中的 `data` 是随版本更新的资源，不用于保存个人数据。Scoop 不迁移这两个用户目录，即使使用 `--purge` 卸载也会保留它们。

## 维护

每个应用对应一个 `bucket/<应用名>.json`。按 [Scoop 清单规范](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) 填写下载地址和 SHA256；支持自动更新的应用还需配置 `checkver` 和 `autoupdate`。

在仓库根目录用 PowerShell 运行：

```powershell
./bin/checkver.ps1             # 检查全部应用
./bin/checkver.ps1 jq -Update  # 有新版时更新 jq 清单
./bin/formatjson.ps1           # 格式化全部清单
```

GitHub Actions 在推送和拉取请求时按 Scoop Schema 校验清单。Excavator 每天北京时间 11:20 检查新版并自动提交清单更新，也可手动触发。自动提交需要允许工作流写入默认分支，不会直接升级本机软件。
