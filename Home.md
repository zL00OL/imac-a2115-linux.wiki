# iMac 19,1 / A2115 on Linux — Home

Welcome to the wiki for **seamless 5K on an iMac 27-inch (2017)**.

The goal: one seamless **5120x2880** desktop across both panel halves, on Linux,
with the **stock** graphics driver.

> **Status:** achieved and confirmed seamless, using `amdgpu.tiled_stitch=1`.
> No patched driver required.

## Contents

| Page | What it covers |
|---|---|
| **[Getting started](Getting-started)** | Read this first. Quick path to a working 5K desktop. |
| **[The seam](The-seam)** | Diagnosing and fixing a gap or jump at the midline. |
| **[Hardware facts](Hardware-facts)** | What the machine is, and its quirks. |
| **[Distro support](Distro-support)** | What works on which distro. Read before porting. |
| **[Audio](Audio)** | The CS8409 codec and the speaker chain. One open problem. |
| **[iGPU and colour](iGPU-and-colour)** | The hidden Intel HD 630 and P3 wide-gamut. |
| **[Troubleshooting](Troubleshooting)** | Failure modes worth knowing about. |

## The short version

The entire 5K fix is **one kernel parameter**:

```
amdgpu.tiled_stitch=1
```

Add it to your boot entry's `options=` line and reboot. That tiles the two panel
links into a single framebuffer, so the desktop sees one 5120x2880 output rather
than two monitors.

Verify it took:

```bash
cat /sys/module/amdgpu/parameters/tiled_stitch    # expect: 1
```

Because tiling happens in the kernel, below the display server, **both the
Wayland session and the X11 login greeter get it** — and the desktop environment
sees one screen, so there is no gap to manage.

Nothing else was needed on this hardware: no patched driver, no EDID overrides,
no per-connector fixes.

## A correction worth reading

Earlier notes in this project described a hand-built patched `amdgpu` module
called **"Stack C"**, with an expected module `srcversion`. That was a
misdiagnosis.

The running driver is **stock** `amdgpu`, and the 5K works because of the kernel
parameter above. Any artefact named `amdgpu-stackC-*.ko` is a leftover — and
**`amdgpu-stackC-async.ko` is known-bad and must never be installed or loaded.**

If you are auditing this machine, judge the driver by:

```bash
modinfo -F srcversion amdgpu     # stock: 4FA5DDFCFF3DDAE9F5FE22E
```

not by filenames. See [Hardware facts](Hardware-facts).

## Reference system

**openSUSE Slowroll**, kernel 7.2.2, Mesa 26.2.2, Plasma on Wayland.

Slowroll rather than Tumbleweed because changes pass openQA testing before
landing, and snapper rollback is available — the right upstream for a machine
with hand-tuned hardware support. Most of what is here is portable; see
[Distro support](Distro-support).

## Known gaps

Stated plainly rather than left to be discovered:

- **Audio is distorted and compressed at every volume level.** Root cause
  identified (a boosted low shelf with no limiter) but not yet fixed. See [Audio](Audio).
- **The hidden Intel iGPU and P3 colour are unaudited.** See [iGPU and colour](iGPU-and-colour).
- **Plymouth has never rendered** on the tiled panel. Configured but unverified.

## Credits

This work stands on the community projects that made 5K iMacs on Linux possible:

- [BR1UHNz/retina-5k-imac-linux](https://github.com/BR1UHNz/retina-5k-imac-linux)
- [armin-haghi/imac-5k-display](https://github.com/armin-haghi/imac-5k-display)
- [MarkPronkin/imac5k-universal-linux-patcher](https://github.com/MarkPronkin/imac5k-universal-linux-patcher)
- [ahmadtv/omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3) — the closest counterpart project
- [jackdanyell/imac18-3-cs8409-linux-audio](https://github.com/jackdanyell/imac18-3-cs8409-linux-audio)

`amdgpu.tiled_stitch` is upstream Linux kernel work from the AMD graphics team.

Repository: [zL00OL/imac-a2115-linux](https://github.com/zL00OL/imac-a2115-linux)