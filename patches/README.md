# bf01 补丁说明

补丁名称沿用 DC100/DC309 的 `<序号>-<repo>--<类型>-<功能或问题>.patch`。
先按 SDK 仓库归类，再按完整功能或单个 bug 划分；不按文件数或修改行数拆提交。
同一功能所需的源码、构建和安装规则必须一起交付。
同一功能接入过程中的配套 bug 修复随该功能一起提交，不再单独拆项。

## 既有补丁 0001–0007

- `0001-cviruntime--fix-tpu-sdk-skip-flatbuffers-host-tests.patch`：
  TPU_REL=1 时跳过 flatbuffers host tests，避免新版主机 GCC 的
  `-Werror=class-memaccess` 阻塞；正常生成 flatc。
- `0002-build--feat-add-sensor-GCORE_GC4683-to-sensor-list.patch`：
  在传感器列表加入 GC4683，供配置生成器选择对应驱动。
- `0003-build--fix-u-boot-kernel-dts-find-follow-softlink.patch`：
  DTS 查找跟随板级软链接，避免遗漏 U-Boot 或 Linux DTS 文件。
- `0004-cvi_alios--feat-support-gcore-gc4683-sensor.patch`：
  AliOS GC4683 驱动、四种模式、对象及编译配置。
- `0005-cvi_mpi--fix-support-gcore-gc4683-sensor.patch`：
  MPI sample 的 GC4683 VI/ISP 模式处理；缺失声明由独立修复 0008 补齐。
- `0006-cvi_alios--fix-h264-vui-frame-rate.patch`：
  修正 H.264 VUI 帧率；应用后需要重新编译 AliOS 并更新 yoc 分区。
- `0007-cvi_alios--fix-sys-init-failed.patch`：
  ARM 大核下将 IPCM 发送目标设为 CPU 0，修复系统初始化失败。

上述七个补丁内容保持不变，不属于本次提交组织调整范围。

## cvi_mpi：GC4683 sample 编译修复

- `0008-cvi_mpi--fix-gc4683-sample-mode-declarations.patch`：
  补齐 sample 的四种传感器模式及条件对象声明。
  仅依赖既有 0005，与 Wi-Fi 功能无关。

## osdrv：ATBM6461 驱动基础功能

- `0009-osdrv--feat-wifi-add-cv181x-atbm6461-sdio-driver.patch`：
  一个可独立编译的完整驱动适配功能：原厂源码、CV181x Kbuild、
  RHEA/SDIO/24 MHz 配置、CVITEK 平台回调、Linux ioctl/可选宏兼容、
  原厂用户态工具及 SDK osdrv 构建入口一起交付。
  不要求先叠加 bug 修复、STA 服务或诊断才能编译。
  原厂版本为 `b1d1eeae8e95ab9a1670679f8599e968df6a495d`；
  两个含非 UTF-8 注释的源码用 Git binary hunk 保留，并非预编译程序。

## build：BF01 Wi-Fi 硬件使能

- `0010-build--feat-wifi-add-bf01-atbm6461-selection.patch`：
  添加 BF01 专用驱动选择项及精简固件的外置无线驱动选择。
- `0011-build--fix-dts-preserve-cv181x-wifi-sdio-host.patch`：
  公共 BGA DTS 保留 `wifisd`，允许板级 DTS 启用。

0010、0011 与以下板级文件在同一笔 BSP 硬件使能提交中交付：

- `build/boards/cv181x/cv1815ja_bf01_spinand/cv1815ja_bf01_spinand_fastboot_defconfig`
- `build/boards/cv181x/cv1815ja_bf01_spinand/dts_arm/cv1815ja_bf01_spinand.dts`
- `build/boards/cv181x/cv1815ja_bf01_spinand/linux/cvitek_cv1815ja_bf01_spinand_fastboot_defconfig`
- `build/boards/cv181x/cv1815ja_bf01_spinand/u-boot/cvi_board_init.c`

这四项共同完成驱动选择、SDIO 使能/25 MHz 上限、GPIOA20 复位保持、
网络栈和 pinmux，不再把一个硬件使能功能拆成多笔半成品提交。
前提是 0009 驱动基础功能；不配置 GPIOA14 或模组 GPIO29。

## osdrv：独立 bug 修复

以下每个补丁只解决一个问题，各自只依赖 0009，不互相依赖：

- `0012-osdrv--fix-wifi-rcu-unload-deadlock.patch`：
  修复 CVITEK 卸载路径等待未初始化 completion 的 RCU 死锁风险。
- `0013-osdrv--fix-wifi-module-init-error-unwind.patch`：
  修复模块初始化失败时资源未正确释放、注销未注册驱动的问题。
- `0014-osdrv--fix-wifi-stop-probe-on-sdio-enable-error.patch`：
  修复 SDIO function 使能失败后仍继续执行核心 probe 的问题。
- `0015-osdrv--fix-wifi-abort-invalid-register-initialization.patch`：
  修复寄存器访问失败后继续初始化、清理未订阅 IRQ 的问题。
- `0016-osdrv--fix-wifi-stop-unsupported-rhea-reset-retries.patch`：
  修复启动超时后反复执行不支持的 RHEA CPU 复位流程的问题。
- `0017-osdrv--fix-wifi-keep-bf01-supplicant-driver-loaded.patch`：
  修复 BF01 常供电场景下原厂 supplicant 自动卸载驱动的问题。
- `0020-osdrv--fix-wifi-demote-repetitive-tx-buffer-log.patch`：
  修复高频 TX buffer 日志刷屏，只调整日志等级。

## osdrv + ramdisk：完整 STA 联网服务

- `0018-osdrv--feat-wifi-add-complete-persistent-sta-service.patch`：
  独立控制器、扫描/连接/状态、模组 DHCP 同步 Linux IP/路由/DNS、
  私有配置持久化、生命周期脚本、工具构建及 `system/wifi` 安装规则
  在一个功能补丁内，不再拆成“有服务但未安装”的多阶段依赖。

同一笔 BSP 服务提交还包含：

- `ramdisk/rootfs/overlay/cv1815ja_bf01_spinand/usr/bin/wifi`
- `ramdisk/rootfs/overlay/cv1815ja_bf01_spinand/etc/init.d/S99user`

前提是 0009 驱动基础功能和 BF01 硬件使能；不依赖任何可选修复或诊断补丁
即可编译、安装。撤销此 BSP 服务提交会一起去掉服务补丁、命令入口和启动钩子。

## osdrv：可选启动诊断

- `0019-osdrv--feat-wifi-add-sdio-startup-diagnostics.patch`：
  将首次 SDIO 错误/CCCR 状态和 WSM 轮询、IRQ/RX 计数合为一个诊断功能。
  只依赖 0009，不是 STA 服务或 bug 修复的前提。

## 依赖与回退边界

```text
cvi_mpi 0005 -> 0008（GC4683 编译修复，与 Wi-Fi 无关）

osdrv 基线 -> 0009（可独立编译的驱动基础功能）
              |-> build 0010 + 0011 + BF01 板级配置（硬件使能）
              |-> 0012 / 0013 / 0014 / 0015 / 0016 / 0017 / 0020（独立修复）
              |-> 0018 + ramdisk 命令/启动钩子（完整 STA 服务）
              `-> 0019（可选诊断）
```

基础驱动是所有驱动扩展的必要依赖，不承诺删除基础驱动后其扩展仍能存在。
独立修复的含义是：撤掉一个修复，不迫使撤掉其他功能或修复；
被修复的原始问题可能重新出现，编译验证不等于运行时行为仍然正确。

本次在隔离工作区验证：

- 0001–0020 按仓库从 manifest 基线执行 `git am --ignore-whitespace` 成功。
- 新旧补丁系列最终五个 SDK 仓库的完整源码树完全相同。
- 单独 0009 可编译 ARM 驱动和原厂工具；0009 + 0018 可编译并安装 STA 服务。
- 0012–0020 逐个省略时，其余补丁可重放，相关驱动或工具可编译。
- 完整系列逐个 `git revert` 0012–0020 无冲突，结果与省略该补丁的源码树一致。
- GC4683 sample 严格语法编译、服务脚本语法及运行时安装目录检查通过。

## cvi_alios：小核启动抓拍入口

- `0021-cvi_alios--feat-add-early-boot-capture-hook.patch`：
  RTOS 媒体初始化后调用可选的板级抓拍入口，同时传递初始化结果；
  没有实现入口的其他板型保持原流程。依赖既有 fastboot 主流程，
  BF01 的三连拍、内存缓存及 IPC 协议实现位于板级 customization/src。
  必须重新编译 AliOS 并更新 yoc 分区，不能只推送 Linux 应用。

当前 BF01 抓拍模式的板级 defconfig 已关闭 ATBM6461 和外置无线驱动编译，
S99user 不再启动 Wi-Fi 服务；驱动补丁保留供后续无线功能负责人使用。
下文 Wi-Fi 验证方法仅适用于重新启用无线配置后的版本。

## 内部 SDK 同步补丁 0022–0026

- `0022-fsbl--fix-bl31-rebuild-cv181x-bl31-with-opteed-and-remove-.patch`：
  重新构建 cv181x BL31（带 opteed）并移除启动日志；只改 fsbl 预编译产物。
- `0023-cvi_alios--feat-sensor-add-gc4683-1920x1440-60fps-linear-and-30.patch`：
  GC4683 新增 1920x1440 60fps linear 与 30fps WDR 模式；依赖既有 0004。
- `patches_public/0024-cvi_alios--fix-venc-support-get-stream-from-alios.patch`：
  更新预编译 `cvi_mw_venc/obj/cvi_venc.fastboot.cv181x.o`，支持小核直接获取
  VENC 码流；源码改动不随本仓库发布，只交付对象文件。应用后需重新编译
  AliOS 并更新 yoc 分区。
- `patches_public/0025-cvi_mpi--fix-cvi_mpi-sample-declare-GC4683-1920x1440-modes-us.patch`：
  `sensor_cfg.h` 声明 GC4683 1920x1440 60fps linear 与 30fps WDR 两个 SNS_TYPE，
  与 cvi_alios 0023 的 sensor_cfg.h 保持一致；依赖既有 0008。
- `0026-cvi_mpi--feat-sample-add-gc4683-1920x1440-60fps-linear-and-30.patch`：
  sample common VI/ISP 表加入上述两个模式（Bayer GR、stSnsGc4683_Obj、
  disEnableSbm），新增 `PIC_1920x1440` 尺寸；依赖 0025 与 cvi_alios 0023。

- `0032-build--feat-fip-add-FSBL_LOG_LEVEL-Kconfig-to-control-fsbl-.patch`：
  `Kconfig` FIP setting 新增 `FSBL_LOG_LEVEL`（0~4，默认随 `BUILD_FOR_DEBUG`
  取 4/1），`scripts/fip_v2.mk` 优先以它作为 fsbl 的 `LOG_LEVEL`。配合板级
  `cv1815ja_bf01_spinand_fastboot_defconfig` 的 `CONFIG_FSBL_LOG_LEVEL=0`，
  FSBL 串口只保留 `E:` 行，BF01 实测 `release_blcp_2nd` 527ms→453ms。
  需 `defconfig cv1815ja_bf01_spinand` 重新应用后 `build_uboot`。
- `0033-fsbl--fix-clk-change-clk_spi_nand-to-166.67MHz-and-SCK-to-.patch`：
  `plat/cv181x/platform.c` 的 `sys_pll_od/nd` 把 `clk_spi_nand` 改为
  FPLL/9=166.67MHz，并写 `REG_SPI_NAND_TRX_CTRL1=0x900`（SCK=83.3MHz）、
  `REG_SPI_NAND_BOOT_CTRL=0x40280100`，提升 FSBL 读 yoc.bin / loader_2nd 的
  SPI NAND 速度。延时线参数沿用 Y15，需在 BF01（GD5F2GM7UEYIG）上验证。

- `0029-build--feat-alios-pack-yoc.bin-with-128-byte-cimg-header-wh.patch`：
  `alios.mk` 在 `CONFIG_MIRROR_2ND_PACK_HEAD=y` 时先用 `raw2cimg_alios.py`
  （PackYocTool）给 yoc.bin 加 128B 头（magic/file_sz/chunk_crc），`fip_v2.mk`
  把该宏导出给 fsbl；`raw2cimg_alios.py` 魔数改为小写 `cimg`，避免与 `CIMG`
  下载头冲突。须与 0030 同时应用。
- `0030-fsbl--fix-bl2-load-packed-2nd-image-by-header-file_sz-on-S.patch`：
  `bl2_opt.c` 的 `MIRROR_2ND_PACK_HEAD` 路径重写：先整块读入 DRAM 再 memcpy
  出头，从分区起点读 `file_sz+128` 后跳头做 CRC16/解压（原实现整页读会踩
  .bss、SPI NAND 页对齐导致解压源错位）；blcp_2nd 解压类型 `COMP_LZMA`→
  `COMP_LZ4`；`MAGIC_2ND` 改为 `cimg`；`print_head_2nd` 降为 NOTICE。
  须与 0029、0031 同时应用。
- `0031-cvi_alios--feat-build-compress-yoc.bin-with-lz4-and-keep-uncomp.patch`：
  `boards/cv181xc_evb/script/aft_build.sh` 的 yoc.bin 压缩由 `lzma -zf` 改为
  `lz4 -9`（fsbl 解压约 138ms，LZMA 约 270ms）；`solutions/fastboot/Makefile`
  不再用压缩后的 yoc.bin 覆盖 `generated/data/prim`（主机 `product image`
  对 LZ4 格式段错误）。配合板级 `CONFIG_COMPRESS_RTOS_BIN=y`、
  `CONFIG_MIRROR_2ND_PACK_HEAD=y`（已写入 `cv1815ja_bf01_spinand_fastboot_defconfig`），
  BF01 `release_blcp_2nd` 397ms→355ms。应用后需 `defconfig cv1815ja_bf01_spinand`
  重新加载配置，再 `build_alios`、`build_uboot`，主机需安装 `lz4`。

- `0034-build--feat-fip-export-ENABLE_BOOTLOGO-to-the-fsbl-build.patch`：
  `scripts/fip_v2.mk` 把 `ENABLE_BOOTLOGO`（`envsetup_soc.sh`，BF01 为 0）导出给
  fsbl make，原来该变量只控制 U-Boot 的 `CONFIG_BOOTLOGO`。须与 0035 同时应用。
- `0035-fsbl--fix-bl2-load-the-boot-logo-partition-only-when-ENABL.patch`：
  `Makefile` 在 `ENABLE_BOOTLOGO=1` 时定义 `FSBL_LOAD_BOOTLOGO`；`mmap.h` 的
  `BL_LOGO_*` 增加该宏条件，bootlogo 关闭时 fsbl 不再读 384KB MISC 分区
  （192 页 SPI NAND）。开 bootlogo 的板子行为不变。BF01 实测 `release_blcp_2nd`
  363ms→331ms。

内部 `fix(fastboot): select fastboot MPI objects`（release 构建前 clean 并以
`BOOT_SOLUTION=fastboot` 重建 cvi_mpi 归档）的功能已包含在 0021 对
`solutions/fastboot/Makefile` 的改动中，外部不再单独提供该补丁。

## BF01：小核早期录像与采音

- `0027-cvi_alios--feat-dma-shared-channel-and-i2s-async-rx-for-bf01-audio.patch`：
  为 BF01 小核早期采音提供共享 DMA 通道和 I2S 异步接收支持；录像联调期间的
  DMA 初始化、通道释放和中断处理修复合并在此功能补丁中。依赖 0021 和内部
  `patches_public/0024` 的 AliOS VENC GetStream 支持。
- `0028-linux_5.10--feat-dma-reserve-rtos-channel-for-bf01-audio.patch`：
  Linux 侧避开保留给小核 MIC 的 SysDMA 通道，修正共享 DMA 的中断初始化和完成
  处理，并保持 NAND 等其他通道可用。依赖 0027。

BF01 板级实现随后分为两个独立提交：

```text
0021 启动抓拍入口
  -> 0027 AliOS DMA/I2S 采音支持
  -> 0028 Linux SysDMA 通道保护
  -> BF01 设备树 DMA 映射
  -> BF01 小核 H.265/PCM 缓存与大核交接
```

板级 H.265 视频、PCM 音频缓存、三张照片后的录像启动、大小核交接和喇叭关闭
代码位于 `cvi_alios/solutions/fastboot/customization/cv1815ja_bf01_spinand/src`。
`ipcamera_bf01` 应用目录不属于本次 BSP 提交。

## A/B 分区（0036–0037）

- `0036-build--feat-ab-add-misc-controlled-A-B-boot-partitions-and-.patch`：
  `ROOTFS options` 新增 `Enable ab system`（CONFIG_AB_SYSTEM）与 `Enable b system`（CONFIG_B_SYSTEM）；
  分区表含 `rootfs_b`/`boot_b` 时同时打包 `rootfs_b.spinand`/`boot_b.spinand`；新增 `make misc`/`pack_misc`
  生成 misc.spinand（AvbABData，默认槽按 B_SYSTEM）；`mkcvipart.py` 输出 `BOOT_DEV(_B)`、`ROOTFS_DEV(_B)`、
  `SPL_BOOT(_B)_PART_OFFSET`、`AB_MISC_OFFSET/SIZE`；新增 `tools/common/update_misc`（Linux 静态工具：
  `boot_ok [N]` / `dump` / `get_active` / `set_active a|b [N]` / `set_tries a|b N` / `reinit`），AB_SYSTEM=y 时装入
  rootfs `/bin`；CFG 分区可选（无 CFG 时不打 cfg 镜像、不拷 PQ 参数）。
- `0037-u-boot-2021.10--feat-ab-select-the-boot-slot-from-the-misc-partition.patch`：
  新增 `cmd/cvi_boot_mode.c`（CONFIG_CMD_BOOT_MODE，SPL 与 u-boot 共用）：从 `misc` 裸 NAND 块读 A/B 元数据选槽、
  tries 递减、坏块跳过；SPL 快启按槽加载 `boot_a`/`boot_b`，加载失败标记该槽不可启动并同次回退另一槽；
  bootargs 带 `ubi.mtd=rootfs_x slot_suffix=_x`；`nandboot` 先 `ab_select`；命令 `get_slot`/`set_slot`/
  `dump_abdata`/`reinit_abdata`；cvsnfc 增加编程/擦除失败检测；`cvi_update.c` 在 `ENV_IS_NOWHERE` 下不再调 `saveenv`。

0036/0037 与以下板级文件在同一笔 BSP 提交中交付：

- `build/boards/cv181x/cv1815ja_bf01_spinand/partition/partition_spinand.xml`：
  `fip | 2nd | boot_a | boot_b | misc | rootfs_a | rootfs_b | SYSTEM | DATA`（删除 MISC/ENV/ENV_BAK/CFG，并入 DATA）。
- `build/boards/cv181x/cv1815ja_bf01_spinand/u-boot/cvitek_cv1815ja_bf01_spinand_defconfig`：
  `CONFIG_CMD_BOOT_MODE=y`、`CONFIG_ENV_IS_NOWHERE=y`（无 ENV 分区）、关闭 `CONFIG_SPL_RAW_IMAGE_SUPPORT`
  （否则擦空的 boot 槽会被当裸镜像执行，无法回退）。
- `ramdisk/rootfs/overlay/cv1815ja_bf01_spinand/etc/init.d/S98ab_misc`：开机 `update_misc spinand boot_ok` 补满当前槽 tries。

应用后 `menuconfig` 打开 `Enable ab system`，执行 `build_uboot`、`build_all`（含 `pack_misc`）；分区偏移变化，
所有镜像需重新打包并全量烧录。Linux 下 `update_misc spinand set_active b` 重启切到 B 槽。

## 更新与迁移

旧的 0008–0028 Wi-Fi/SDK 系列已用 revert 撤销，新的 0008–0020 替代它；
本次 0027/0028 是基于远端已有 0022–0026 的 BF01 早期录像功能补丁，
不是恢复或重复旧系列。
已有 SDK 应先保存本地源码改动，再使用仓库管理流程恢复 manifest 基线并应用新系列；
不要在有未保存修改的 SDK 上直接执行强制 reset 或 `--applypatch --force`。

拉取 BSP 和应用补丁不会自动更新本机生成的 `build/.config`。
编译前应加载 BF01 fastboot 板级配置，确认 `CONFIG_ATBM6461_BF01=y`，
再编译 osdrv，检查 rootfs 中的驱动和 `mnt/system/wifi` 工具后打包。

补丁编号全局唯一且连续，`repos --applypatch` 按仓库过滤并按编号应用。0048–0052 是在 0047 之后顺延分配的一组启动时间与 rootfs 压缩补丁，内部 SDK 使用相同编号。
IPCamera、个人说明文档、真实网络凭据和编译产物不在本次同步范围。

## 0038：ION 的 RTOS 预留隔离

`0038-linux_5.10--fix-ion-exclude-rtos-reservation.patch` 修复 carveout 驱动只调整
清零范围、但分配池和统计仍包含完整 ION 的问题。分配池改用扣除 RTOS 预留后的
起始地址、长度及 `total_size`，并检查非法预留及建池失败；不是放宽应用的隔离检查。
该补丁不改变内核导出接口或模块结构体布局。修改 ION 总容量时，FIP、RTOS、Linux
设备树必须使用同一内存图，不能只替换应用或混刷不同内存布局的镜像。

BF01 当前 AliOS 的实际多媒体分配来自独立 `ALIOS_RESV` 堆，故板级
`FREERTOS_RESERVED_ION_SIZE=0`，Linux `ION_SIZE=40 MiB`，不再扣除通用 fast-image
默认的 13.625 MiB。此补丁仍对确实存在预留的配置执行隔离；零预留不缩小分配池。
详见 `../docs/BF01_ION40_FINAL.md`，旧 48/56 MiB 说明为历史记录。

## 0039：BF01 画面时间戳配置内置

`0039-cvi_alios--feat-generate-bf01-timestamp-configuration.patch` 在编译已选中的
BF01 fastboot pipeline 前，从应用 `cv1815ja_bf01_gc4683.ini` 的 `[boot_timestamp]`
生成小核配置头文件。生成器及 `out` 头文件搜索路径随 BSP 定制目录提供。
不新增分区、不依赖 A/B 布局已删除的 CFG，也不在首拍路径等待 Linux 参数。
切换开关、格式或时区后需重新编译并更新小核镜像；生成器失败会中止构建。
此补丁不改变 ISP bypass、VI/VPSS/VENC pipeline、首拍预热或 ION 配置。
配套 BF01 定制代码在 JPEG 和录像编码前叠加 RTC 时间，640×640 AI 输入不叠加；
支持开关、三种日期格式及 UTC 偏移。RTC 无效时隐藏水印，拍录照常进行。
RTC 首次校时、走时校准及断电保时仍需产品/原厂方案，本功能不解决断电丢时。
应用侧配置和校时接口不在本次 SDK/BSP 提交内，集成时需使用配套应用版本。

## 0040：补齐 POSIX 线程调度查询声明

`0040-cvi_alios--fix-pthread-getschedparam-declaration.patch` 为 SDK 的公共
`pthread.h` 补齐已实现、且已由 `libposix.a` 导出的 `pthread_getschedparam`
声明，修复时间戳准备线程在 `-Werror=implicit-function-declaration` 下的编译错误。
只补充函数声明，不修改实现、线程优先级或首拍时序，也不关闭编译告警。

## 0041：保留 RTOS 压缩参数解析

`0041-cvi_alios--fix-postbuild-compression-argument-parsing.patch` 为
`aft_build.sh` 补齐 yoctools 传入的 `-u` 带参选项，避免其参数值提前终止
`getopts`，导致后续 `-a` 中的 `CONFIG_COMPRESS_RTOS_BIN:1` 未被解析。
保持现有 LZ4 压缩格式和未压缩 `prim` 的打包流程，不修改内存图或首拍 pipeline。
只消费 `-u` 参数，不新增用户参数功能；无需更换压缩算法或修改 FSBL 解压配置。

## 0042：主控与 Wi-Fi 双向通讯的完整驱动支持

`0042-osdrv--feat-wifi-add-bidirectional-host-integration.patch` 将主控与 Wi-Fi
通讯所需的 SDK 驱动修改作为一个完整功能交付，包含接入过程中的配套修复：

- 为 `0x083B` 主动报文提供独立 ioctl 接收队列，不通过向模组发送空字符串轮询。
- 为 `0x003B` Direct Buffer 实现有界应答读取、发送长度检查和正确的块对齐扩容。
- probe 时检查主机与卡端 SDIO 位宽，不一致时恢复通讯；启动收包根据固件就绪
  状态同步，不再固定丢弃前四包。
- Linux RHEA SDIO 驱动绑定后由后台 worker 反复进行真实 WSM 握手，等待启动
  通知超时为 1000ms；失败清理完成后间隔 1000ms 重试，不通过反复卸载驱动恢复。
- 每轮重新检查 SDIO function、位宽及块大小；握手成功后才发布 wlan0 与控制
  后端就绪状态，通过 `bf01_startup_state` sysfs 属性报告状态、次数和错误。
- WSM 未就绪时总线读写失败快速返回外层 worker，避免嵌套长时间重试；失败
  按初始化进度释放资源，移除驱动时同步取消 worker，握手成功后的重试策略不变。
- 启动期首个 CMD53 错误锁存后阻止后续传输，RX/TX 休眠等待清理线程停止并回收，
  避免 FIFO 收包线程反复抢占 host；控制读取失败不再继续 IRQ 配置读写。
- BF01 超时路径不再为打印寄存器重新获取 host 锁；function 使能后再次验证卡端
  位宽，发现中途复位/失配则返回外层重新准备，保留 1 秒通知超时与清理后 1 秒重试。
- 打开主控网口时先读取并保留模组 TCP 端口过滤表，只补充 ICMP/ARP/DNS 标志；
  读写失败明确返回错误，避免覆盖模组已建立的云端连接所需端口。

接收队列最多 16 条，每条 JSON 最多 1600 字节；队列满时丢弃新报文并限速告警。
当前主控发送 JSON 上限为 1595 字节，超长返回错误而不是截断。
此补丁接续既有 osdrv 补丁系列至 0020，正式协议处理、分片拼接和 RTSP 推流
由配套 `ipcamera_bf01` 生产程序提供，不包含在 SDK 驱动补丁中。
重新编译、打包时须使用更新后的 `atbm6461_wifi_sdio.ko`，不能只更新应用二进制。
2026-11-12 已把配套 IPCamera 构建脚本的最新后台握手补丁合入本补丁，不另拆
功能编号。已应用旧版 0042 的源码不能再次叠加此完整补丁，应在干净的 SDK 基线
上重放补丁系列，并先保留现有未提交改动。IPCamera 隔离构建脚本只检查并编译
SDK 现有驱动源码，不再携带或自动应用驱动补丁；缺少新版 0042 所需功能时
明确报错，不会兜底打补丁或复用旧 ko。
2026-11-13 将启动失败后恢复停在第 1 轮的问题修复合入同一 0042，并验证从
旧 0042 的前置基线重放后，8 个驱动文件与当前 SDK 源码逐字节一致。
电池供电现场发现卡端 IOEx/IORx/IF 均为 0、主机仍为 4-bit；主控恢复卡死已定位，
但首次卡端配置失效的物理来源仍需同步开机串口或供电测量，不能据此认定欠压。
ARM 编译与隔离故障回归不能代替两种供电方式的真实冷启动验收。
不修改模组固件、板级 pinmux、内存布局、AI 门控或抓拍策略；不包含测试代码、
实收凭证或编译产物。

## 0043：RTC ADC 通道与同步读取超时修复

`0043-cvi_alios--fix-adc-rtc-channel-selection-and-timeout.patch` 修复小核公共
ADC 驱动，配套已存在的 BF01 `PWR_VBAT_DET` 启动采样：允许 RTC 设备 1 的通道 3，
统一通道选择、占用检查和释放的单通道掩码，先校验范围，并将毫秒计时的同步读取
超时从 1000000 改为 1000。保留其他通道及 EFUSE 校准，不更改板级采样开关或阈值。

该补丁影响公共 AliOS ADC 驱动，不局限 BF01；需重编小核并更新相关镜像。
当前板级源码启用一次采样、截止值为 0，不通过该比较触发低电关机；电压换算、
通道实测及有效低电保护未在本次整理中完成验收，见 `../docs/BF01_PWR_VBAT_ADC.md`。

## 0044：RTC 电压检测控制寄存器初始化

`0044-fsbl--fix-rtc-clear-power-vbat-detect-control.patch` 将 FSBL 公共 CV181X
路径的 `RTC_EN_PWR_VBAT_DET`（`0x050260d0`）由仅清 bit 2 改为整字写 0，
固化要求的启动默认值。它不保留其他位，也没有 BF01 专用条件；其他板型复用前
必须核对电源设计。这不是 ADC 通道采样修复，也不能作为现场掉电根因已确认的证据。
需重编 FSBL 和对应 FIP，仅替换应用不会生效。

## 0045：SDIO 启动串口降噪与握手事件唤醒

`0045-osdrv--perf-wifi-quiet-startup-and-wake-on-handshake.patch` 接续最新 0042，
不重放或覆盖 0042 的后台握手、传输取消及安全关机功能：

- Linux RHEA SDIO 正常初始化信息降为 `KERN_DEBUG`，固件能力与长版本横幅也走
  同一入口。本板 `loglevel=4` 时不再同步输出这些串口信息，但 `dmesg` 仍可读取。
- 保留绑定、握手接受耗时和真实后端就绪三处 `KERN_INFO` 记录；增加
  `startup=event-v1` 绑定标识，实际传输失败、超时、重试和关机诊断仍保留。
- 已有 `atbm_dbg(ERROR)` 改走错误入口，避免真实错误被初始化信息的低级别隐藏。
- 收到并校验完整 WSM startup indication 后，发布真实 ready 状态并唤醒原有等待队列；
  不再等固定 `msleep(20)` 到期。保留 20 毫秒取消/故障检查兜底、1 秒通知预算及
  清理后 1 秒重试，不跳过位宽恢复、function enable、IRQ 或模组握手。

只改驱动及日志级别，不改应用、AI、时间戳、拍录或供电控制。新的 SDK 补丁已在
本机正向应用；不要在同一源码上再次叠加。需要重新编译并将新 ko 纳入 DATA 应用
安装及相应镜像，不能仅编译 U-Boot。依据、构建及真实板测边界见
`../docs/BF01_SDIO_STARTUP_OPT.md`；隔离编译和回归不是板端启动耗时验收。

## 0046 / 0047：APP 时间戳首拍启动缓存

`0046-fsbl--feat-bf01-load-timestamp-boot-settings.patch` 为BF01的普通/镜像
启动路径增加有界只读预加载，在释放小核前读取两个专用原始缓存槽；读取失败保持
启动可继续。`0047-build--feat-bf01-timestamp-boot-cache-images.patch` 生成
严格布局常量，并随小核构建自动打包两个缓存镜像。板级marker仅在BF01设置，
不复用媒体PARAM、RTC寄存器或A/B的misc，不改抓拍/AI/直播。

两补丁需配套BSP新布局、共享头/生成器/小核定制及应用的JSON派生缓存写入。
SYSTEM尾部缩小512KiB，新建两个256KiB槽，DATA物理位置不变但mtd8改mtd10，
需完整重建相关引导参数及两套A/B挂载脚本；不能在线截断旧UBI或只更新应用。
首次升级保留APP参数需从实存JSON生成种子，详见
`../docs/BF01_TIMESTAMP_BOOT_SETTINGS.md`。当前SDK已正向修改；本机回归和
构建不等于刷机、真实APP交互或首拍媒体验收，本次未进行板端写入。

## 0048–0050：启动时间打点

三个仓库各一笔，构成完整 boottime 测量链；不改板级配置，可单独应用。

- `0048-u-boot-2021.10--fix-spl-record-kernel-start-time-in-the-SPL-fast-boo.patch`：
  `arch/arm/lib/spl.c` 的 ARM64/ARM32 `jump_to_image_linux()` 在跳转内核前记录
  `kernel_start`；`arch/arm/lib/bootm.c` 的写点提前到设备移除与 cache/MMU 拆除之前。
  BF01 快启由 SPL 直接起内核、不经过 `bootm`，此前该字段恒为 0。
- `0049-linux_5.10--fix-cost_time-always-build-the-time-record-helpers-a.patch`：
  `cost_time.o` 改为无条件编译；`struct _time_records` 补第 14 个字段
  `user_process_init_start`；`run_init_process()` 去掉 `CONFIG_CVITEK_FASTBOOT`
  条件并分两次写 16 位字段；`read_time_ms()`/`read_time_us()` 改为 `uint64_t`，
  用 `do_div` 替代 `DIV_ROUND_UP`。
- `0050-fsbl--feat-bl2-add-boot-time-breakdown-prints-for-the-2nd-.patch`：
  `bl2_opt.c` 新增 `BLCP2ND/hdr=rd=crc=dcp=` 与 `UPL/` 分段耗时打印，
  `cvi_spinand.c` 新增 `SNAND/byp0=div=ctrl1=boot=flags=` 时钟状态打印；
  均用 `ERROR` 级别以穿透 `CONFIG_FSBL_LOG_LEVEL=0`。

应用 0048 需重编 U-Boot 并重新生成 `fip.bin`/`fip_spl.bin`；0049 需重编内核生成
`boot.itb`；0050 随 fsbl 编入 fip。板上验证 `kernel_start` 由此前恒为 0
变为约 12360ms，`kernel_run_init_start`/`user_process_init_start` 约 12750ms。
调优结束后应把 `BLCP2ND`/`UPL`/`SNAND` 三条打印降回 `NOTICE`。

## 0051：内核 watchdog 内置

- `0051-linux_5.10--feat-wdt-build-the-DW-watchdog-in-and-port-the-CVITE.patch`：
  把 `osdrv/interdrv/wdt/cv181x/cvi_wdt.c` 移植进 Linux 树
  `drivers/soc/cvitek/wdt/`，新增 `CONFIG_CV181X_WDT`（`select WATCHDOG_CORE`），
  保留 CVITEK 的 `cv_top_setting()`（TOP 寄存器 WDT 复位路由，
  0x03000008 / 0x03003004）。内核树自带的 `drivers/watchdog/dw_wdt.c`
  缺这段逻辑，不能直接开 `CONFIG_DW_WATCHDOG` 替代。
  板级 defconfig 需同时打开 `CONFIG_CV181X_WDT=y`，
  并把 `/mnt/system/ko/cv181x_wdt.ko` 从加载列表去掉。

## 0052：rootfs 压缩算法可配置

- `0052-build--feat-build-honor-CONFIG_ROOTFS_FORMAT_OPTIMIZATION-o.patch`：
  `build/Makefile` 的 spinand 分支原来固定 `-comp xz`，
  `CONFIG_ROOTFS_FORMAT_OPTIMIZATION` 只在 spinor 分支生效。
  改为 `ROOTFS_COMP_OPT := $(if $(findstring y,${CONFIG_ROOTFS_FORMAT_OPTIMIZATION}),-comp gzip,-comp xz)`，
  两个 mksquashfs 调用共用该变量。板级打开该选项时需同时打开内核
  `CONFIG_SQUASHFS_ZLIB=y`，否则 gzip 镜像无法挂载。
  实测 gzip 镜像由 8.8MB 增至 10.5MB，启动时间无可测差异。

## 0053：UBI 镜像给 fastmap 预留 PEB

- `0053-build--feat-build-add-fm-reserve-to-leave-PEBs-for-UBI-fastmap.patch`：
  `spinand_tool/mkubiimg.py` 新增可选参数 `--fm-reserve N`。给出该参数时放弃
  `vol_flags=autoresize`，显式写 `vol_size = internal_part_size - N * PEB`，
  在卷尾留出 N 个空闲 PEB 供 UBI fastmap 写 anchor。
  不带参数时行为与原来完全一致，生成的 ubinize 配置逐字节相同。

  背景：rootfs 卷带 `autoresize` 会占满几乎所有空闲 PEB，UBI 找不到 anchor 落点，
  每次 attach 都打印 `could not find any anchor PEB`。目前没有调用方使用该参数，
  板级仍保持现有布局，留作后续按设备粒度重试 fastmap 时使用。

## 0054：记录 rootfs 不用 lz4 的实测原因

- `0054-build--docs-build-record-why-BF01-rootfs-packs-with-gzip-inst.patch`：
  在 `ROOTFS_COMP_OPT` 上方补注释，记录 BF01 上 lz4 反而更慢的实测数据，
  避免后续被当作"更快的压缩算法"重新尝试。只改注释，不影响构建行为。

## 0055 / 0056：rootfs UBI fastmap

- `0055-build--feat-build-let-the-spinand-rootfs-image-carry-a-UBI-fastm.patch`：
  `Kconfig` 新增 `ROOTFS_UBI_FM_RESERVE`（int，默认 0），非 0 时把
  `--fm-reserve N` 传给 `mkubiimg.py`，rootfs 与 rootfs_b 两处打包共用；
  同时导出给 u-boot 编译。`create_automount.py` 生成的 `S10auto_mount`
  在 `ubiattach` 前把 `/sys/module/ubi/parameters/fm_autoconvert` 写 0。
- `0056-u-boot-2021.10--feat-spl-add-the-fastmap-UBI-module-parameter-to-the.patch`：
  `cvitek.mk` 在 `ROOTFS_UBI_FM_RESERVE` 非 0 时定义
  `CONFIG_UBI_FASTMAP_AUTOCONVERT`；`cv181x-asic.h` 的 `UBI_FM_ARGS`
  展开为 `" ubi.fm_autoconvert=1"` 并拼进 `ROOTARGS_FOR()` 三条分支。
  新宏必须登记到 `scripts/config_whitelist.txt`，否则编译报
  `Error: You must add new CONFIG options using Kconfig`。

`fm_autoconvert` 是全局模块参数，对 rootfs 打开后同样作用于 DATA。
DATA 是 autoresize 卷、`avail_eraseblocks` 为 0，每次 LEB 变更都会重试写
fastmap 失败，`ubi_wl_get_peb()` 从同一路径返回 `-ENOSPC`，实测把
`S10auto_mount` 从 540ms 拖到 3930ms。所以 `S10auto_mount` 必须在挂载 DATA
之前把它关掉，只有 rootfs 享有 fastmap。

fastmap 只在第一次启动时写入：`ubi_attach()` 末尾的
`ubi_notify_all(UBI_VOLUME_ADDED)` 会调用 `ubi_update_fastmap()`，此时空闲树
尚未擦好，首启仍走完整扫描并可能打印一次 anchor 错误；后续由 UBI 后台线程
写入。rootfs 只读，写一次即稳定。验证必须测第二次启动。

`--fm-reserve` 实测没有起作用：`ubi_wl_get_fm_peb()` 只从物理空闲树取块，
不看卷配额，预留的 PEB 被卷本身吸收，attach 后 `avail_eraseblocks` 仍为 0。
真正生效的是 `fm_autoconvert=1` 加上只读设备没有后续触发点。该参数保留无害，
命名与实际作用不符，后续可删或改。

板级配套（按板级目录直接交付）：

- `cv1815ja_bf01_spinand_fastboot_defconfig`：`CONFIG_ROOTFS_UBI_FM_RESERVE=24`。
- `linux/cvitek_cv1815ja_bf01_spinand_defconfig`：`CONFIG_MTD_UBI_FASTMAP=y`。

实测（热重启，`fsbl_start` 固定 11066ms）：`ubi0` attach 129→47ms
（`attached by fastmap`），内核 init 段 414→376ms，`S00boottime`
12335→12297ms，区间 1269→1231ms。DATA 完好，RTSP `live0` 拉 4 秒
62 帧 `seq_gaps=0`，dmesg 无 error。

## BF01 板级配置：内核内置模块与 rootfs 压缩

随 0048–0052 一起交付的板级配置改动，按板级目录直接交付，不新增公共仓库补丁：

`build/boards/cv181x/cv1815ja_bf01_spinand/`

- `cv1815ja_bf01_spinand_fastboot_defconfig`：打开 `CONFIG_ROOTFS_FORMAT_OPTIMIZATION=y`，
  内核压缩由 `CONFIG_KERNEL_LZMA` 改为 `CONFIG_KERNEL_LZ4`。LZ4 解压快约 690ms，
  镜像由 2.58MB 增至 3.62MB。
- `linux/cvitek_cv1815ja_bf01_spinand_defconfig`：打开 `CONFIG_SQUASHFS_ZLIB=y`
  （与 0052 的 gzip rootfs 配套）、`CONFIG_USB_DWC2=y`（原为 `=m`），
  并追加 `CONFIG_CV181X_{SYS,CLK_COOLING,IPCM,TPU,IVE,WDT}=y` 把这 6 个 osdrv
  基础驱动编进内核。
- `rootfs_script/clean_rootfs.sh`：给 `SYSTEM_DIR` 加空值与目录校验（此前空参数会让
  脚本对宿主机根目录执行 `rm -rf`）；打包时删除上述 6 个已内置的 `.ko`。

`ramdisk/rootfs/overlay/cv1815ja_bf01_spinand/system/ko/`

- `loadsystemko.sh`：`modules_seq` 置空。这些驱动已内置，`.ko` 不再存在。
- `bf01-modules`：insmod 前增加 `.ko` 文件存在判断。内置后 `cv181x_wdt` 的 sysfs 名是
  `cvi_wdt`，`cv181x_tpu`/`cv181x_ive`/`cv181x_clock_cooling` 没有 sysfs 条目，
  原判断不足以跳过，脚本带 `set -eu` 会让早启流程直接失败。

这套改动与原「通信与直播优先启动」方案并存：`S11bf01` 早启、`bf01-modules` 分组加载、
`rcP` 延迟都保留，只是不再加载已内置的驱动。板级实测内置后 `lsmod` 为空，
ipcamera 三路 RTSP 正常。

## BF01 板级 overlay：通信与直播优先启动

此项按板级目录直接交付，不新增公共仓库补丁：

- `etc/init.d/S11bf01`：DATA 应用及 `bf01-boot-priority` 标志存在时提前启动。
- `etc/init.d/S99user`：已有早启标志时不重复启动应用。
- `etc/init.d/rcS`、`rcP`：将普通网络、NTP、辅助守护进程和 SSH 延后；相机控制
  就绪后继续，直播时额外等待真实首帧标志，最长等待 12 秒，不把超时当作成功。
- `system/ko/bf01-modules`：基础、AI 按需、后置模块分组加载，保留互斥与关机检查。
- `system/ko/loadsystemko.sh`：有标志时使用基础组，无标志保持原模块集合；取消无条件
  清空 page cache，避免冷加载争用。

完整路径为 `ramdisk/rootfs/overlay/cv1815ja_bf01_spinand/`，依赖配套应用的
启动标志、AI/拍录取消及首帧状态维护；不能仅更新 BSP 就宣称完整直播优化交付。
本项不携带专用计时打印、测试程序或截图。构建和回归边界见
`../docs/BF01_LIVE_WAKE_PRIORITY.md`。

## 0059 BF01 升级包启动文件

`0059-build--fix-bf01-pack-upgrade-boot-files.patch` 使 BF01 的 `pack_upgrade`
在 ZIP 根目录附带 `fip.bin` 和 `ramboot.itb`，并记录到 `META/metadata.txt`。
分区表仍指定 `fip_spl.bin`，不要拿 `fip.bin` 替换它。附件缺失或为空时打包失败，
保留原包；可先运行 `build_uboot` 和 `build_ramboot` 生成附件。更新脚本后请重新
加载 `build/envsetup_soc.sh` 并选板；已有的 `upgrade/` 目录需从新 ZIP 重新解压。

## 0060 BF01 运行中 SDIO 失步恢复

`0060-osdrv--fix-bf01-runtime-sdio-recovery.patch` 接续最新 0042、0045。
已就绪后持续 CMD53 超时才触发总线恢复，拒绝旧会话句柄并重新等待 WSM；
网络 watcher 在相同进程内重新打开设备。须配套应用端构建、打包 rootfs，
同步更新 `atbm6461_wifi_sdio.ko`、`atbm_wifi_ctl`、启动脚本和协议服务。
