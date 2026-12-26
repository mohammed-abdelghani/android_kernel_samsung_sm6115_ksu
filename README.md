# Samsung SM6115 (bengal) Kernel + KernelSU-Next

A custom Android Linux kernel for the Samsung SM6115 (Snapdragon 662,
codename "bengal", LineageOS target `gta4l`) with
[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
integrated for root access, including root-hiding hardening patches.

- Base: Android Linux kernel **4.19.325** (arm64, built with LLVM/Clang 12)
- KernelSU flavor: KernelSU-Next **legacy** line, UAPI version 4,
  syscall-table hook method (`CONFIG_KSU_SYSCALL_TABLE_HOOK=y`)
- Target ROM: LineageOS 24 / Android 17 (`gta4l`), boot image header v2

> **Status:** the kernel builds successfully in CI, but has **not yet been
> boot-tested on a device**. Flash at your own risk and keep a known-good
> boot image for recovery.

## Features

- KernelSU-Next built-in (`CONFIG_KSU=y`) with syscall table hook
- Root-hiding patches:
  - `kallsyms` filtering of all `ksu_*` / `kernelsu_*` symbols for
    non-allowlisted apps
  - SELinux LSM name and `selinux_hide` kthread renamed
  - `/proc/config.gz` restricted to root-only (`0400`)
- Samsung/Qualcomm techpack drivers (`techpack/`, `drivers/samsung/`)
- GitHub Actions build with toolchain and `out/` caching, plus an
  optional job that repacks a stock LOS `boot.img` with the new kernel

## Requirements

Builds run on **GitHub Actions only** -- this tree is not meant to be
built on a workstation.

| Tool | Version |
|---|---|
| OS (CI runner) | ubuntu-22.04 |
| Compiler | LLVM/Clang 12.0.0 (`llvmorg-12.0.0` release tarball) |
| Cross prefix | `aarch64-linux-gnu-` (binutils only; clang does the compile) |
| Kernel | `make LLVM=1 ARCH=arm64` |
| Defconfig | `arch/arm64/configs/vendor/bengal-perf_defconfig` + `gta4l-common.config` |
| Python | 3.x (boot image repack job only) |

For on-device use you also need a KernelSU-Next userspace:
`ksud` (aarch64-linux-android) at `/data/adb/ksud` and the KernelSU
Manager APK from a regular KernelSU-Next release.

## Build

### Option A: GitHub Actions (recommended)

1. Push a commit to `main` (or any branch) -- the `build-kernel`
   workflow runs automatically.
2. Or trigger manually:

   ```bash
   gh workflow run build-kernel.yml \
     -f defconfig="vendor/bengal-perf_defconfig vendor/gta4l-common.config" \
     -f boot_image_url="https://mirrorbits.lineageos.org/full/gta4l/20261220/boot.img"
   ```

   Setting `boot_image_url` enables the `package-boot` job, which
   downloads the stock LOS `boot.img`, swaps in the new kernel
   (preserving ramdisk, cmdline, dtb and header offsets), and uploads
   a ready-to-flash `boot-<sha>` artifact.

3. Download the artifact:

   ```bash
   gh run download <run-id> -n kernel-<sha>   # kernel-artifacts.tar.gz
   gh run download <run-id> -n boot-<sha>     # boot-new.img (if repacked)
   ```

### Option B: manual build (reference only)

The equivalent commands, for documentation purposes -- per project
rules these are exercised on CI, not locally:

```bash
git clone --recursive https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu.git
cd android_kernel_samsung_sm6115_ksu

# Toolchain: LLVM 12.0.0 ubuntu-20.04 tarball, then:
export PATH="$PWD/clang/bin:$PATH"

mkdir -p out
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- \
     vendor/bengal-perf_defconfig vendor/gta4l-common.config
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- -j"$(nproc)" all
```

Outputs: `out/arch/arm64/boot/Image{,.gz,-dtb}`, `*.dtb` / `*.dtbo`,
`vmlinux`, `System.map`, `.config`, and all `.ko` modules.

## Flashing and usage

Flash the repacked `boot.img` (or your device's `boot`/`vendor_boot`
partition, depending on the Android version) via fastboot or your
recovery:

```bash
fastboot flash boot boot-new.img
fastboot reboot
```

After boot, install the KernelSU Next manager APK. Expected results:

```bash
# as root / allowlisted app: KSU symbols visible
cat /proc/kallsyms | grep -i ksu | head
# ksu_... (many entries)

# as a normal app: nothing leaks
cat /proc/kallsyms | grep -i ksu   # empty
cat /sys/kernel/security/lsm      # no "ksu" entry
cat /proc/config.gz               # permission denied
```

The `su` binary and per-app root profiles are managed through the
KernelSU Manager UI.

## Project layout

```
arch/arm64/configs/vendor/   device defconfigs (bengal*, gta4l fragment)
KernelSU-Next/               vendored KernelSU-Next kernel + uapi sources
drivers/kernelsu             symlink -> ../KernelSU-Next/kernel
techpack/, drivers/samsung/  Samsung/Qualcomm platform drivers
.github/workflows/           CI: kernel build + boot.img repack
Documentation/               upstream kernel docs
```

## Configuration

Kernel configuration lives in the vendor defconfigs plus the
`gta4l-common.config` fragment. Key options (verified by CI after
`olddefconfig`, build hard-fails if missing):

```
CONFIG_DRV_SAMSUNG=y
CONFIG_TOUCHSCREEN_HIMAX_COMMON=y
CONFIG_KSU=y
CONFIG_KSU_SYSCALL_TABLE_HOOK=y
CONFIG_KALLSYMS_ALL=y
CONFIG_SECURITY_SELINUX=y
```

Boot repack inputs (CI `workflow_dispatch` fields) are documented in
`.env.example` as a reference template; there are no secrets -- all
values are public URLs and defconfig names.

## Testing

There is no unit test suite. Verification is:

1. CI build must succeed (config grep checks + full compile).
2. On-device boot test: device reaches launcher, Manager detects root.
3. Leak checks listed under [Flash and usage](#flashing-and-usage).

## Environment variables

See `.env.example`. The variables below are accepted as `workflow_dispatch`
inputs or shell exports for a manual build; none are secrets.

| Variable | Default | Description |
|---|---|---|
| `DEFCONFIG` | `vendor/bengal-perf_defconfig vendor/gta4l-common.config` | space-separated make targets |
| `KBUILD_OUTPUT` | `out/` | kernel build output dir |
| `ARCH` | `arm64` | target architecture |
| `CROSS_COMPILE` | `aarch64-linux-gnu-` | cross toolchain prefix |
| `LLVM` | `1` | build with clang/lld |
| `BOOT_IMAGE_URL` | *(empty)* | stock LOS boot.img for repacking |
| `CLANG_URL` | llvmorg-12.0.0 tarball | toolchain download URL |
| `TOOLCHAIN_DIR` | `clang/` | extracted toolchain location |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: one logical
change per commit, ASCII-only in code/docs, and let CI verify every
change -- do not build or flash locally without need.

## Reporting issues

Open an issue on
[GitHub](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/issues)
and include:

- device model / Android version / LOS build
- which boot image was flashed (CI `boot-<sha>` artifact or manual)
- `dmesg` output around boot and any KSU-related errors
- whether the device bootloops (and the stock boot.img used to recover)

## License

- Kernel tree: **GPL-2.0** with `Linux-syscall-note`
  (see `COPYING`, `LICENSES/`)
- KernelSU-Next sources under `KernelSU-Next/`: see
  `KernelSU-Next/LICENSE`

---

[![build-kernel](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/actions/workflows/build-kernel.yml/badge.svg)](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/actions/workflows/build-kernel.yml)
