# Per-version driver ports

`driver/VERSION` lists the nvidia-open driver releases whose
`open-gpu-kernel-modules` sources the patch set applies to. A new driver *line*
(610 -> 615 -> 620) usually moves the GSP structures the unlock patches anchor on,
so a port is "re-anchor the hunks that no longer apply", not a redesign.

## Layout

```
driver/patches/                  shared patch set, default order (PATCH_ORDER in build.sh)
driver/patches/<major>/ORDER     optional: patch order for that driver line
driver/patches/<major>/<name>    optional: override of a single patch for that line
```

`build.sh` picks the version by string compare on the major component of the
driver version it is building (`VERSION%%.*`). When `patches/<major>/ORDER`
exists it replaces the built-in `PATCH_ORDER`; each name resolves to
`patches/<major>/<name>` when present, else `patches/<name>`.

`tools/read-constants.py` still validates register addresses against the shared
patch files, so overlays must keep the same register writes — only context and
API-shape edits belong in an overlay.

`build.sh --dry-run` applies the full set and runs the geometry step, then stops
before `make`/install. Use it to check a port without touching modules.

## 615 -> 620 (2026-12-10)

Measured against `open-gpu-kernel-modules` **620.73.04** and **620.85.02**: 13 of 15
patches apply untouched on both (the `pcie-gen2` insertion lands at fuzz 1, same as
before). Three changes are needed, all in `driver/patches/620/`:

1. **`kernel-7-cxl.patch` is native in 620** (`NV_CXL_INIT_SUPPORTED` is already
   in `kernel-open/common/inc/nv-linux.h`), so the reversed patch is dropped via
   `patches/620/ORDER`. It stays in the shared set because the 615 line needs it
   on kernel 7.x.
2. **`sec2-postbl-plm-ss-cfg.patch`**: 620 replaced the inline
   `kgspIsWpr2Up_HAL(...)` early return in `_kgspBootGspRm` with a cached
   `bWpr2Up` plus a TDISP reuse branch. The guard becomes
   `if (!_kgspSec2PostblTimingEnabled(pGpu) && bWpr2Up && ...)`; the TDISP branch
   is untouched.
3. **`booter-verify.patch`**: 620 deleted `pKernelGsp->pPreparedFwsecCmd`; FWSEC
   now runs through `kvbiosExecuteFwsecFrtsCmd_HAL(pGpu, pKernelVbios,
   pKernelGsp->pWprMetaV1->frtsOffset)`. The patch only converts asserts into
   logged status checks, so it is a transliteration onto the new call. It is
   diagnostics — the unlock works without it.

`pcie-gen2.patch` and `ecc-enable.patch` insert into code that
`sec2-postbl-plm-ss-cfg.patch` adds; they apply cleanly as long as the earlier
patch is in the same run, so do not test patches in isolation.

The geometry step needs no change: the patch set carries the runtime device-id
form (`SEC2_POSTBL_TIMING_CMP_170HX_*_PCI_DEVICE_ID` plus the 8 GB / 10 GB
constants), and `build.sh` takes its "runtime device-id geometry" early exit
instead of rewriting `cfg1Value` / `lmrValue` / `targetFbBytes`.

## Status

Compile-verified only: with the 620 overlay the tree builds against
Linux 7.0.0-48 with no errors on both 620.73.04 and 620.85.02 (one pre-existing
`unused variable 'devId'` warning in `kernel_gsp.c`). The unlock itself — BAR1
resize, 64 GB FB, ECC, Gen2 retrain — has **not** been exercised on a 620
driver yet; `verify.sh` after a cold reboot is the gate.
