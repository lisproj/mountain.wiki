> How is Mountain different from other existing debloater and ADB app manager?
>
> 嶽与其它功能相近的应用有何区别？

<details>
<summary>

# English

</summary>

## Universal Android Debloater

TODO
</details>

<details>
<summary>

# 简体中文

</summary>

## Universal Android Debloater

嶽（Mountain）与 Universal Android Debloater（以下简称 **UAD**）的部分设计理念相近，并且嶽中所集成的多数包名注解均源自 UAD。

但 UAD 亦有不足之处：

- 仅在桌面端可用；
- ADB 仅可通过系统环境变量进行设定；
- 预设即为 `卸载（Uninstall）` 或 `重装（Restore）` ；
- 无 `i18n` 国际化，致使非英语母语者参照不便；
- 应用仓库几乎不再更新 _（现有另起社区分支 **UAD-ng** ）_ 。

嶽解决了一些问题：

- 提供 Android 安装包，意味着若系统版本为 Android 11 及以上则可通过 Shizuku 与无线调试完成自举而无需电脑操作，此外直接在 Android 中运行还可让嶽获得更多应用信息 _（不仅限包名）_ ；
- 可自行在设置中指定 ADB 路径或直接使用嶽内置的 ADB _（同样可调用环境变量中的 ADB）_ ；
- 可用更多命令，除卸载与重装外另有 `禁用（Disable）` 与 `解禁（Enable）` 及 `冻结（Suspend）` 与 `解冻（Unsuspend）` ；
- 支持多语言翻译，含英文与简体中文。

此外嶽还提供了一些功能，如：

- 可将一系列能快速且安全的卸载或禁用及冻结的应用打包为 **规则** 使得同系统版本或设备型号皆能够轻松精简其中的冗余应用，同时支持 **分组** 功能以直接删除同系列作用的应用。

> 注：嶽现主要获取 `UAD-ng` 中的包名分析集。

## ADB AppControl

ADB AppControl（以下简称为 **AC** ）也是知名的系统应用精简工具，但：

- 非开源软件，并非由社群驱动

## 雹或小黑屋等

与此类应用不同之处是注重提供对于系统内置应用的禁用指导（如是否建议禁用、禁用后果）以及其用途的注释，若您愿意也可据嶽的注释用此类应用冻结或卸载它们。

## 各类工具箱

与仅适用于某个品牌或机型及系统的工具箱不同，嶽可为大部分搭载 Android 系统的装置提供用途与引导支持。

即使如此，一些通用工具箱的缺点则是不显示应用列表，需要禁用时需要复制粘贴甚至手动输入包名，并且无法批量禁用或卸载，而嶽则通过可视化应用列表解决该问题以节约时间。

</details>
