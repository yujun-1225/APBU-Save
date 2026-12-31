# 胡闹航班存档

《ALL PASSENGERS BUCKLE UP Demo》的非官方 Windows 存档工具。联机结算后，房主可以直接在机场保存，好友无需退房。队员也可以在自己的电脑上保存一份进度，下次自己开房接着玩。

**[下载最新版 v2.3.0](https://github.com/yujun-1225/APBU-Save/releases/download/v2.3.0/APBU-Save-v2.3.0-win-x64.zip)** · [发布说明](https://github.com/yujun-1225/APBU-Save/releases/tag/v2.3.0) · [全部版本](https://github.com/yujun-1225/APBU-Save/releases) · [更新日志](CHANGELOG.md) · [校验值](SHA256SUMS.txt)

**已适配 12 月 31 日的 Steam Demo 更新（Build `27809580`），兼容上一版 `27472029`。** 旧版 `.tjs` 存档可直接读取。升级时先退出旧工具，只替换「胡闹航班存档.exe」，保留 `Saves`、`APBU.settings.ini` 和自定义存档目录。

需要 Windows x64 和 .NET Framework 4.8。请下载 `APBU-Save-v2.3.0-win-x64.zip`，完整解压后运行。GitHub 自动生成的 Source code 压缩包里没有可执行程序。

## 界面预览

上半部分展示房主如何选择存档并进行多人读档，下半部分展示读档后如何核对远程油箱、机身装甲和救援绳数量。

![胡闹航班存档的多人读档界面与装备核对窗口](APBU-Save-preview.png)

## 第一次使用

1. **保存。** 已经在玩也可以打开工具，看到绿色指示灯后确认房间身份。在机场航班表，房主点「保存进度」，队员点「好友存档」。两种身份均可按 F8。等保存成功提示出现后再退出。
2. **续玩。** 自己创建房间，点 START FLIGHT，进入第 1 天空白机场。购物或选航班前，选中存档，独自开局点「读取存档」，队友已在场点「多人读档」。联机读档仅限房主。
3. **换房主。** 选中完整档，点「导出」，把生成的 `.tjs` 发给新房主。新房主将它拖入工具，再按上一步开房读档。只想展示数据可以用「分享进度」生成图片，图片不能读档。

工具记录天数、现金、配额、周期、剩余航班、远程油箱、机身装甲和 0 至 3 根救援绳。默认存档位置是程序旁的 `Saves`。升级前退出旧版，保留存档文件夹和 `APBU.settings.ini`。

**途中档需要重飞当班。** 飞行或结算时点保存，保持工具运行，回到同一房间的机场后等「已补存结算结果」。优先读取完整档，避免重复计算已入账收益。工具不恢复玩家位置、乘客、随机航线或随身物品。

## 版本下载

| 版本 | 重点功能 | 下载 |
| --- | --- | --- |
| [v2.3.0](https://github.com/yujun-1225/APBU-Save/releases/tag/v2.3.0) | 适配 27809580、旧档续玩、连接帮助 | [Windows x64](https://github.com/yujun-1225/APBU-Save/releases/download/v2.3.0/APBU-Save-v2.3.0-win-x64.zip) |
| [v2.2.0](https://github.com/yujun-1225/APBU-Save/releases/tag/v2.2.0) | 进度分享图、装备筛选、配额估算、后台保存 | [Windows x64](https://github.com/yujun-1225/APBU-Save/releases/download/v2.2.0/APBU-Save-v2.2.0-win-x64.zip) |
| [v2.1.0](https://github.com/yujun-1225/APBU-Save/releases/tag/v2.1.0) | 好友存档、途中存档、结算补存、独立副本 | [Windows x64](https://github.com/yujun-1225/APBU-Save/releases/download/v2.1.0/APBU-Save-v2.1.0-win-x64.zip) |
| [v2.0.0](https://github.com/yujun-1225/APBU-Save/releases/tag/v2.0.0) | 房主存档、多人读档、自动保存、换房主 | [Windows x64](https://github.com/yujun-1225/APBU-Save/releases/download/v2.0.0/APBU-Save-v2.0.0-win-x64.zip) |

## 游戏已启动，工具仍显示红灯

连接后可在右下角查看实际游戏版本。遇到「拒绝访问」时，点「连接帮助」查看失败步骤和权限状态。如果游戏显示「已提升」、工具显示「普通」，请在本局结束后用同一个 Windows 账户以普通权限重新启动 Steam、游戏和工具。连接恢复后需要重新预约读档。

此版本未做代码签名。请核对下载来源与 [SHA-256 校验值](SHA256SUMS.txt)。遇到威胁或隔离提示请暂停使用，无需关闭防护或添加排除项。

## 使用边界

请在私人好友房使用。工具保存时读取本机游戏数据，读档时会写入本机游戏进程并核对结果，不修改游戏安装文件。游戏更新后若提示版本不兼容，请保留存档并等待适配。

在新版本仅有房主的联机机场，已实测读取旧档、中途打开工具自动保存、手动保存和去重。旧版双人房曾验证装备记录与救援绳同步。新版多人同步、队员保存、途中档和结算补存仍待多人实测。完整步骤见压缩包中的《使用说明和换房主.txt》。

本工具由玩家制作，与游戏开发商及 Steam 无隶属关系。部分进度字段、文件格式和存档管理实现参考 [0110wabisabi 的 APBU-FlightLog](https://github.com/0110wabisabi/APBU-FlightLog)。
