# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
for its release tags.

## [Unreleased]

## [v1.0.1] - 2026-12-29

### Added

- `same_magic()` in `kernel/module.c` now compares vermagic fields
  (numeric kernel release, flags, arch) instead of returning 1
  unconditionally; only an extra module-side `modversions` flag is
  tolerated. Does not guarantee ABI compatibility - see README
- KernelSU-Next version fallback pinned to upstream `legacy@aff55cb`
  values: `ksuver=33337`, tag `v3.4.0-legacy` (the vendored tree has
  no `.git`, so the git-derived version was previously reported as 1)

### Changed

- CI: `.config` check now also requires `CONFIG_KSU_SUSFS`,
  `CONFIG_KALLSYMS_ALL` and `CONFIG_SECURITY_SELINUX`
- CI: mkbootimg tools pinned to commit `d2bb0af5`; Clang tarball
  SHA-256 verified before extraction; clang cache key bumped to v3
- Docs: corrected vermagic safety claim, cache-key description and
  boot.img nightly dates (20261227)

## [v1.0.0] - 2026-12-29

First release. Custom kernel for Samsung SM6115 (bengal / LineageOS `gta4l`)
with KernelSU-Next root and SUSFS v2.4.0 hiding, built against the
LineageOS 24 nightly `20261227` boot image.

### Added

- KernelSU-Next `legacy` branch @ `aff55cb` (v3.4.2 line, UAPI 7)
  vendored into `KernelSU-Next/kernel` + `KernelSU-Next/uapi`,
  including UID policy snapshots, module blacklist, `shell_su_adb_only`
  feature, and the nolibc preinit runner
- SUSFS v2.4.0 kernel-side support (`CONFIG_KSU_SUSFS=y` and sub-options)
  with KernelSU-Next glue for kernel 4.19: supercall dispatch, init
  hook, setuid extra works
- Syscall-table hook mode support for kernels without kprobes:
  `sys_read`/`sys_fstat` wrappers for init.rc injection and execveat
  ksud handling with sepolicy rules applied
- `pud_sect()`/`pmd_sect()` handling in `phys_from_virt()` so section
  (block) mappings resolve on 4.19
- SM6115 hiding set: `proc_hide` kallsyms filter, LSM name
  `device_state`, `selinuxfsd` kthread name, pre-5.0
  `copy_to_kernel_nofault` fallback
- GitHub Actions `build-kernel` workflow with toolchain + `out/`
  caching (commit-SHA keys with `kbuild-` restore fallback and single fresh cache pruning) and a
  `package-boot` job that repacks a stock LOS `boot.img`
- Device-compat fixes: `MODVERSIONS=n` for vendor modules, vermagic
  check skip, `/proc/config.gz` readable by `root:system`, stock
  gta4l `.config` diffing in CI
- Documentation: README, CONTRIBUTING, userspace setup and flash guide

### Changed

- KernelSU-Next bumped from `v3.4.0-legacy` (`8af3d4f`) to `legacy`
  `aff55cb` so the driver speaks UAPI 7 and pairs with the v3.4.2
  manager

### Fixed

- `ksud` now auto-starts at boot (`post-fs-data`, `services`,
  `boot-completed`) under `u:r:ksu:s0` in syscall-table hook mode
- susfs4ksu module scripts run at boot (logs under
  `/data/adb/ksu/susfs4ksu/logs/`)
- Vendor `.ko` modules load (`Exec format error` / vermagic issues
  resolved)
- `/proc/config.gz` readable by system (fixes system_server crash)

### Known issues

- None observed within the tested scope (see release notes).

[Unreleased]: https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/commits/main
[v1.0.1]: https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/releases/tag/v1.0.1
[v1.0.0]: https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu/releases/tag/v1.0.0
