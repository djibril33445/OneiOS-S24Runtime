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

## Checks

- `sh scripts/port/test-verify-host.sh` (stand-in phones, including the two-render-node layout).
- `scripts/port/verify-host.sh` on the phone: prints `profile ok (s24-exynos)` and the render nodes it finds.
- Host tests of the table: `runtime/bridges/hw/test_hw_backend.rs`, `tools/oneios-tool/crates/oneios-phone/src/host.rs`.

Not verified: any boot, touch, audio, return to One UI, or the 3D path. See [gpu.md](gpu.md) for the amdgpu renderer.
