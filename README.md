# Linux Toradex Kernel Configuration

## Description

This repository aims to store Linux kernel configuration fragments for use
with Toradex hardware, facilitating their integration with Toradex
OpenEmbedded layers.

## Building the Kernel Manually

To manually build the Linux kernel using these configuration fragments,
follow the steps below:

1. **Prepare the Host Machine:**

   Ensure you have sourced the necessary toolchain and set the appropriate
   flags. Refer to the [Prepare the Host Machine for Cross-Compilation](https://developer.toradex.com/linux-bsp/os-development/build-u-boot-and-linux-kernel-from-source-code/build-linux-kernel-from-source-code/#prepare-the-host-machine-for-cross-compilation)
   guide for instructions.

2. **Merge Configuration Fragments:**

   Copy the revelant files (base.cfg, armhf.cfg, arm64.cfg and
   preempt-rt.cfg to the Linux kernel source files.

   For `armhf` architecture:
   ```bash
   ./scripts/kconfig/merge_config.sh base.cfg armhf.cfg
   ```

   For `arm64` architecture:
   ```bash
   ./scripts/kconfig/merge_config.sh base.cfg arm64.cfg
   ```

   If `preempt-rt` is required for armhf:
   ```bash
   ./scripts/kconfig/merge_config.sh base.cfg armhf.cfg preempt-rt.cfg
   ```

   If `preempt-rt` is required for arm64:
   ```bash
   ./scripts/kconfig/merge_config.sh base.cfg arm64.cfg preempt-rt.cfg
   ```

4. **Build the Kernel:**

   Finally, build the kernel:
   ```bash
   make -j $(nproc)
   ```
