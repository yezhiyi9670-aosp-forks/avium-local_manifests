# 刷写说明

<!-- > 🌐 **简体中文** · [English](./flashing.md) -->

> [!CAUTION]
> 
> 实验性非官方构建，无质量保障，变砖爆炸概不负责！
> 
> 是你自己选择进行刷机。如果你怪到我头上，我将第一时间赶到现场嘲笑！

## 安装前准备

### 确认构建类型信息

下载前先看构建类型信息是否符合你的要求。比如，你能否接受没有内置 root，并且 GMS 要自己另外刷？

[👉 构建类型信息](../README.md#download-prebuilt-artifacts)

### 确认已知问题提醒里的这些问题对你来说不大

[👉 点这里](./modifications-zh.md#已知问题提醒)

### 其他事项

确保：

- 设备是 OnePlus 9R（代号 lemonade**s**）。

- 有电脑，会将手机用 USB 线连接电脑，会用 `adb` 与 `fastboot` 系列命令。

- 懂英文。

- 重要数据已备份，即使接下来刷机的时候你的设备原地爆炸，你也不会心疼数据。

- 继续操作前**已经预先将整个指南完整读一遍并寻思自己能行**。

### 下载构建产物

[👉 下载链接也在这](../README.md#download-prebuilt-artifacts)

## 开工

### 刷写前设备状态要求

尝试为 OnePlus 9R 刷写 LineageOS 类似物时，设备应当满足这些条件：

- **OxygenOS 分区结构**（支持 A/B 无缝更新）。 \
  如果你的设备现在搭载的是 ColorOS 或者黑砖，需要通过 EDL 进行转化。[教程视频](https://www.youtube.com/watch?v=nujR4Ey2egw&t=92s)和[刷机包下载地](https://yun.daxiaamu.com/OnePlus_Roms/%E4%B8%80%E5%8A%A09R/)。转化前强烈建议确保 ColorOS 云服务的「查找」功能已关闭，否则你下次刷回 ColorOS 将遇到账号锁（但这个账号锁完全不影响 OxygenOS 和类原生）。

- **设备底层固件为 Android 13/14**。你的设备应当搭载官方 OxygenOS 13/14，或者任何在 OxygenOS 13/14 基础上刷入的 LineageOS 类似物。 \
  如果不是，请系统更新。从 OxygenOS 11 更新到 14，最快的方法是使用本地更新依次安装 12 和 14 的全量包。

- **设备 Bootloader 应当已解锁**。 \
  如果不是，请用常规流程解锁。如果你的设备是从 ColorOS 转化来的，发现 OEM 解锁开关不可用，可更新到 OxygenOS 12 以上，然后再恢复出厂设置一次方可正常打开 OEM 解锁。

- **不能把 Google 账号锁留到刷机时**。如果设备设过锁屏密码且通过 GMS 登录过 Google 账号，解锁 Bootloader 或者刷机前的恢复出厂设置请通过系统设置进行，不要通过其他手段，避免遭到 Google 账号锁。

### AviumUI 刷写

请参考 [LineageOS Wiki 中的教程](https://wiki.lineageos.org/devices/lemonades/install/)。注意如果刷机前系统不是类原生，copy-partitions 步骤不能省略。

可刷入的 Addons 示例（仅供参考，请根据实际需求选择）：

- GMS（二选一，也可以都不选）：
  - [MicroG Plus](https://bitgapps.io/extra.html)（可通过 Recovery 刷入的系统级 MicroG 和 F-Droid 安装包）
  - [MindTheGapps](https://mindthegapps.com/)（可通过 Recovery 刷入的 GMS 安装包，仅必要系统组件，无全家桶）

- Root 实现（至多只能装一个）：

  - [Magisk](https://github.com/topjohnwu/Magisk)（传统 Systemless Root 方案）（真传统吗？
  - [APatch](https://apatch.dev/)（不依赖内核源码的内核级 Root 方案，刷写前务必详阅文档中的安装说明，特别不要丢失或泄露 SuperKey）
  - [FolkPatch](https://fp.mysqil.com/)（功能更全面的不依赖内核源码的内核级 Root 方案）

注意 Addons 需要在刷完系统 zip 包，然后按界面提示再次重启到 Recovery 之后才能刷入。Addons 包不是由 ROM 构建者签名，因此通过 Recovery 刷入会显示签名验证失败错误，如果你信任 Addons 包的来源，选择仍要继续安装即可。

### AviumUI 更新

理论上只能保数据更新到同一个开发者构建的 AviumUI，且只能升级不能降级。如果不满足该要求，应按照全新安装流程执行并清除数据。

保数据更新只需要重复安装时的 adb sideload 流程。如果之前有 Addons，在重启进入系统前还需要重新刷入原有的 Addons（或者它们的更新版本），刷入时机与全新安装时相同。

此分支没有搭载「系统更新」（Updater）应用。也严格不建议用 Updater 直接进行更新，因为它也不保证保留原有 Addons，更新后还得进 Recovery 手动刷写 Addons，不如更新也用 Recovery。

## 其他奇技淫巧

- 移除 Orange State 警告：可以用 [OnePlus 8T crDroid 安装指南](https://crdroid.net/kebab/12/install)提供的[供应商固件包](https://github.com/Wishmasterflo/Firmware_flasher?tab=readme-ov-file)。推荐使用固件包中 OnePlus **9R** 的 14.0.0.604 版本，并参照 [LineageOS 供应商固件更新教程](https://wiki.lineageos.org/devices/lemonades/fw_update/)更新。特别一提，如果你想直接从 OxygenOS 12 开始刷 LineageOS 类似物，不想先将整个系统更新到 14，可直接刷入 LineageOS recovery 并在 adb sideload 前刷写供应商固件，然后紧接着执行接下来的流程，效果相同。

- 将设备还原为 ColorOS/OxygenOS：目前我不知道什么特别优雅的办法，但把设备当黑砖用 EDL 进行核弹级还原肯定是可以的。[ColorOS 14 EDL](https://www.123pan.com/s/PmU6jv-pxhkH?pwd=9008#) 和 [OxygenOS 11 EDL](https://yun.daxiaamu.com/OnePlus_Roms/%E4%B8%80%E5%8A%A09R/) 都行。
