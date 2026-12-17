# Galaxy S24 Exynos (SM-S921B, e1s, Exynos 2400)

Status: host row and profile only. Nothing has been booted on this phone. The row is `galaxy-s24-exynos`
(`runtime/bridges/hw/host_device.rs`, mirrored in `tools/oneios-tool/crates/oneios-phone/src/host.rs`), the record is
[profiles/host-galaxy-s24-exynos-s5e9945.toml](../profiles/host-galaxy-s24-exynos-s5e9945.toml). The target is iOS 27.2.1
(24B156, `iPhone18,2`), as for the other iOS 27 hosts.

## The phone

Marks: [F] reported by the owner on 2026-12-17, [I] inferred, [U] unknown until a phone runs it.

| Item | Value |
|---|---|
| Model | `SM-S921B` [F] |
| Codename (`ro.product.device`) | `e1s` [I] |
| `ro.hardware` / SoC | `s5e9945`, Exynos 2400 [F] |
| GPU | Xclipse 940 (no KGSL) [F] |
| Panel | 1080x2340 at 120 Hz [F] |
| DRM nodes | `/dev/dri/card0`, `card1`, `renderD128`, `renderD129` [F] |
| Vulkan | `/vendor/lib64/hw/vulkan.samsung.so`, the Android HAL loaded natively [F] |

## How the row is found

The table matches a model prefix first. This row has no model prefix on purpose: `SM-S921` would also catch the
Snapdragon Galaxy S24 (`SM-S921U`, `e1q`, `SM8650`), which keeps working through the `galaxy-s24-ultra` row's SoC rule.
The Exynos S24 is found by codename `e1s`, SoC `s5e9945` or platform `s5e9945`. The Galaxy S24 Ultra (`SM-S928`, `e3q`)
is not touched.

## Defaults of the row

`gpu=auto`, `panel-fallback=1080x2340@120`, `hw-backend-haptics=treble` with `hw-backend-fallback=1`,
`ONEIOS_CPU_FAST_FIRST=1` (the S26 Exynos row's choices [I]). `takeover` is false: only the hosted session is allowed
until a phone has run it. With `gpu=auto` the session is 2D (`gpu: 2D only: ...` in `xnuhost.log`) unless the kernel's
gpuaddon carries a Metal plug-in for the amdgpu renderer and its self-test passes.

## GPU path (iOS 27.2.1, `iPhone18,2`)

- `gpu-node=auto` (the row's default): xnuhost's amdgpu renderer picks the render node itself, the first of
  `/dev/dri/renderD128` and `/dev/dri/renderD129` whose DRM driver is `amdgpu` or `sgpu`
  (`gpu3d_amdgpu::resolve_node`). The A56 and A55 rows give no `gpu-node` and keep `renderD128`.
- `--mode ikernel`: `ikernel-vulkan-icd=auto` detects `/vendor/lib64/hw/vulkan.samsung.so` (or the file named by
  `ONEIOS_VULKAN_ICD`) and logs it as `ikernel: vulkan icd: PATH`. `ikernel-gpuhost` draws through Android's own Vulkan
  loader, which loads that HAL, so no `--driver` folder is needed on this phone (do not stage `libvulkan_freedreno.so`).
- Image build: `ONEIOS_IKERNEL_VULKAN=1 oneios-tool image build ...` for `iPhone18,2` does not require, and does not place,
  the Adreno plug-in `NativeAdrenoMetal` ([image-format.md](image-format.md)). The release package check still lists the
  Adreno and A56 bundles; this phone gets them from the same release archive and does not use them.

Not verified: that `ikernel-gpuhost` and `metal2vulkan` give a picture on the Xclipse 940's HAL, and whether
`ikernel-gpuhost` should read `IKERNEL_VULKAN_ICD` itself. Both need a phone run.

## Checks

- `sh scripts/port/test-verify-host.sh` (stand-in phones, including the two-render-node layout).
- `scripts/port/verify-host.sh` on the phone: prints `profile ok (s24-exynos)` and the render nodes it finds.
- Host tests of the table: `runtime/bridges/hw/test_hw_backend.rs`, `tools/oneios-tool/crates/oneios-phone/src/host.rs`.

Not verified: any boot, touch, audio, return to One UI, or the 3D path. See [gpu.md](gpu.md) for the amdgpu renderer.
