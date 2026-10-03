# The seam

A "seam" is a defect at the vertical midline of the tiled display — a black gap,
or content that jumps as it crosses the middle.

**On the reference A2115 there is no seam.** Tiling with the stock driver works.
This page is for if yours does not, or for a different iMac generation.

## Identify which failure you have

These look similar but have different causes. Find out which before changing
anything.

| Symptom | Cause |
|---|---|
| Two separate monitors, can drag a window across a gap | tiling is off |
| One 5120x2880 output, **black vertical gap** | the two halves report different vertical raster positions |
| One output, no gap, but **content jumps** across the middle | same fault; the bezel hides the band |
| One output, **image offset vertically** between halves | link-band `dst-y` mismatch |

A black gap and a content jump are usually **the same underlying fault**. The gap
is just the visible symptom of a displacement.

## 1. Confirm tiling is on

```bash
cat /sys/module/amdgpu/parameters/tiled_stitch   # want 1
grep -o 'amdgpu.tiled_stitch=[^ ]*' /proc/cmdline
```

`0`, or a missing flag, means tiling is off. See [Getting started](Getting-started).

Also confirm the module is **not** a local override:

```bash
modinfo -F filename amdgpu | grep -q '/updates/' \
  && echo "WARNING: locally built module" || echo "stock kernel module"
```

## 2. Both connectors must be active and identical

Tiling only happens if both links are connected, enabled, and carrying the same
mode.

```bash
for c in /sys/class/drm/card*/status; do
  printf '%-14s %s\n' "$(echo $c | sed 's|.*/drm/||;s|/status||')" "$(cat $c)"
done

for m in /sys/class/drm/card*/modes; do
  printf '%-14s %s\n' "$(echo $m | sed 's|.*/drm/||;s|/modes||')" "$(head -1 $m)"
done
```

Both should be `connected`/`enabled` at `2560x1440`.

## 3. Compare the EDIDs

The most common cause of a seam is the halves reporting **different physical
dimensions or vertical offsets**, which makes the compositor scale them
differently.

```bash
for d in /sys/class/drm/card*/edid; do
  echo "=== $d ==="
  edid-decode "$d" 2>/dev/null | grep -iE \
    'detailed timing descriptor|horizontal size|vertical size|vertical offset|vertical sync'
done
```

If the physical size differs, or one reports a vertical offset and the other does
not, that is your seam.

The panel's true size is **600x340 mm** (~217 DPI).

## 4. Check what the compositor composed

```bash
kscreen-doctor -o
```

- **One** output at `5120x2880` — correct
- **Two** outputs at `2560x1440` — tiling is not reaching the compositor
- Scale not `1` — see below

## Fixes, most likely first

### 1. Force integer scale 1

The most common *fixable* cause. Fractional scaling resamples both halves and can
expose or shift the seam.

```bash
kscreen-doctor output.<name>.scale 1
```

Or: System Settings → Display → Scale → 100%.

### 2. Reset the output config

KWin caches geometry per output, and a stale entry after an upgrade causes this.

```bash
cp ~/.config/kwinoutputconfig.json{,.bak-$(date +%F)}
rm ~/.config/kwinoutputconfig.json
# log out and back in
```

### 3. Re-apply the kernel parameter and reboot

If `tiled_stitch` was never active, nothing above matters.

### 4. Override the EDID

Only if the halves genuinely disagree. Needs a kernel cmdline edit and reboot:

```
drm.edid=0x<connector>,edid=<hex>
```

Get the hex with `xxd -p /sys/class/drm/card*/edid`, and the connector name
(`card1-DP-2` style) from the sysfs path.

### 5. Test on the greeter

SDDM's greeter is plain Xorg and much easier to read than a busy session.

> **If the seam is visible on the login screen, it is display-driver level, not
> a KWin configuration issue.** This is a valuable bisection step — use it early.

## If the kernel will not tile

If `tiled_stitch` is unavailable and the driver will not tile on its own, there
is no true single framebuffer. The fallback is a **scaled dual-head desktop**:

```bash
kscreen-doctor output.<left>.mode  2560x1440
kscreen-doctor output.<right>.mode 2560x1440
```

This is visually close but **never truly seamless** — there is always a boundary
the compositor cannot cross. Treat it as a fallback, not a fix.

## Read-only diagnostic

The repository ships `scripts/check-5k.sh`, which reports every state checked
above and indicates which case applies:

```bash
sudo scripts/check-5k.sh
```

It changes nothing.

## A note on other iMac generations

This page describes the **A2115**, where the stock driver is sufficient. Some
other iMac models genuinely do need patched display drivers — check
[BR1UHNz/retina-5k-imac-linux](https://github.com/BR1UHNz/retina-5k-imac-linux)
and [MarkPronkin's universal patcher](https://github.com/MarkPronkin/imac5k-universal-linux-patcher)
if you are on a different one.

> ### Never install `amdgpu-stackC-async.ko`
> See [Hardware facts](Hardware-facts).
---

## Correction: the 5K panel does **not** use a stock `amdgpu`

This wiki previously stated that seamless 5K came from the stock driver plus
`amdgpu.tiled_stitch=1`. That is wrong, and the evidence is unambiguous:

```
loaded /sys/module/amdgpu/srcversion              : 6BE242C1C62DD79046F2E9A
on-disk .../amdgpu.ko.zst srcversion              : 4FA5DDFCFF3DDAE9F5FE22E
```

The loaded module matches **none** of the three files in that directory, and
`rpm -V kernel-default` reports the package intact. The patched module is
**embedded in the initramfs**:

```
$ lsinitrd /boot/efi/opensuse-slowroll/7.2.2-1-default/initrd-stackC | grep amdgpu/amdgpu
amdgpu/amdgpu.ko.zst
```

which is why everything under `/lib/modules` looks stock. The running driver
emits messages found nowhere in the on-disk copies or the 7.2.7 source:

```
APPLE5K: link-health build=post-commit-recovery checks=8 recoveries=2
TILED_STITCH: synthesized root EDID for eDP-1 from source vendor=06
TILED_STITCH: exposed only stitched mode 5120x2880 on eDP-1 (tile 2x2)
```

Confirm which module is live:

```bash
cat /sys/module/amdgpu/srcversion
modinfo -F srcversion amdgpu
dmesg | grep -m3 -E 'APPLE5K|TILED_STITCH'
```

**`initrd-stackC` is not optional — it carries the display patch.** Rebuilding it
from a stock kernel leaves the machine with a 4K panel and, historically, an
unreachable boot. Do **not** install a second patched `amdgpu.ko` into
`/lib/modules`; the initramfs copy is already the one in use.

## Known fault: panel fails to initialise on cold boot

The display intermittently fails to come up at 5120x2880, most reliably on a
cold boot and less often on a warm reboot. One boot took **2 hours 15 minutes**,
during which the machine had no IP address and could not be reached remotely.

The initramfs patch logs an 8-pass `link-health` retry loop; on the bad boot the
tiled-stitch sequence did not complete until `dmesg` timestamp 8109 s.

### Root cause

[`ahmadtv/omarchy-imac18-3` issue 7](https://github.com/ahmadtv/omarchy-imac18-3/issues/7)
traces this on an iMac18,3 to an **insufficient AUX-wake timing budget**: the
number of retry attempts before giving up on AUX wake is too low, so link
training gives up before the panel finishes waking. Their fix raises the attempt
counts, not the timeouts, validated on two machines.

Current values in this system's 7.2.7 source:

| File | Setting | Value |
|---|---|---|
| `link_dpms.c:80` | `LINK_TRAINING_ATTEMPTS` | 4 |
| `link_detection.c:68` | `LINK_TRAINING_MAX_VERIFY_RETRY` | 2 |

**Status: identified, not applied.** Applying it means patching whichever source
tree produced the `initrd-stackC` amdgpu, which is not on this machine — the
build tree under `/var/cache/5kbuild` was removed after it was confirmed
unnecessary for the audio driver, and it did contain the built module.

Until it is fixed, leave a long dark screen alone.
