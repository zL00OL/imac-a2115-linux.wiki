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

## SSH dies mid-command: "No route to host"

**This is the ISP connection, not the machine and not the script.** Not a
hardware or driver fault — do not debug it as one.

`No route to host` with ARP `INCOMPLETE` means the link dropped: the machine is
unreachable at layer 2, having vanished rather than refused SSH.

When a long remote command dies unexpectedly, check reachability first:

```bash
ping -c2 -W3 <host>
```

Every script in this repo uses retry loops, short timeouts and background
execution with polling to tolerate this.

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

## Audio is distorted at every volume

See **[Audio](Audio)** — root cause identified, fix not yet applied.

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