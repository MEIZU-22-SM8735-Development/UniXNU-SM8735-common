# UniXNU SM8735 support

Shared Qualcomm **SM8735 "Tuna"** support for [UniXNU](https://unixnu.com): CPU topology, GICv3,
the ARM generic timer, and the shared controller resources (GCC, apps SMMU, UFS host and PHY,
GPU/GMU/GPU-SMMU as disabled placeholders) used by boards built on this SoC.

Boards supply RAM layout, enabled peripherals, firmware selection, power policy, partition geometry
and packaging. The first board is the **Meizu 22 (M2582)**; the Xiaomi Civi 5 Pro (`luming`) and the
Redmi Turbo 4 Pro (`onyx`) are the other known SM8735 devices in the ecosystem.

## Contents

| Path | Contents |
| --- | --- |
| `soc.toml` | SoC profile and component selection (`schema_version = 2`) |
| `dts/sm8735.dtsi` | Shared hardware description; every value carries its source and [measured]/[inherited-luming] tag |
| `configs/sm8735.config` | Kernel configuration fragment (deliberately nearly empty, see the file) |
| `patches/xnu/series` | Ordered SoC patch series (empty is valid) |
| `kits/` | Shared platform operations; `Sm8735Platform` (GMU command database, GPU SMMU) lands with the GPU work |

## Hardware basis

Values come from the M2582 mainline Linux port (`linux/arch/arm64/boot/dts/qcom/tuna*.dtsi`), the
device's factory runtime DT, and `/proc/iomem` on the running board. Anything that board has not
measured is tagged `[inherited-luming]` in the DTSI and must be re-measured before it is trusted.

## Notable SM8735 facts

- Pointer authentication is **functional** even though `ID_AA64ISAR1_EL1` reports `APA=API=0`: the
  Gunyah hypervisor masks the ID view, while `PACDA`/`AUTDA` really sign and verify and the core
  implements FEAT_FPAC. Recorded in the Meizu 22 porting record.
- The GPU is `qcom,adreno-gpu-gen8-6-0` (Adreno 825, chipid `0x44030000`); no catalog component
  covers the A8xx generation yet.
- UFS is the "niobe" QMP PHY generation with a four-window host layout
  (`ufs_mem`, `ice`, `mcq_sqd`, `mcq_vs`).

## Build

Through the UniXNU CLI, selected by a device feed:

```sh
./unixnu defconfig <device>_defconfig -D ../UniXNU-<device>
./unixnu status --json
```

## Reference

- [SoC support](https://unixnu.com/porting/soc-support), [device-tree](https://unixnu.com/porting/device-tree),
  [component catalog](https://unixnu.com/reference/components)
- `../AGENTS.md` in the Meizu 22 workspace has the measured device facts and the porting plan.
