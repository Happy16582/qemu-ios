# A7 / N51AP bring-up

Status: research baseline only. This document does not claim that an iPhone 5s machine boots.

## Goal

Add a real full-system ARM64 machine for iPhone 5s boards N51AP (iPhone6,1) and N53AP (iPhone6,2), then expose it through the existing qemu-ios host ABI. The acceptance target is a stock iOS boot to SpringBoard with persistent writable storage and working touch, Home, power, display, audio, and guest services. A machine name or a lit framebuffer alone is not acceptance.

## Findings from this source tree

- The current qemu-ios product is built around `arm-softmmu` and the existing machine implementations are 32-bit Apple SoCs.
- `hw/arm/s5l8950.c` is the iPhone 5 / N42AP A6 implementation. Its `ARMCPU *cpu[2]` declarations do not make it an A7 model: it uses A6-specific PMGR, AIC, display, storage and peripheral behavior.
- `contrib/ios-app/qemu-ios-ui.c` identifies the iPhone 5 machine as `iPhone-5` and reports a fixed 640x1136 panel. The host ABI must gain a distinct A7 machine entry rather than reusing `iPhone-5`.
- The current QEMU iOS device-info table has no N51AP or N53AP entries.
- The repository's A6 implementation is compiled under the existing iPad machine Kconfig selection. A future A7 implementation needs its own explicit build selection and AArch64-capable QEMU target; it must not silently become part of the A4/A6 selection.

## External A7 reference examined

`Chrissshere/qemu-nonui` is a useful N51AP hardware/boot research reference, but it is not a drop-in iPhone emulator backend:

- Its README documents only factory NonUI build 11A24580o on N51AP, reaching SwitchBoard at roughly 3–6 fps on the author's test machine.
- It uses the ARM64 QEMU executable from UTM 4.7.5, not this repository's pinned qemu-ios build.
- Its native runner installs adapters for selected MMIO windows, PMGR acknowledgements, SGX acknowledgements, I2C, button pads, ADBE0 timing, timer/FIQ wiring and live RAM.
- Its preparation path reads a device tree from an iOS 7.0.1 IPSW, constructs a fixed-size HFSX root disk, and prepares a specific kernelcache and var image.
- The documented target is not a normal SpringBoard-capable retail iOS image. It cannot be represented as general iPhone 5s firmware support.

This reference is useful for mapping N51AP registers and identifying early boot dependencies. Its source must be reviewed for license compatibility before any code is adapted. Do not copy its prebuilt engine, proprietary firmware, kernelcache, root filesystem, or device images into this repository.

## Architecture decision

1. Keep the current ARM32 machine implementations unchanged.
2. Add an independently configured ARM64 QEMU build/runtime path. Confirm the exact target and QEMU API/ABI before changing the shared build scripts.
3. Introduce a separate A7/N51AP machine implementation with an ARMv8 CPU model, memory map, interrupt controller, timer/FIQ path, PMGR/clock/reset, GPIO/I2C, display, storage and device-tree handoff.
4. Implement N53AP as a separately validated board profile only after the N51AP path is measured; do not assume the two board IDs are interchangeable.
5. Extend the portable host ABI with machine metadata, frame capture, touch and physical-button routing for the A7 machine.
6. Extend FirmwareKit only after the boot chain and board identity are understood from legally obtained retail IPSWs. Firmware catalog entries must remain unavailable until preparation and boot are proven.
7. Add hardware-model unit tests and boot regression tests. Every guest-controlled MMIO address, index, size and allocation must be bounded before use.

## First implementation gates

- [ ] Identify the precise A7 ARMv8 CPU model/features supported by QEMU TCG and test EL/security-state behavior.
- [ ] Add and build an AArch64 softmmu target without regressing the ARM32 targets.
- [ ] Create an N51AP machine with a documented, measured memory map and CPU reset state.
- [ ] Parse and validate a retail N51AP device tree; do not hard-code addresses inferred from another board.
- [ ] Implement the minimum boot-critical MMIO blocks from traces, with bounded register access and unit tests.
- [ ] Reach a reproducible kernel entry and capture a serial/kernel log.
- [ ] Reach a lit guest display, then a real SpringBoard session.
- [ ] Integrate the A7 machine with the app ABI and validate on the supported host platforms.
- [ ] Add N53AP only with independent evidence and tests.

## Non-goals for this milestone

- Do not advertise iOS 7–12 compatibility just because the device model is listed.
- Do not treat a factory NonUI/SwitchBoard boot as SpringBoard support.
- Do not use a generic ARM64 `virt` board with a cosmetic iPhone frame as device emulation.
- Do not mark a firmware Tested without a recorded successful boot and clean shutdown.
