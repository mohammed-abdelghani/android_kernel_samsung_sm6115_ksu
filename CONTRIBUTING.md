# Contributing

Thanks for your interest. This repository is a Samsung SM6115 kernel tree
with KernelSU-Next integration; most contributions are kernel config
tweaks, driver fixes, KSU-Next updates, or CI improvements.

## Ground rules

- **One change, one commit.** Each commit must contain a single logical
  change. Do not batch unrelated edits.
- **ASCII only.** No emojis or non-ASCII/special symbols in code,
  comments, docs, or commit messages.
- **Let CI verify.** Builds, tests, and boot trials run on GitHub
  Actions only -- do not run `make`/kernel builds locally.
- **Don't commit generated files.** `.config`, `out/`, `*.o`, `*.ko`,
  and boot images are build artifacts (see `.gitignore`).
- **Config changes go through defconfig fragments.** Prefer editing the
  relevant `arch/arm64/configs/vendor/*` file over committing a local
  `.config`.

## Workflow

1. Fork the repository and create a branch:

   ```bash
   git clone --recursive https://github.com/mohammed-abdelghani/android_kernel_samsung_sm6115_ksu.git
   cd android_kernel_samsung_sm6115_ksu
   git checkout -b my-change
   ```

2. Make your change and commit it with a clear message.
   Kernel commits should follow the upstream style:
   `subsystem: short description` (e.g. `arm64: configs: enable FOO`).

3. Push and open a pull request. CI runs the `build-kernel` workflow on
   every PR -- make sure it is green before requesting review.

4. If your change needs a specific defconfig, pass it via
   `workflow_dispatch` on your branch or add it to the default
   `DEFCONFIG` input in `.github/workflows/build-kernel.yml`.

## KernelSU-Next changes

`KernelSU-Next/` is vendored (not a submodule). Edits to the KSU kernel
side go directly into `KernelSU-Next/kernel/`. When syncing from
upstream, keep the local hiding patches (`feature/proc_hide.c`,
`hook/lsm_hooks.c` rename, `feature/proc_hide` kallsyms hook) intact.

## Code style

- Follow the surrounding kernel style; `scripts/checkpatch.pl` should
  pass for non-trivial patches.
- Keep ABI/uapi changes (`KernelSU-Next/uapi/`) backward compatible --
  the manager and `ksud` userspace depend on them.

## Questions

Open a discussion or an issue on GitHub before starting large changes.
