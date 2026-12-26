# android_kernel_tecno_mt6789

Pure GKI Linux **6.12.121 LTS** (`android16-6.12-lts`, `KMI_GENERATION=7`) kernel
source for the **TECNO Spark 20 Pro+ (`KJ7` / MediaTek Helio G99 Ultimate
`MT6789`)**, branch **`lineage-24.0-6.12`**.

- **Current branch (`lineage-24.0-6.12`):** Pure GKI `6.12.121-RoryKernel`
  source tree.
- **Legacy branch (`5.10`):** Preserved untouched for Linux 5.10 ROM builds.

Out-of-tree MediaTek 6.12 and KJ7 board kernel modules (`kernel_device_modules-6.12/`,
`vendor/mediatek/kernel_modules/`, `build/bazel_mgk_rules/`, panel/touch/NFC/flashlight
drivers) are maintained separately in
[`RapStuff/device_tecno_kj7-kernel-modules-6.12`](https://github.com/RapStuff/device_tecno_kj7-kernel-modules-6.12)
(`lineage-24.0-6.12`) so this repository remains a clean, pure GKI 6.12 tree.

## Base Kernel & In-Tree Features

- **Upstream base:** Android Common Kernel `android16-6.12-lts`
  (`Linux 6.12.121`, `KMI_GENERATION=7`).
- **Configuration:** `gki_defconfig` combined with
  `arch/arm64/configs/kj7_gki.fragment`.
- **In-tree features & KMI-preserving patches:**
  - **MamboSU** (`CONFIG_KSU=y`, `CONFIG_KSU_NOPRINTK=y`,
    `CONFIG_KSU_HACK_ARM64_BRANCH_LINK=y`, `CONFIG_KSU_LSM_SECURITY_HOOKS=y`,
    `CONFIG_KSU_FEATURE_ADBROOT=y`).
  - **BORE** burst-oriented EEVDF scheduler (`CONFIG_SCHED_BORE=y`).
  - Mainline **`ntsync`** (`CONFIG_NTSYNC=y`).
  - **Reflex** cpufreq governor (`CONFIG_CPU_FREQ_GOV_REFLEX=y`) and runtime
    frequency balancing support.
  - **ADIOS** I/O scheduler (`CONFIG_MQ_IOSCHED_ADIOS=y`; default stays
    `mq-deadline`).
  - **Kcompressd** (`CONFIG_KCOMPRESSD=y`).
  - **BBRv3** TCP congestion control (`CONFIG_DEFAULT_BBR=y`), default qdisc
    `fq`, `CAKE`, and TTL/HL netfilter targets.
  - **FunctionFS** (`f_fs.c`) spinlock backport for reliable USB/ADB
    reconnection after link resets.

## Checkout & Building

Check out this repository at `kernel/tecno/mt6789` in the Android source tree
using the `lineage-24.0-6.12` branch.

### Userspace UAPI Headers (Android ROM Trees)

```bash
make -C kernel/tecno/mt6789 O=out/headers ARCH=arm64 LLVM=1 LLVM_IAS=1 headers_install
```

### GKI Kernel Image

Build the GKI image via AOSP Kleaf (`//common:kernel_aarch64`) using
`gki_defconfig` + `arch/arm64/configs/kj7_gki.fragment` with AOSP Clang 20.0.0
(`r547379`). Prebuilt kernel outputs (`kernel`, `kernel-headers.tar.gz`,
`dtb/mt6789-kj7.dtb`, `dtbo.img`, and modules) are shipped in
[`RapStuff/android_device_tecno_kj7-kernel`](https://github.com/RapStuff/android_device_tecno_kj7-kernel)
(`lineage-24.0-6.12`).

## Companion Repositories (Linux 6.12)

Path | Repository | Branch
----:|:-----------|:------
`device/tecno/kj7` | `RapStuff/android_device_tecno_kj7` | `Shinkai-6.12`
`device/tecno/kj7-kernel` | `RapStuff/android_device_tecno_kj7-kernel` | `lineage-24.0-6.12`
`vendor/tecno/kj7` | `RapStuff/android_vendor_tecno_kj7` | `lineage-24.0-6.12`
`kernel/tecno/mt6789` | `RapStuff/android_kernel_tecno_mt6789` | `lineage-24.0-6.12`
`kernel/tecno/kj7-modules` | `RapStuff/device_tecno_kj7-kernel-modules-6.12` | `lineage-24.0-6.12`

## License

GPL-2.0-only with `Linux-syscall-note` (see [`COPYING`](COPYING) and
[`LICENSES/`](LICENSES/)).
