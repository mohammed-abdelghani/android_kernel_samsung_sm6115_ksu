# Samsung SM6115 (bengal) Kernel + KernelSU-Next

[![build-kernel](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/actions/workflows/build-kernel.yml/badge.svg)](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/actions/workflows/build-kernel.yml)
[![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](COPYING)

A custom Android kernel for the Samsung SM6115 (Snapdragon 662,
codename **bengal**, LineageOS target `gta4l`) with
[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
built-in for root access, plus root-hiding hardening patches.

- **Kernel:** Android Linux 4.19.325, arm64, LLVM/Clang 12
- **Root:** KernelSU-Next legacy line, UAPI v4, syscall-table hook
- **Target:** LineageOS 24 / Android 17 (`gta4l`), boot header v2

> **Status:** builds green in CI, **not yet boot-tested on a device**.
> Keep a known-good boot image before flashing.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Build](#build)
- [Flash and verify](#flash-and-verify)
- [Configuration](#configuration)
- [Environment variables](#environment-variables)
- [Project layout](#project-layout)
- [Testing](#testing)
- [Contributing](#contributing)
- [Reporting issues](#reporting-issues)
- [License](#license)

## Features

- KernelSU-Next built-in (`CONFIG_KSU=y`) via syscall table hook
- Root-hiding patches:
  - `kallsyms` filtered for `ksu_*` / `kernelsu_*` symbols for
    non-allowlisted apps
  - SELinux LSM name and `selinux_hide` kthread renamed
  - `/proc/config.gz` restricted to root-only (`0400`)
- Samsung/Qualcomm techpack drivers (`techpack/`, `drivers/samsung/`)
- CI with toolchain + `out/` caching and an optional job that repacks a
  stock LOS `boot.img` into a flashable image

## Requirements

Builds run on **GitHub Actions only** -- this tree is not meant to be
built on a workstation.

| Tool | Version |
|---|---|
| CI runner | ubuntu-22.04 |
| Compiler | LLVM/Clang 12.0.0 (`llvmorg-12.0.0` tarball) |
| Cross prefix | `aarch64-linux-gnu-` (binutils only; clang compiles) |
| Make | `make LLVM=1 ARCH=arm64` |
| Defconfig | `vendor/bengal-perf_defconfig` + `gta4l-common.config` |
| Python | 3.x (boot repack job only) |

On-device root additionally needs KernelSU-Next userspace:
`ksud` (aarch64-linux-android) at `/data/adb/ksud` and the KernelSU
Manager APK from a regular KernelSU-Next release.

## Build

### GitHub Actions (recommended)

The `build-kernel` workflow runs on every push to `main`. To trigger it
manually, including boot image repacking:

```bash
gh workflow run build-kernel.yml \
  -f defconfig="vendor/bengal-perf_defconfig vendor/gta4l-common.config" \
  -f boot_image_url="https://mirrorbits.lineageos.org/full/gta4l/20261220/boot.img"
```

`boot_image_url` enables the `package-boot` job: it downloads the stock
LOS `boot.img`, swaps in the new kernel while preserving ramdisk,
cmdline, dtb and header offsets, and uploads a flashable
`boot-<sha>.img` artifact.

Download artifacts:

```bash
gh run download <run-id> -n kernel-<sha>   # kernel-artifacts.tar.gz
gh run download <run-id> -n boot-<sha>     # boot-new.img (if repacked)
```

### Manual build (reference)

Equivalent commands, documented for completeness -- per project rules
they run on CI, not locally:

```bash
git clone --recursive https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu.git
cd android_kernel_samsung_sm6115_ksu

# LLVM 12.0.0 ubuntu-20.04 toolchain, then:
export PATH="$PWD/clang/bin:$PATH"

mkdir -p out
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- \
     vendor/bengal-perf_defconfig vendor/gta4l-common.config
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- -j"$(nproc)" all
```

Outputs: `out/arch/arm64/boot/Image{,.gz,-dtb}`, `*.dtb`/`*.dtbo`,
`vmlinux`, `System.map`, `.config`, and all `.ko` modules.

## Flash and verify

Flash the repacked `boot.img` (or the correct partition for your
Android version) and reboot:

```bash
fastboot flash boot boot-new.img
fastboot reboot
```

Install the KernelSU Manager APK, grant root to an app, then verify
the hiding patches:

```bash
# as root / allowlisted app -- symbols visible (by design)
cat /proc/kallsyms | grep -i ksu | head

# as a normal app -- nothing should leak
cat /proc/kallsyms | grep -i ksu    # empty
cat /sys/kernel/security/lsm       # no "ksu" entry
cat /proc/config.gz                # permission denied
```

## Configuration

Kernel config lives in `arch/arm64/configs/vendor/` defconfigs plus the
`gta4l-common.config` fragment. CI hard-fails if these are missing
after `olddefconfig`:

```
CONFIG_DRV_SAMSUNG=y
CONFIG_TOUCHSCREEN_HIMAX_COMMON=y
CONFIG_KSU=y
CONFIG_KSU_SYSCALL_TABLE_HOOK=y
CONFIG_KALLSYMS_ALL=y
CONFIG_SECURITY_SELINUX=y
```

## Environment variables

No secrets are used anywhere. See `.env.example` for a copy-paste
template; these map to `workflow_dispatch` inputs and shell exports.

| Variable | Default | Description |
|---|---|---|
| `DEFCONFIG` | `vendor/bengal-perf_defconfig vendor/gta4l-common.config` | space-separated make targets |
| `KBUILD_OUTPUT` | `out/` | build output dir (also CI cache path) |
| `ARCH` / `CROSS_COMPILE` / `LLVM` | `arm64` / `aarch64-linux-gnu-` / `1` | toolchain |
| `BOOT_IMAGE_URL` | empty | stock LOS boot.img for repacking |
| `CLANG_URL` / `TOOLCHAIN_DIR` | llvmorg-12.0.0 / `clang/` | toolchain source |

## Project layout

```
arch/arm64/configs/vendor/   device defconfigs (bengal*, gta4l fragment)
KernelSU-Next/               vendored KernelSU-Next kernel + uapi sources
drivers/kernelsu             symlink -> ../KernelSU-Next/kernel
techpack/, drivers/samsung/  Samsung/Qualcomm platform drivers
.github/workflows/           CI: kernel build + boot.img repack
Documentation/               upstream kernel docs
```

## Testing

No unit test suite. Verification is:

1. CI build green (config greps + full compile).
2. On-device boot to launcher; Manager detects root.
3. Leak checks under [Flash and verify](#flash-and-verify).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: one logical
change per commit, ASCII-only, and let CI verify every change.

## Reporting issues

Open an issue on
[GitHub](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/issues)
with: device model / Android / LOS build, the flashed image, `dmesg`
output, and recovery notes if it bootloops.

## License

- Kernel tree: **GPL-2.0** with `Linux-syscall-note`
  (see `COPYING`, `LICENSES/`)
- `KernelSU-Next/`: see `KernelSU-Next/LICENSE`
