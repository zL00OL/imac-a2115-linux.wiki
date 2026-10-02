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