# bf01 BSP 拉码与编译

## BF01 rootfs 应用早启

配合 `ipcamera_bf01` 的 rootfs 版本，`clean_rootfs.sh` 在打包时调用应用的
`scripts/install-preview.sh`，将程序、`param_config.ini`、模型、动态库和辅助脚本放入只读 `/app`。
必须先执行应用的 `make ipcamera install`，否则 rootfs 打包报错，不再静默漏装应用。
`S09bf01` 在 `S10auto_mount` 挂载 DATA 前经 `S11bf01` 启动 `/app/auto.sh`；
`early-started` 和监督器锁防止 S11/S99 重复启动。没有 `/app` 的旧镜像保留 DATA 入口。
`rcS` 仅在确认 `/` 是 `ubiblock0_0` 上的只读 SquashFS、预读为默认 128 KiB 且 `/app` 早启就绪时，
在 S09 至 S10 期间暂时关闭通用预读，让 SquashFS 按压缩块填充页缓存。S10 返回或 rcS 退出时恢复，
不覆盖其他流程已调整的非零值。检查 `/run/bf01-data-startup.log` 中的预读值、启动时间及根设备累计读取扇区数。
沿用提交 `3fe4c9b` 的内核内置模块和压缩配置，不调整分区或 DATA 挂载脚本。
公共 SDK 的 `build/Makefile` 需应用该提交携带的 `0052` 补丁，spinand 才会按
`CONFIG_ROOTFS_FORMAT_OPTIMIZATION=y` 生成 gzip rootfs；仅同步板级目录不够。

应用开始运行及早期 IPC 不依赖 DATA，策略性拍录仍等待可写分区上的已保存 APP 参数；
不会将配置写进只读 rootfs，也不会因 DATA 尚未挂载而按默认 AI 策略落盘。
Wi-Fi 分支单独等待 DATA，rootfs 相机分支取消原先最多 8 秒的 Wi-Fi 服务等待。
只需重新编译应用并打包 rootfs/升级镜像，本次无新增内核、小核、U-Boot 编译要求。
实机启动耗时需单独冷启动验收；修改 `/mnt/data/ipcamera` 不会更新 `/app/ipcamera`。

卓昊（zhuohao）bf01 项目 BSP。

- 芯片/板型：**CV1815JA_BF01**（CV1815JA，ARM，SPI NAND 启动）
- DDR：**外挂 256MB**（external DDR3）
- NAND：**256MB**
- SDK 基线：sophgo `cv18xx-v4.2.x` 分支，2026-08-24 快照（`weekly rls 2026.08.24`）

CV1815J 外挂 DDR 支持已包含在上述 SDK 基线中，无需额外补丁（`patches/` 为空）。

## 目录说明

- `manifest/sdk-github-cv181x_v4.2.0.xml`：BSP 仓库清单（github `sophgo`，`cv18xx-v4.2.x` 分支，含 host-tools）
- `manifest/git_version_github_cv181x_2026-08-24.txt`：版本快照（各仓 commit）
- `manifest/repo_config`：`repos` 脚本配置
- `patches/`：项目补丁（当前为空）
- `scripts/repos`：仓库管理脚本
- `scripts/sync.sh`：板卡定制同步脚本（build 板卡目录 + cvi_alios 小核定制；ramdisk 板级 overlay 按需，未创建时自动跳过）
- `build/boards/cv181x/cv1815ja_bf01_spinand/`：板卡配置
- `cvi_alios/solutions/normboot/customization/cv1815ja_bf01_spinand/`：小核（RTSmart/alios）定制 pipeline，`defconfig` 已选中 `CONFIG_CV1815JA_BF01_SPINAND`

## 板卡目录说明（build/boards/cv181x/cv1815ja_bf01_spinand）

- `memmap.py`：`DRAM_SIZE = 256 * SIZE_1M`（外挂 DDR 256MB）
- `partition/partition_spinand.xml`：256MB NAND 分区表，合计 252MB
  （fip 2.5M / 2nd 3M / BOOT 8M / MISC 384K / ENV+BAK 256K /
  ROOTFS 70M / SYSTEM 40M / CFG 4M / DATA 124M），留坏块管理余量
- `config.json`：`C906B + SPINAND 256MB + External DDR3 256MB (CV1815JA_BF01)`
- `linux/`、`u-boot/`、`rootfs_script/` 为指向 `default/` 的相对软链接

## 使用方式（在新建 SDK 目录执行）

先 clone 本仓库，再软链接到 SDK 工作目录：

```bash
git clone https://github.com/mayi631/bf01_bsp
mkdir -p <sdk_workdir> && cd <sdk_workdir>
ln -s <bf01_bsp 的绝对路径> bf01_bsp
```

## 拉取代码并复现到快照版本

```bash
cd <sdk_workdir>
./bf01_bsp/scripts/repos --bsp --gitclone --reproduce
```

脚本按 `sdk-github-cv181x_v4.2.0.xml` 从 github 拉取代码，
并把每个仓库 checkout 到 `git_version_github_cv181x_2026-08-24.txt` 记录的 commit。

## 同步板卡定制

```bash
./bf01_bsp/scripts/sync.sh          # 正向同步：bf01_bsp → SDK（build 板卡目录 + cvi_alios 小核定制）
./bf01_bsp/scripts/sync.sh -c       # 检查是否已同步（repos --check-env 最后一步会调用）
./bf01_bsp/scripts/sync.sh -r       # 反向同步：SDK 改动回写 bf01_bsp
```

## 打补丁

```bash
./bf01_bsp/scripts/repos --applypatch
```

当前 `patches/` 为空，正常执行无补丁可打。

## 环境检查

```bash
cd <sdk_workdir>
./bf01_bsp/scripts/repos --bsp --check-env
```

检查 clone/分支/commit/patch/submodule 是否完全同步（含 `sync.sh -c`）。

## 编译

```bash
export SCENES=1
source build/envsetup_soc.sh
defconfig cv1815ja_bf01_spinand    # 板卡目录需先经 sync.sh 同步进 SDK
clean_all
build_all
```

产物在 `install/soc_cv1815ja_bf01_spinand/`：`upgrade.zip` 烧录包及
`rawimages/*.spinand`、`fip.bin` 等。
