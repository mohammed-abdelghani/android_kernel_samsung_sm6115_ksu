# Samsung SM6115 (bengal) Kernel + KernelSU-Next + SUSFS

[![build-kernel](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/actions/workflows/build-kernel.yml/badge.svg)](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/actions/workflows/build-kernel.yml)
[![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](COPYING)

A custom Android kernel for the Samsung SM6115 (Snapdragon 662,
codename **bengal**, LineageOS target `gta4l`) with
[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
built-in for root access and
[SUSFS](https://gitlab.com/simonpunk/susfs4ksu) v2.4.0 root-hiding
support, plus device-compatibility fixes required to run the
LineageOS vendor modules.

- **Kernel:** Android Linux 4.19.325, arm64, LLVM/Clang 12
- **Root:** KernelSU-Next `legacy` @ `aff55cb` (v3.4.2 line,
  UAPI 7), syscall-table hook
- **Hiding:** SUSFS v2.4.0 (sus_path, sus_mount, sus_kstat, uname
  spoof, cmdline/bootconfig spoof, open redirect, sus_map, symbol
  hiding)
- **Target:** LineageOS 24 / Android 17 (`gta4l`), boot header v2
- **Status:** boot-tested on device -- boots, all 32 sensors, audio,
  WiFi and vendor modules work; KernelSU Manager grants root;
  susfs4ksu module runs at boot.

## Contents

- [Features](#features)
- [Device compatibility fixes](#device-compatibility-fixes)
- [Requirements](#requirements)
- [Build (GitHub Actions only)](#build-github-actions-only)
- [Userspace setup on device](#userspace-setup-on-device)
- [Flash and verify](#flash-and-verify)
- [Configuration](#configuration)
- [CI caching](#ci-caching)
- [Project layout](#project-layout)
- [Contributing](#contributing)
- [Reporting issues](#reporting-issues)
- [License](#license)

## Features

- KernelSU-Next built-in (`CONFIG_KSU=y`) via syscall table hook
  (`CONFIG_KSU_SYSCALL_TABLE_HOOK=y`); 6/6 syscalls hooked at boot:
  `execve`, `execveat`, `faccessat`, `newfstatat`, `read`, `fstat`
- SUSFS v2.4.0 kernel-side support (`CONFIG_KSU_SUSFS=y` plus all
  SUSFS sub-options) with KernelSU-Next glue
- Root-hiding patches:
  - `kallsyms` filtered for `ksu_*` / `kernelsu_*` / `susfs` symbols
    for non-allowlisted apps
  - SELinux LSM name and `selinux_hide` kthread renamed
  - `/proc/config.gz` readable by `root:system` (`0440`) instead of
    root-only
- Vendor module compatibility for the stock LOS build (see below)
- Samsung/Qualcomm techpack drivers (`techpack/`, `drivers/samsung/`)
- CI with toolchain + `out/` caching and an optional job that repacks a
  stock LOS `boot.img` into a flashable image

## Device compatibility fixes

These changes were required to make the custom kernel work on the
device with the stock LineageOS vendor userspace. Each is a separate
commit; keep them when rebasing.

### `/proc/config.gz` permissions (commit `d1500e125`)

Stock config enables `CONFIG_IKCONFIG_PROC`, which created
`/proc/config.gz` as `0400 root:root`. Android `system_server`
(`MemInfoReader.getKernelUSedSizeKb`) reads it as the `system` group
and crashed with `Check failed: Kernel configs could not be fetched`,
causing a bootloop. Fix in `kernel/configs.c`: create the entry with
mode `0440` and `proc_set_user(..., GLOBAL_ROOT_UID, AID_SYSTEM)`.

### `CONFIG_MODVERSIONS=n` (commit `f44e7af16`)

The stock kernel was built with clang 22 + LTO + CFI + Shadow Call
Stack, producing a different `struct module_layout` CRC. With
`CONFIG_MODVERSIONS=y`, the kernel rejected **every** vendor `.ko`
module (`disagrees about version of symbol module_layout`), which
broke audio, the ADSP/CDSP remoteproc loaders and all 32 sensors.
The config fragment now sets `# CONFIG_MODVERSIONS is not set`.

### Vermagic check bypass (commit `d02ca8111`)

Vendor modules carry
`vermagic=4.19.325-cip137-st21-perf-gfd6d72d2f970 ... modversions`
while our kernel release is `...-g<our-sha>` and lacks the
`modversions` flag. With `MODVERSIONS=n`, `same_magic()` compares the
full version string, so every module failed with `Exec format error`.
`same_magic()` in `kernel/module.c` no longer does a full string
compare in the `#else` (non-MODVERSIONS) branch. It still verifies the
fields that carry real compatibility meaning -- the numeric kernel
release (`4.19.325`), the vermagic flags (`SMP preempt mod_unload
...`) and the arch (`aarch64`) -- and tolerates only the
module-side `modversions` flag and localversion suffix differences.
Modules built for a different kernel version, arch or flag set are
rejected with `ENOEXEC`.

Residual risk: this check only rejects obvious mismatches (wrong
kernel version, arch or flags). It does NOT guarantee ABI
compatibility -- with `MODVERSIONS=n` there is no symbol-CRC checking,
so a module that matches version/flags/arch but was built against a
different kernel config can still load and crash. This is inherent to
running stock vendor modules on a custom kernel; the config diff
artifact (`config-diff-<sha>`) exists to keep our `.config` close to
stock.

### `phys_from_virt` huge-page mappings (commit `3288478eb`)

KernelSU-Next's syscall-table hook patches `sys_call_table` through a
fixmap, which needs a virtual->physical translation. On 4.19 arm64 the
kernel image is mapped with 1GB PUD / 2MB PMD block descriptors, and
`pud_bad()`/`pmd_bad()` reject them before the leaf checks
(`pud_leaf`/`pmd_leaf` do not exist on 4.19). Result: `0/4 syscalls
hooked`. Fix in `KernelSU-Next/kernel/hook/patch_memory.c`: handle
`pud_sect()`/`pmd_sect()` and check sections before the `*_bad()`
gates. After the fix: `6/6 syscalls hooked`.

### `sys_read`/`sys_fstat` table hooks for init.rc injection
(commit `e9b63c780`)

KernelSU-Next injects `KERNEL_SU_RC` (the `ksud post-fs-data`,
`services`, `boot-completed` commands) by proxying init's reads of
`init.rc` and bumping its `st_size`. In kprobe mode this used a
`sys_read` pre-handler and a `sys_fstat` kretprobe; syscall-table mode
lacked both, so `ksud` never ran at boot and no module scripts
executed. Added `ksu_sth_read`/`ksu_sth_fstat` wrappers gated on
`current->pid == 1 && ksu_init_rc_hook`.

### execveat ksud handling in table mode (commit `20d150bf7`)

`ksu_handle_execveat_ksud()` detects `init second_stage`
(`apply_kernelsu_rules()` -- creates the `u:r:ksu:s0` SELinux domain --
plus `setup_ksu_cred()`) and zygote start (`on_post_fs_data` task
work). It was only reachable via execve kprobes, so in table mode the
sepolicy rules never loaded and `init` failed to exec
`/data/adb/ksud` with `cannot setexeccon('u:r:ksu:s0')` /
`exit status 6`. Added `ksu_handle_execveat_ksud_sth()` taking raw
user pointers and call it from the `execve`/`execveat` wrappers.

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

On-device root additionally needs KernelSU-Next userspace (see
[Userspace setup](#userspace-setup-on-device)).

## Build (GitHub Actions only)

The `build-kernel` workflow runs on every push to `main`. To trigger it
manually, including boot image repacking:

```bash
gh workflow run build-kernel.yml \
  -f defconfig="vendor/bengal-perf_defconfig vendor/gta4l-common.config" \
  -f boot_image_url="https://mirrorbits.lineageos.org/full/gta4l/20261227/boot.img"
```

`boot_image_url` enables the `package-boot` job: it downloads the stock
LOS `boot.img`, swaps in the new kernel while preserving ramdisk,
cmdline, dtb and header offsets, and uploads a flashable
`boot-<sha>.img` artifact.

Artifacts per run: `kernel-<sha>` (tarball with Image, dtbs, vmlinux,
System.map, .config, all .ko), `boot-<sha>` (flashable boot image,
repack job only), `config-diff-<sha>` (diff vs stock config).

```bash
gh run download <run-id> -n boot-<sha>     # boot-new.img
```

Manual build commands (reference only -- per project rules they run on
CI):

```bash
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- \
     vendor/bengal-perf_defconfig vendor/gta4l-common.config
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- -j"$(nproc)" all
```

Outputs: `out/arch/arm64/boot/Image{,.gz,-dtb}`, `*.dtb`/`*.dtbo`,
`vmlinux`, `System.map`, `.config`, and all `.ko` modules.

## Userspace setup on device

The kernel alone does nothing visible; KernelSU-Next needs its
userspace components. All files below were tested with KernelSU-Next
v3.4.2 and SUSFS module v1.5.2-R28.

### 1. `ksud` daemon binary

Download `ksud-aarch64-linux-android` from the KernelSU-Next release
matching the kernel line (v3.4.2 used here), then:

```bash
adb root && adb wait-for-device
adb push ksud /data/adb/ksud
adb shell "chmod 755 /data/adb/ksud"
```

The kernel injects `exec u:r:ksu:s0 root -- /data/adb/ksud <stage>`
commands into init.rc at `post-fs-data`, `nonencrypted`/`services`
and `sys.boot_completed=1`. No manual start is needed after reboot.

### 2. KernelSU-Next Manager APK

Install `KernelSU_Next_v3.4.2_*-release.apk` with `adb install`.
Open it once; it should report KernelSU working. Root is granted
per-app from the Superuser tab (default deny).

### 3. SUSFS userspace module

From `sidex15/ksu_module_susfs` release `v1.5.2+_R28`:

```bash
unzip ksu_module_susfs_1.5.2+.zip -d /tmp/susfs-module
adb push /tmp/susfs-module/susfs4ksu /data/adb/modules/susfs4ksu
adb shell "chmod -R 755 /data/adb/modules/susfs4ksu"
```

Also install the `ksu_susfs` binary (from
`sidex15/susfs4ksu-binaries`, universal branch) to
`/data/adb/ksu/bin/ksu_susfs` (the `ksud install` step normally
populates `/data/adb/ksu/bin/`). The module's `post-fs-data.sh`,
`service.sh` and `boot-completed.sh` run automatically via ksud and
apply the configured susfs features; logs land in
`/data/adb/ksu/susfs4ksu/logs/`.

## Flash and verify

Flash the repacked `boot.img` (this device has no fastboot; use
heimdall):

```bash
sudo heimdall flash --BOOT ~/boot-images/boot-new.img
```

Post-boot checks:

```bash
adb root && adb wait-for-device

# kernel + hooks
dmesg | grep -E 'sth:|second_stage|zygote' | head
# expect: "6/6 syscalls hooked", "/system/bin/init second_stage executed"

# ksud ran at boot stages (no "exit status 6" / setexeccon errors)
dmesg | grep -E 'ksud|exec [0-9]+ \(' | head -15

# susfs module logs exist and show stages ran
ls /data/adb/ksu/susfs4ksu/logs/
tail -30 /data/adb/ksu/susfs4ksu/logs/susfs.log

# kernel-side susfs responds
/data/adb/ksu/bin/ksu_susfs show version        # v2.4.0
/data/adb/ksud feature list                     # su_compat, selinux_hide ...
```

Leak checks (as a normal, non-allowlisted app):

```bash
cat /proc/kallsyms | grep -iE 'ksu|susfs'   # empty
cat /sys/kernel/security/lsm               # no "ksu" entry
cat /proc/config.gz                        # permission denied (0440 root:system)
ls /data/adb                               # permission denied
```

Root itself: grant an app in the Manager's Superuser tab, then run
`su -c id` inside that app -- expect `uid=0(root) gid=0(root)`.
`su` in a plain `adb shell` only works if the shell UID is allowlisted
or the `adb_root` feature is enabled; `adb root` already gives a root
shell on this userdebug build.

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
CONFIG_KSU_SUSFS=y
```

Notable gta4l fragment settings:

```
# CONFIG_MODVERSIONS is not set   # vendor .ko compatibility
CONFIG_KSU_SUSFS=y                # plus all SUSFS sub-options =y
CONFIG_KSU_SUSFS_ENABLE_LOG is not set
CONFIG_LOCALVERSION="-perf"       # matches stock vermagic base
# CONFIG_LOCALVERSION_AUTO is not set in the defconfig, but the merged
# config enables it, so releases carry a -g<sha> suffix; harmless
# because same_magic() ignores the localversion suffix (see above)
```

`arch/arm64/configs/vendor/stock-gta4l-los20261227.config` is the
stock LOS kernel `.config` pulled from the device; CI diffs the
generated config against it (`config-diff-<sha>` artifact) to catch
accidental option drift.

## CI caching

- Clang toolchain: cached under a fixed key (`clang-llvm-12.0.0-...`).
- Kernel `out/`: cached per commit (`kbuild-<sha>`) with restore-key
  `kbuild-`, so each build restores the newest snapshot and saves a
  fresh one. A `Prune old kernel build caches` step deletes every
  older `kbuild-*` entry before the post-job save, leaving exactly one
  cache (the latest). The job declares `permissions: actions: write`
  because cache deletion needs it (default token gets HTTP 403).
- Typical build time: ~24 min cold, ~12-14 min warm.

## Project layout

```
arch/arm64/configs/vendor/   device defconfigs (bengal*, gta4l fragment,
                             stock-gta4l-los20261227.config reference)
KernelSU-Next/               vendored KernelSU-Next kernel + uapi sources
drivers/kernelsu             symlink -> ../KernelSU-Next/kernel
techpack/, drivers/samsung/  Samsung/Qualcomm platform drivers
.github/workflows/           CI: kernel build + boot.img repack
Documentation/               upstream kernel docs
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: one logical
change per commit, ASCII-only, builds on GitHub Actions only.

## Reporting issues

Open an issue on
[GitHub](https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/issues)
with: device model / Android / LOS build, the flashed image, `dmesg`
output, and recovery notes if it bootloops.

## License

- Kernel tree: **GPL-2.0** with `Linux-syscall-note`
  (see `COPYING`, `LICENSES/`)
- `KernelSU-Next/`: see `KernelSU-Next/LICENSE`
