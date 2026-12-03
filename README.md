# PhoneStick 📱💾

<p align="center">
  <img src="docs/img/icon.png" width="128" height="128" alt="PhoneStick Icon">
</p>

PhoneStick turns your rooted Android device into a USB Mass Storage drive or CD-ROM emulator using Android Kernel ConfigFS and USB gadget drivers.

<p align="center">
  <img src="docs/img/screenshot_main.png" width="360" alt="PhoneStick Screenshot">
</p>

---

> **本仓库是 [`mingww64/PhoneStick`](https://github.com/mingww64/PhoneStick) 的个人分支（fork）。**
> 上游基线为 `v2.3.1-beta`（2.3.0 系列），本分支在其之上修复了镜像位置、分区表、稀疏占用等问题，
> 并做了中文化、空间回收等增强，当前版本 **2.4.6**（versionCode 28）。
>
> 主要增强：
> - **稀疏镜像**：`truncate` 秒建，物理占用随写入增长（4GB 约 2 秒，8GB 实测 126MB）
> - **中文界面**：布局、对话框、菜单、通知全中文
> - **释放未使用空间**：支持 FAT32 / exFAT / NTFS / ext4，MBR / GPT / 无分区表，多分区逐个处理，
>   并带零块压缩（inode 表等零填充元数据也能压掉）
> - **镜像内文件浏览**（2.4.2）：直接查看 / 添加 / 删除 / 读出镜像里的文件，
>   内核挂载读写；NTFS 在无写驱动的老内核上落到内置只读解析器
> - 修复：MediaStore 记录滞后导致文件管理器显示旧大小；裸盘镜像不被识别为稀疏
> - 安装包在 [Releases](https://github.com/kanhuiji100/PhoneStick/releases) 下载（仓库内不存 APK；**不支持 F-Droid**，元数据已移除）
> - 与原版签名不同，覆盖安装前需先 `adb uninstall mingww64.phonestick`
> - 签名密钥随仓库公开（可复现构建），因此请只从 Releases 下载安装包

| 版本 | 主要改动 |
|---|---|
| 2.3.1 | 镜像移到 `/data/media/0`（SELinux 可写）；MBR 分区数动态计算；格式化失败上报；定位 Windows 驱动抢占 MS 接口 |
| 2.3.2 | **稀疏镜像**（`truncate`）：8GB 镜像创建约 2 秒、占用 126MB，解决 >2GB OOM；列表显示实际占用 |
| 2.3.3 | **中文界面**；挂载默认读写；新增**释放未使用空间**（FAT32，`fallocate(PUNCH_HOLE)` 打洞） |
| 2.3.4 | 修复文件管理器永远显示旧大小（MediaStore / FUSE 记录滞后），列表加载时自愈 |
| 2.3.5 | 修复裸盘镜像不被识别为稀疏（`used > 0` 判定错误） |
| 2.3.6 | 空间回收支持 exFAT / NTFS / ext4（初版，布局识别不全） |
| 2.3.7 | 回收补全 GPT / 无分区表；修正 ext4 位图寻址与 GPT 头偏移 |
| 2.4.0 | 多分区镜像逐个回收；回收入口对所有镜像开放 |
| 2.4.1 | ext4 `BLOCK_UNINIT` 组参与回收 + 零块扫描；新增 `--stats` / `--map` 诊断 |
| 2.4.2 | **镜像内文件浏览**：查看 / 添加 / 删除 / 读出 / 新建 / 重命名；内核 loop 挂载读写 + 内置 NTFS 只读解析器 |
| 2.4.3 | 修复挂载状态误报（`lun.0/file` 有残留也报已挂载）；删除从未成功过的自建 ConfigFS gadget 兜底路径；修复浅色模式下状态栏图标反色不可见 |
| 2.4.4 | **configfs 直接管线**：HAL 不支持 mass_storage 的 ROM（MI 6 类原生等）也可挂载（自动恢复 MTP 回退、解绑→链接→重绑）；状态栏/标题栏/内容区颜色统一（含滚动）；FAB 扁平化；格式化模式等 6 处英文残留汉化；CI 测试镜像改偏移挂载 |
| 2.4.5 | **代码清理 + APK 优化**：R8/资源收缩（release 5.48→2.53MB，-54%）；删除 android_usb 老 sysfs 路径等死代码；挂载判定逻辑两处重复合一；`ensureOwnGadget` 链接改 cd+相对路径（伪 fs 兼容）；移除过时翻译/fastlane 元数据 |
| 2.4.6 | **冷启动闪屏修复**：系统 splash 改用与启动页同款图标/底色（core-splashscreen），Root 检测期间挂起，正常冷启动不再闪出第二帧 |

细节见 [`docs/handoff.md`](docs/handoff.md)（逐版本改动与实测数据）、
[`docs/design.md`](docs/design.md)（稀疏镜像与打洞回收的方案论证）、
[`docs/browse.md`](docs/browse.md)（镜像内文件浏览：两条数据通路、支持矩阵、离线验证）。

## Features

上游能力：

- **Material Design 3**：动态明暗主题、悬浮操作按钮。
- **Mount Raw Disk Images**：直接把 `.img` / `.iso` / `.bin` / `.raw` / `.vhd` / `.qcow2` 挂成 U 盘或光驱。
- **Zero-Copy SAF Resolution**：把外部存储 URI（SD 卡、下载目录）解析成内核可直接使用的路径，不复制文件。
- **Emulation Modes**：只读模式与虚拟 CD-ROM。
- **ConfigFS & Sysfs Support**：同时支持 `/config/usb_gadget/g1`、`/sys/kernel/config` 与 sysfs LUN。
- **Blank Image Creation**：App 内创建并格式化空白镜像。

本分支新增：

- **稀疏镜像**：逻辑容量固定、物理占用按写入量增长，创建秒级完成。
- **释放未使用空间**：按文件系统位图找出空闲簇并打洞，不重写数据、不需要额外空间。
  支持 **FAT32 / exFAT / NTFS / ext4**，分区布局支持 **MBR / GPT / 无分区表**。
- **中文界面**：布局、对话框、菜单、通知全中文。
- **容量与占用显示**：`8.00 GB · 已用 264 MB`、`2.00 GB · 未写入`。
- **镜像内文件浏览**：`ImageFs` 抽象 + 两条通路 —— 内核 loop 挂载（读写，
  FAT32 / exFAT / ext4，以及有驱动的 NTFS）与内置用户态只读解析器（老内核上的 NTFS）。
  支持查看、导入、删除、导出、新建文件夹、重命名；与 USB gadget 互斥，
  退出浏览页会自动恢复 U 盘挂载。

## Requirements

- 已 root 的 Android 设备（Magisk / KernelSU / APatch）
- 内核支持 USB Mass Storage gadget（`CONFIG_USB_F_MASS_STORAGE` 或 ConfigFS）
- `minSdk 24`，`targetSdk 34`，`compileSdk 34`

## 构建

仓库根目录就是 Android 工程根，可直接用 Android Studio 打开。

```bash
# 方式一：容器（推荐，环境干净；Dockerfile 含 Android SDK 34 + JDK 21）
docker build -t ps-build sdkbuild
docker run --rm -v "$PWD:/work" -w /work ps-build \
  bash -lc "chmod +x gradlew && ./gradlew assembleRelease"

# 方式二：本机（需要 Android SDK 34 + JDK 17/21）
echo "sdk.dir=/opt/android-sdk" > local.properties
chmod +x gradlew
./gradlew assembleRelease
```

产物：`app/build/outputs/apk/release/app-release.apk`。

`app/src/main/assets/pstrim` 是随包分发的 aarch64 静态可执行文件，**构建时必需**，
仓库中已提供，一般不用重新编译。需要改源码时：

```bash
aarch64-linux-gnu-gcc -static -O2 -o pstrim native/pstrim.c
cp pstrim app/src/main/assets/pstrim
```

签名使用仓库内的 `app/release.jks`，密钥口令见 `app/build.gradle`。密钥是随仓库公开的
（换取任何人都能复现构建），请只从 Releases 下载安装包。

## 安装

```bash
adb uninstall mingww64.phonestick        # 签名与上游正式版不同，覆盖安装会失败
adb install PhoneStick-2.3.7-cn.apk      # 从 Releases 下载
```

## 使用要点

1. 选择或创建镜像（建议勾选稀疏）→ 挂载 U 盘。
2. 挂载后默认**读写**，需要只读时打开「只读模式」。
3. 删除文件后宿主侧占用不会自动下降，用列表项菜单里的「**释放未使用空间**」回收。
   回收前需先卸载，否则会提示镜像被占用。
4. 电脑上没出现盘符？先跑诊断脚本：
   `powershell -ExecutionPolicy Bypass -File .\tools\diagnose-windows-usb.ps1`

## 文档与工具

| 路径 | 内容 |
|---|---|
| [`docs/handoff.md`](docs/handoff.md) | 版本演进（2.3.1 → 2.4.x）、每轮改动、遗留问题与待办 |
| [`docs/design.md`](docs/design.md) | 稀疏镜像方案研究、空间回收实现、几轮 bug 的根因与验证数据 |
| [`docs/browse.md`](docs/browse.md) | 镜像内文件浏览：两条数据通路、支持矩阵、离线/真机验证 |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | 早期根因排查（SELinux 写权限、MBR 截断、Windows 驱动抢占接口） |
| [`docs/windows.md`](docs/windows.md) | Windows 侧环境搭建、构建、验证与故障对照表 |
| `native/pstrim.c` | 多文件系统打洞工具源码（随包二进制 `assets/pstrim` 的来源） |
| `tools/make-fs-test-images.sh` | 生成 JVM 单测与 pstrim 回归用的测试镜像（FAT32/exFAT/NTFS/ext4 × MBR/GPT/超级软盘） |
| `tools/diagnose-windows-usb.ps1` | Windows 只读诊断：adb → LUN → 配置链接 → MS 接口绑定 → 盘符 |
| `tools/fix-windows-usb-driver.ps1` | 备份并移除抢占 MS 接口的 OEM ADB 驱动包，`-Restore` 还原 |
| `tools/device-doctor.sh` | 手机侧一键体检 |
| `tools/cleanup-device.sh` | 清理调试遗留文件（备份文件显式保留） |
| `sdkbuild/Dockerfile` | 容器化构建环境 |

## 已知限制

- `pstrim` 只编译了 **arm64-v8a**（本项目只面向真机手机，不计划支持其他架构）。
- 回收与浏览都只认 **MBR 4 主分区 / GPT 条目**，扩展分区 / 逻辑分区不展开；
  浏览多分区镜像时只打开**容量最大**的可识别分区。
- NTFS 写入依赖内核驱动（`ntfs3` / `ufsd`）；老内核上内置解析器只读。
- 镜像在手机内部复制（`cp` / `dd`）会**丢失稀疏性**——toybox 没有 `conv=sparse`；
  需要保稀疏请在 PC 上操作（`cp --sparse=always` / `rsync -S` / `qemu-img convert -O raw`）。
- `/sdcard` 是 FUSE 视图，MediaStore 记录可能滞后；App 已做同步与自愈，
  但用电脑直接改镜像之后，文件管理器里的大小要等 App 打开列表才刷新。
- 部分 OEM 的 ADB 驱动包（如 OPLUS `oem213.inf`）会按硬件 ID 抢占大容量存储接口，
  导致 Windows 看不到盘。属主机侧问题，见 `docs/troubleshooting.md` 第十五节。

## 与上游同步

```bash
git remote add upstream https://github.com/mingww64/PhoneStick.git   # 如未添加
git fetch upstream
git rebase upstream/master
```

若本地仓库是浅克隆（从 zip 打包环境带过来的，`.git/shallow` 存在），
`rebase` 前先 `git fetch --unshallow` 补全历史。

本分支为保持可读性，提交按「源码 / 文档 / 构建环境」分开，rebase 时冲突一般集中在
`app/build.gradle`（版本号）与 `strings.xml`（翻译）。

## License

[MIT License](LICENSE)

Original work by streetwalrus, dratini0, donfanning, Swyter, and JinbaIttai.
