# reno4pro-kernel

OPPO Reno4 Pro 5G（PDNM00 / 项目号 19192，SM7250 lito v2）的自编 4.19 内核构建仓库（GitHub Actions）。

## 当前阶段：第 1 步「最小闭环」

- 源码基线：OPPO 官方开源 `oppo-source/android_kernel_oppo_sm7250` 分支 `oppo/sm7250_s_12.1_reno4_5g`（4.19.157，官方只发布了 Reno4 5G 分支，没有 PDNM00 独立源码）。
- 设备件：`oppo-source/android_kernel_modules_and_devicetree_oppo_sm7250` 同分支；构建时把其中 `kernel/msm-4.19/techpack/{camera,display,video}` 覆盖进内核树 `techpack/`（主仓库里 techpack 只有 stub）。
- 配置：`configs/reno4pro_stock.config` 来自实机 `/proc/config.gz`（ColorOS 12 F.06 宿主原厂内核 `4.19.157-perf+`）。
- **只改一处配置**：关闭 `CONFIG_MODULE_SIG_FORCE`（否则自编内核没有 OPPO 私钥，vendor 的 41 个已签名 `.ko` 全被拒载）。
- 工具链（与原厂 kernel banner 逐字一致）：`clang version 10.0.7 for Android NDK`（Qualcomm Snapdragon LLVM ARM Compiler 10.0.7，GitHub `sticpaper/Snapdragon-LLVM-ARM-Compiler-10.0.7-for-Android-NDK`，运行时用 libtinfo.so.6 软链兼容 libtinfo.so.5）+ AOSP GCC 4.9 预编译 GNU binutils 2.27（`GNU ld (binutils-2.27-bd24d23f) 2.27.0.20170315`，取自 LineageOS `android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9` 的 binutils）。
- 原厂 banner：`Linux version 4.19.157-perf+ ... (clang version 10.0.7 for Android NDK, GNU ld (binutils-2.27-bd24d23f) 2.27.0.20170315) #1 SMP PREEMPT ...`；本仓库产出除 build user/time 外与该工具链串一致。
- 除关闭 `MODULE_SIG_FORCE` 外**无任何源码/链接脚本补丁**（此前 LLD 时代需要的 .bss.rtic 搬移与 gsi CRC 占位补丁已全部删除；原版 GNU ld 2.27 直接按原生脚本完成链接）。
- 已知告警：modpost 仅一条 `EXPORT symbol "gsi_write_channel_scratch" version generation failed, symbol will not be versioned`，故 Module.symvers 中该符号 CRC 为 0x00000000；这是原版 genksyms 对该 union 参数解析失败的固有结果（无任何内核模块引用该导出时不影响加载）。
- 成功产物（run 51713160534）：Image 39,378,960 B，MD5 `1FA423C0B34BD28D39AA8D988E0AF861`；`kernel.release` = `4.19.157-perf+`；`config_final.txt` 为最终配置（`# Compiler: clang version 10.0.7 for Android NDK` 与原厂一致）。
- 硬约束：`kernelrelease` 必须是 `4.19.157-perf+`（原厂 `.ko` 的 vermagic 写死 `4.19.157-perf+ SMP preempt mod_unload modversions aarch64`，不一致会导致 Wi-Fi/音频/触控等 41 个模块全部拒载）。

## Reno4 5G 源码与 PDNM00（19192）的差异说明

- 代码就是同一套 SM7250/lito 平台代码；官方分支名虽叫 reno4_5g，但 modules/devicetree 仓库里项目 `19191` 的 `lito-mtp.dtsi` 明确写着
  `platform_support_project = <19191 19192 19193 19591>`、`platform_support_project_commandline = "19101boe_nt37800" ...`，
  并包含 `dsi-panel-oppo19101boe-nt37800-1080-2400-90fps.dtsi` 等面板 dtsi —— 即 19192（本机）的板级数据就在 19191 这套 DTS 里，没有单独的 19192 目录。
- 实机 device-tree 是通用 `qcom,lito-mtp`（Lito v2 MTP），板级差异走 dtbo overlay（`dtbo_idx=28`，面板 `oppo19101boe_nt37800_1080_2400_cmd`）。
- 因此第 1 步：**只编译 kernel Image**，dtb/dtbo/ramdisk 全部沿用原厂 boot 里的（不动 dtbo 分区）。
- 没有 PDNM00 专属 defconfig，所以直接用实机 `/proc/config.gz` 作为配置基线。

## 触发方式

`workflow_dispatch` 或 push 到 `main`；产物 artifact：`reno4pro-kernel-4.19.157-stock`（Image / kernel.release / Module.symvers / System.map / config_final.txt / build.log）。