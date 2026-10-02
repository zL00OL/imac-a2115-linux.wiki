# Hardware facts

## The machine

| | |
|---|---|
| Model | iMac 19,1 / A2115 (27-inch Retina 5K, 2017) |
| Board | Mac-AA95B1DDAB278B95 |
| CPU | Intel Core i5-8500, 6 threads, x86-64 |
| RAM | 31.2 GiB |
| GPU | AMD Ellesmere / Radeon RX 470-580 family (`polaris10`), 4 GiB VRAM |
| Kernel driver | `amdgpu` — **stock** |
| Display | 5120x2880, tiled via `amdgpu.tiled_stitch=1` |

## The "Stack C" myth

Earlier project notes described a hand-built patched `amdgpu` module called
"Stack C", with an expected module `srcversion` of `6BE...`.

**This was wrong.** Verified state:

- The live module srcversion is `4FA5DDFCFF3DDAE9F5FE22E` — **stock**.
- No initramfs on this machine contains a patched `amdgpu`. The artefacts named
  `initrd-stackC` and `initrd-stackC-ply` are ordinary dracut initramfs with a
  stock module inside; only the *filename* is misleading.
- The 5K tiled output works because of the kernel parameter
  `amdgpu.tiled_stitch=1`. Nothing more.

Consequences:

> ### Never install or load `amdgpu-stackC-async.ko`
> The async variant is known-bad.

Loose files like `amdgpu-stackC-stitch.ko` are leftovers. They are not loaded and
not needed. Judge the driver by `modinfo -F srcversion amdgpu`, never by
filenames.

## Quirks

### Xorg reports 96 DPI on the 5K panel

The greeter runs on Xorg (SDDM), which reports a 96 DPI screen of 1354x762 mm —
it ignores the EDID physical size of 600x340 mm (~217 DPI). Any theme that sizes
its UI from the reported DPI draws 1:1 into a 5120x2880 root window and looks
tiny.

The user session is Plasma on Wayland and is unaffected. Greeter-only problem.
The fix is a `DisplayCommand` wrapper — see the repository's `docs/fixes.md`.

### Network: IPv6-only hosts fail silently

`archive.apache.org` resolves **only** to IPv6 and this machine has no working
IPv6 route. `wget` follows the AAAA record, fails, and leaves **0-byte files**
rather than erroring clearly.

```bash
wget -4 ...     # force IPv4
curl -4 ...
```

Looks like a flaky network; is not.

### Link drops are ISP-side

The host drops off the network intermittently during long remote sessions
(ARP INCOMPLETE, not SSH refused). **This is a property of the internet
connection, not of the iMac.** Do not debug it as a hardware or driver fault.

It is worth knowing only because it changes how remote work fails: `No route to
host` mid-command looks like a script bug rather than a lost link. Every script
in this repo uses retry loops and short timeouts to tolerate it.

### Mesa packaging differs from expectation

`rpm -q mesa` reports "not installed" on a working OpenGL system. Mesa is split
across `Mesa-dri`, `Mesa-libGL1`, `Mesa-libEGL1`, `libgbm1` and `libglvnd`.

Ask who owns the driver instead:

```bash
rpm -qf /usr/lib64/dri/radeonsi_dri.so     # -> Mesa-dri-<version>
```

Working renderer here: `radeonsi, polaris10, ACO, DRM 3.64`, Mesa 26.2.2,
OpenGL 4.6.

### Kernel version strings differ between sources

| Source | Format |
|---|---|
| `uname -r` | `7.2.2-1-default` |
| `rpm` | `7.2.2-1.1` |

The flavour sits in the middle of the uname string, so naive string comparison
always mismatches. Compare the **version** component only, or `sort -V` the rpm
output.

### `grep -q` in a pipeline under `set -o pipefail`

Returns **141** (SIGPIPE) even on a match, because `grep -q` exits at the first
hit and closes the pipe while the producer is still writing. Under `pipefail`
this surfaces as a false failure. Capture the output and test it, or drop `-q`.

This caused several false "missing library" reports during this work.

### `ldconfig` is not on a minimal sudo PATH

Under `sudo -S`, PATH may not include `/usr/sbin`, so `command -v ldconfig`
fails even though the binary is at `/usr/sbin/ldconfig`. Use absolute paths, or
probe several known locations.

## Kernel and ESP

- Held at `7.2.2-1.1` by `/etc/zypp/constraints.d/kernel-block.const`.
- ESP (`/boot/efi`) is **197M total, ~38M free** — tight. It holds the kernel,
  two initramfs (~70M each) and BLS entries.
- A kernel update needs roughly **120M** free; a non-kernel update ~45M.
- Stale snapper BLS entries can be pruned to make room; `scripts/imac-update`
  does this automatically, with a backup.

Only `kernel-default` is held. `kernel-default-devel` may sit at a different
version and uses no ESP space — a `kernel-default*` glob matches it and produces
a phantom "second kernel installed" warning.

Related: [Getting started](Getting-started), [Troubleshooting](Troubleshooting)