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
| **[Audio](Audio)** | The CS8409 codec and the speaker chain. **Fix found, not yet verified.** |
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

## Start here if something is wrong

**[Runbook: recovering the machine and applying the audio fix](Runbook-recovery-and-audio-fix)** —
physical recovery from a hung boot, then the audio fix, then verification.

## Known gaps

Stated plainly rather than left to be discovered:

- **Audio: root cause found, fix prepared, not yet verified.** Rear pair works,
  front pair silent. Two documented causes on this exact model: HDA runtime
  power management suspends the controller that powers the CS8409's I2C bridge
  so the amplifiers are never programmed, and the codec's middle TDM slots are
  corrupted so only 2 of 4 channels play. Run `sudo ~/bin/imac-audio-fix`.
  See [Audio](Audio).
- **GPU OpenCL is absent.** The workaround that briefly worked broke the
  graphical login and has been reverted. DaVinci Resolve will not run.
- **Plymouth has never rendered** and is now suspected of hanging the boot
  before the network comes up. On an unattended machine that means physical
  access to recover, so it must not be the default boot entry. See
  [Getting started](Getting-started).
- **The hidden Intel iGPU and P3 colour are unaudited.** See [iGPU and colour](iGPU-and-colour).
- **The 5K panel sometimes fails to initialise on boot** and shows a
  full-brightness error for hours. A power cycle fixes it. This is separate
  from Plymouth and predates it.

## Credits

This work stands on the community projects that made 5K iMacs on Linux possible:

- [BR1UHNz/retina-5k-imac-linux](https://github.com/BR1UHNz/retina-5k-imac-linux)
- [armin-haghi/imac-5k-display](https://github.com/armin-haghi/imac-5k-display)
- [MarkPronkin/imac5k-universal-linux-patcher](https://github.com/MarkPronkin/imac5k-universal-linux-patcher)
- [ahmadtv/omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3) — the closest counterpart project
- [jackdanyell/imac18-3-cs8409-linux-audio](https://github.com/jackdanyell/imac18-3-cs8409-linux-audio)

`amdgpu.tiled_stitch` is upstream Linux kernel work from the AMD graphics team.

Repository: [zL00OL/imac-a2115-linux](https://github.com/zL00OL/imac-a2115-linux)