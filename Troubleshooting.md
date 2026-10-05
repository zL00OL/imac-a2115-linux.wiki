# Troubleshooting

Failure modes that cost time on this machine. Several were misdiagnosed before
being understood.

## Desktop is two monitors instead of one desktop

Tiling is off. See [Getting started](Getting-started).

```bash
cat /sys/module/amdgpu/parameters/tiled_stitch    # want 1
```

## A gap or jump at the vertical midline

See **[The seam](The-seam)** — full diagnostic tree.
## Download produces a 0-byte file

`archive.apache.org` resolves **only** to IPv6 and this machine has no IPv6
route. `wget` follows the AAAA record, fails, and leaves an empty file rather
than erroring clearly.

```bash
wget -4 ...
curl -4 ...
```

Looks like a flaky network; is not.

## `grep -q` returns 141 under `set -o pipefail`

`grep -q` exits at the first match and closes the pipe while the producer is
still writing. Under `pipefail` this surfaces as a **false failure** even though
the match succeeded.

```bash
# WRONG - can report failure on a match
ldconfig -p | grep -q "$soname"

# RIGHT - capture, then test
CACHE=$(ldconfig -p)
HIT=$(printf '%s\n' "$CACHE" | grep -E "	$soname " || true)
[ -n "$HIT" ] && echo present
```

Caused several false "library missing" reports during this work.

## `ldconfig: command not found` under sudo

Under `sudo -S`, PATH may not include `/usr/sbin`, so `command -v ldconfig`
fails even though the binary exists. Use absolute paths, or probe several known
locations.

## Kernel version comparisons always mismatch

| Source | Format |
|---|---|
| `uname -r` | `7.2.2-1-default` |
| `rpm` | `7.2.2-1.1` |

The flavour sits in the middle of the uname string, so stripping the suffix
gives `7.2.2-1` — still not `7.2.2-1.1`. Compare the **version** component only,
or `sort -V` the rpm output.

## `rpm -q mesa` says "not installed" on a working OpenGL system

openSUSE splits Mesa across `Mesa-dri`, `Mesa-libGL1`, `Mesa-libEGL1`, `libgbm1`
and `libglvnd`. Ask who owns the driver:

```bash
rpm -qf /usr/lib64/dri/radeonsi_dri.so     # -> Mesa-dri-<version>
```

Assuming "Mesa is missing" led to installing packages that were already present.

## `kernel-default*` glob matches `-devel`

```bash
rpm -qa 'kernel-default*'     # matches kernel-default-devel too
```

`kernel-default-devel` often sits at a different version, uses no ESP space, and
produces a phantom "a second kernel is installed" warning. Match exactly:

```bash
rpm -qa kernel-default --qf '%{VERSION}\n'
```

## `find /` picks up Btrfs snapshots

On Btrfs, `find / -name "*.so"` traverses `/.snapshots/*` and can return a path
inside an old snapshot. Writing such a path into a config produces something
that appears to work but breaks on the next snapshot rotation.

Resolve symlinks properly instead:

```bash
readlink -f /usr/lib64/libpocl.so.2
```

## Reading a value that is not what you wrote it as

`awk -F= '/^Exec/{print $2}'` splits on **every** `=`. For a desktop entry like:

```
Exec=env QT_SCALE_FACTOR=2 /opt/resolve/bin/resolve
```

`$2` is just `env QT_SCALE_FACTOR`. Strip only the prefix:

```bash
sed -n 's/^Exec=//p' file.desktop
```

The same class of bug applies to any `key=value=value` line — kernel cmdlines,
`.desktop` files, Xsetup scripts.

## Suspecting a missing package that exists

`zypper --non-interactive info X` returning nothing can mean the **search index
is stale** rather than the package being absent. Run `zypper refresh` first.

This sent the APR investigation down the wrong path: `zypper info apr` said "not
found" while `zypper search apr` listed `apr-devel`.

Also note that **installing several packages in one `zypper install` can fail the
whole transaction**: requesting a non-existent `libsqlite3-devel` alongside
`libexpat-devel` aborted the transaction and left the header uninstalled, with no
obvious link between the request and the failure. Install dependencies
individually when unsure.

## Front speakers are silent

**The known open problem.** Rear pair works, front pair is silent, and no mixer
setting changes it. The cause is the codec driver, not the audio graph.

Check which driver is actually loaded:

```bash
modinfo -n snd_hda_codec_cs8409
# want .../updates/ext01/...  — NOT the in-tree module, and never DKMS
dmesg | grep -A4 'autoconfig for CS8409'
```

If it resolves to the in-tree module, or `dmesg` shows `Cirrus Logic Generic`,
the patched path is not active. See **[Audio](Audio)** for the build traps —
in particular, a module from a mismatched tree fails with `disagrees about
version of symbol module_layout` even when vermagic matches.

## No network after a reboot

A boot can stall inside the initramfs, before NetworkManager, leaving no IP and
no way in. Suspected trigger is the Plymouth boot entry.

See **Recovery** in **[Getting started](Getting-started)**.

## Screen shows a full-brightness error for hours

The 5K panel intermittently fails to initialise on boot. It is not fatal — a
power cycle fixes it. This is separate from Plymouth and predates it. Hours of
static content will not damage the panel.

## Speakers vanish after an iGPU change

`i915` becoming visible makes `snd_hda_intel` defer forever, taking HD-audio with
it. See **[iGPU and colour](iGPU-and-colour)**.

## Boot fails after a boot-entry edit

Bootloader paths in BLS entries are **ESP-relative** — they resolve against
`/boot/efi`, not `/`. A missing `/` prefix looks fine until reboot.

```bash
grep -E '^(linux|initrd)' /boot/efi/loader/entries/<entry>.conf
# then check each against /boot/efi:
ls /boot/efi/opensuse-slowroll/<version>/
```

A repository of known-good boot files exists at
`~/5k-stackC-backup/boot-20261001-191733/`.

Related: [The seam](The-seam), [Audio](Audio), [Hardware facts](Hardware-facts)
## DaVinci Resolve: "could not find any OpenCL capable GPUs"

Rusticl **does not advertise OpenCL for any GPU driver by default** — the
upstream default is deliberately empty while the driver matures. So even a
correctly installed rusticl leaves Resolve reporting no GPU, with no error.

```bash
RUSTICL_ENABLE=radeonsi clinfo          # the device should appear
```

The variable must be set **for the Resolve process**, so it belongs in the
launcher, not in `/etc/environment`:

```bash
export RUSTICL_ENABLE=radeonsi
exec /opt/resolve/bin/resolve "$@"
```

This matters here because the earlier fix for this problem — putting the
Flatpak runtime on the **global** linker path — broke the graphical login. An
environment variable is process-scoped and cannot do that.

Rusticl support in Resolve landed upstream in Mesa MR 21305 (commit
`0a072bb3`), so Mesa ~24.0 or newer qualifies. `radeonsi` is correct for the
Radeon Pro 580 (polaris10).

> Arch warns that pre-Vega GPUs can crash Resolve with `opencl-amd` plus Mesa.
> That is about ROCm, not rusticl — and rusticl has reported this machine's
> Radeon Pro 580 as 28 compute units and OpenCL 3.1.

`reference/resolve-200` in the repository carries this variable.

## Login screen (SDDM greeter) renders at 100%

See **[Greeter and wallet](Greeter-and-wallet)**. In short: the working config
is `/etc/sddm.conf.d/hidpi.conf`, `GreeterEnvironment` needs **commas** not
semicolons, and `EnableHiDPI` goes in `[Wayland]`/`[X11]` rather than `[Theme]`.

## KWallet asks for a password right after login

The fix is simply to **empty the wallet password** — nothing to unlock, no
prompt. Details and the separate `/etc/pam.d/sddm` missing-file issue are in
**[Greeter and wallet](Greeter-and-wallet)**.

## A kernel update left me with one tile and no speakers

Expected. A new kernel arrives with no CS8409 DKMS module (because
`dkms.service` ships disabled) and no patched `amdgpu` (which lives only in the
initramfs on the ESP). See **[Kernel updates](Kernel-updates)**.

## Bluetooth headphones drop out, or devices never appear

The iMac19,1 Bluetooth is `hci_uart` + `btbcm`, not `btusb`, and the chip does
not bond — which is the real cause of both symptoms. Set
`ClassicBondedOnly=false` under `[Policy]` in `/etc/bluetooth/main.conf` and set
`USBAutosuspend=0`, which defaults to 2 seconds here. Helps, but does not restore
bonding; a USB dongle is the reliable fix.

## Sleeping does nothing, or Sleep is missing from the power menu

The sleep targets are masked, or `sleep.conf` is misconfigured. All three should
be `static`, not `masked`. Note `HandleLidSwitch*` belongs in `logind.conf`,
**not** `sleep.conf` — in `sleep.conf` it is silently ignored.
