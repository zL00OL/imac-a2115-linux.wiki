# Distro support

What applies where. The reference system is **openSUSE Slowroll**, but most of
this is portable.

## Why Slowroll and not Tumbleweed

Worth recording, since it affects how much of this wiki is necessary.

**Slowroll is a rolling release** like Tumbleweed — it will never be more stable
than a fixed release. What differs is the *chance*: changes pass through openQA
testing on the Slowroll staging ring before landing. For a machine that needs
hand-tuned hardware support, that is the correct upstream.

| | Tumbleweed | **Slowroll** | Fixed release |
|---|---|---|---|
| Roll cadence | daily | gated by openQA | none between releases |
| Hardware support | newest | current-ish | older but stable |
| DKMS rebuilds | every kernel | every kernel | rarely |
| Regression risk | high | **moderate** | low |
| Snapper rollback | yes | **yes** | snapshot-based |

It suits this machine because the failure mode is *not* "too old a kernel for new
hardware" — the A2115's 5K panel is handled by a long-settled `amdgpu` feature. It
*is* "a kernel or Mesa update regressing something hand-tuned." Slowroll's gating
plus snapper rollback addresses exactly that.

Two consequences:

- The `kernel-default` constraint file is a **deliberate ongoing decision**, not a
  temporary pause. On any rolling release the held kernel accumulates drift.
  Decide deliberately when to move it, then re-verify the 5K config and the audio
  DKMS module afterwards.
- Community 5K fixes target **Arch**, not Slowroll. Portable pieces — including
  jackdanyell's CS8409 driver and Mark Pronkin's explicitly multi-distro patcher
  — do transfer, so staying on Slowroll does not mean waiting on audio work.

---

## Tier 1: portable to any Linux distro

Hardware properties, not distro properties.

| Item | Notes |
|---|---|
| `amdgpu.tiled_stitch=1` | A kernel module parameter, not a patch. Works on any distro with kernel 6.x+ and amdgpu. **This is all that is needed for seamless 5K.** |
| The `cs8409` audio DKMS module | Tied to this **hardware**, so it follows the machine across distros. |
| PipeWire chain format | The syntax is portable, but the **coefficients are tuned to these speakers** and must be re-measured on different hardware. |
| Resolve env-var wrapper | Portable in principle. `QT_ENABLE_HIGHDPI_SCALING=1` is Qt 5.15-specific; Qt6 enables high-DPI by default. |

## Tier 2: the seamless 5K recipe, per distro

One thing is required — the kernel command line. See
[Getting started](Getting-started) for where to put it on each distro.

```
amdgpu.tiled_stitch=1
```

Reboot, then verify with
`cat /sys/module/amdgpu/parameters/tiled_stitch`.

Nothing else was needed on the reference system: no patched driver, no EDID
override, no per-connector fixes. If you *do* get a seam, the likely difference
is **fractional scaling** — force scale `1` first.

## Tier 3: distro-specific, do not port

| Item | Why |
|---|---|
| **rusticl OpenCL workaround** | Only needed because openSUSE ships no OpenCL driver. Use the distro package elsewhere and delete the whole workaround. |
| **APR from source** | Only needed because openSUSE packages `apr-devel` but not the runtime. Other distros ship `libapr1` normally. |
| **SDDM greeter DPI wrapper** | KDE + X11 greeter specific. Irrelevant on GNOME; less useful as greeters move to Wayland. |
| **BLS entries, kernel constraint** | openSUSE uses `systemd-boot` + dracut + BLS. Others use GRUB or different layouts. |
| **`imac-update` internals** | Calls `zypper`, prunes BLS entries, writes a zypper constraint. Needs rewriting per package manager. |

### OpenCL packages by distro

| Distro | Package | Exists? |
|---|---|---|
| Arch | `mesa` (includes rusticl) | yes |
| Fedora | `mesa-libclc`, rusticl ICD | yes |
| Debian/Ubuntu | `mesa-opencl-icd` | yes |
| **openSUSE** | **none** | **no — workaround required** |

## Tier 4: never do this

> ### Never install `amdgpu-stackC-async.ko`
> Known-bad. See [Hardware facts](Hardware-facts).

## Other iMac generations

This wiki describes the **A2115**, where the stock driver suffices. Some other
models genuinely need patched display drivers:

- [BR1UHNz/retina-5k-imac-linux](https://github.com/BR1UHNz/retina-5k-imac-linux)
- [armin-haghi/imac-5k-display](https://github.com/armin-haghi/imac-5k-display)
- [MarkPronkin/imac5k-universal-linux-patcher](https://github.com/MarkPronkin/imac5k-universal-linux-patcher)
- [ahmadtv/omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3) — iMac18,3

Related: [Getting started](Getting-started), [Hardware facts](Hardware-facts)