# Getting started

The goal is one seamless **5120x2880** desktop across both halves of the A2115
panel, on Linux, with the **stock** graphics driver.

## 1. Check what you have

```bash
# both halves should report connected
for c in /sys/class/drm/card*/status; do
  printf '%-40s %s\n' "$c" "$(cat "$c")"
done

# amdgpu should be the active driver, from the kernel package
modinfo -F filename amdgpu
lspci -nnk | grep -A3 -iE "vga|display"
```

Requirements: kernel 6.x or newer with `amdgpu`, and Mesa. **No patched driver is
needed.**

## 2. Enable tiling

Tiling is a kernel module parameter, applied when the command line is parsed — so
it needs a reboot.

Add `amdgpu.tiled_stitch=1` to the `options=` line of the boot entry you
actually use.

| Distro | Where |
|---|---|
| openSUSE | `/boot/efi/loader/entries/*.conf` |
| Arch | `/boot/loader/entries/*.conf`, or `/etc/kernel/cmdline` |
| Fedora | `grubby --update-kernel=ALL --args=amdgpu.tiled_stitch=1` |
| Debian/Ubuntu | `/etc/default/grub.d/` snippet |
| NixOS | `boot.kernelParams` |

To find your current entry on openSUSE:

```bash
grep -m1 '^default' /boot/efi/loader/loader.conf
sudoedit /boot/efi/loader/entries/<that-entry>.conf
```

> Bootloader paths in these entries are **ESP-relative** — they resolve against
> `/boot/efi`, not `/`. A missing `/` prefix looks fine until reboot.

Reboot.

## 3. Verify

```bash
cat /sys/module/amdgpu/parameters/tiled_stitch      # expect: 1
grep tiled_stitch /proc/cmdline                     # expect the flag

kscreen-doctor -o                                   # expect ONE output, 5120x2880
```

The compositor should report **one** output at 5120x2880. Two outputs at
2560x1440 means tiling is not reaching it.

Also confirm the module is not a local override:

```bash
modinfo -F filename amdgpu | grep -q '/updates/' \
  && echo "WARNING: locally built module" || echo "stock kernel module"
```

## 4. Confirm it is actually seamless

Scripts cannot verify this — a screenshot can look fine while the physical seam
is still there. Check by hand:

1. Drag a window slowly across the vertical midline. A gap or jump shows up
   immediately.
2. Show a 1px vertical grid spanning the full 5120 width. Lines must be
   continuous and evenly spaced through the middle.
3. Check the login greeter too — it is a separate Xorg path.

If there is a gap or a jump, see **[The seam](The-seam)**.

The repository ships a read-only diagnostic:

```bash
sudo scripts/check-5k.sh
```

## If tiling does not take

```bash
modinfo amdgpu | grep -iE 'stitch|tile|link_band'
ls /sys/module/amdgpu/parameters/ | grep -iE 'stitch|tile'
```

Newer amdgpu versions have reworked or dropped `tiled_stitch`. The full decision
tree is in [The seam](The-seam).

## If the machine does not come back

**This machine is often unattended. Read this before changing the default boot
entry.**

A boot can stall **inside the initramfs**, before the network comes up. When
that happens there is no IP address, no Tailscale presence, and no way in —
recovery needs physical access.

**Measured cause.** The two initramfs differ in their dracut arguments:

| Initramfs | Arguments | Plymouth files | Boot |
|---|---|---|---|
| `initrd-stackC` | `--omit 'plymouth resume'` | 1 | **~60–70 s** |
| `initrd-stackC-ply` | `--add 'plymouth' --omit 'resume'` | 216 | **2 h 15 m** |

The one that omits plymouth boots in about a minute. The one bundling 216
Plymouth files stalled for over two hours. `initrd-stackC-ply` and its entry
`5k-stackc-plymouth.conf` have been **deleted**; the 70 MB also freed an ESP
that was blocking all updates.

Backup: `/var/cache/imac-boot-backup/`.

### A separate display fault

Independently, the 5K panel sometimes fails to initialise on a cold boot and the
machine gets no network address while it retries. **Treat a long dark screen
after power-on as normal, not a hang** — leave it alone. Forcing a power cycle
is what risks losing access. Root cause and the unapplied fix are in
[The seam](The-seam).

Separately, and predating any Plymouth work, **the 5K panel sometimes fails to
initialise on boot** and shows a full-brightness error message for hours. A
power cycle fixes it.

### Recovery

1. Force off — hold the power button about 10 seconds.
2. Power on and immediately press `Esc` (the menu has a 15s timeout).
3. Choose the fallback entry, **not** the default:
   ```
   openSUSE Tumbleweed-Slowroll 20260901 (safe fallback, no Plymouth)
   ```
   Same kernel, plain `initrd-stackC`, no `rd.plymouth=1`.
4. It should return to the network.

If it boots the Plymouth default and hangs again, force-cycle and pick the
fallback rather than retrying the default.

### Prevent a repeat

```bash
# point the default at the safe fallback, not the Plymouth entry
sudo sed -i 's/^default .*/default opensuse-slowroll-<version>-1.conf/' \
  /boot/efi/loader/loader.conf
```

Keep a known-good entry as the default. Never make the Plymouth entry the
default on a machine you cannot reach.

## Keeping the machine awake and reachable

An unattended machine that suspends is gone until someone touches it. On this
machine that protection is configured at four levels — `keepawake.service`
(enabled at boot), a blocking `sleep:idle` inhibitor, masked
`sleep`/`suspend`/`hibernate` targets, and `IdleAction=ignore` in
`/etc/systemd/sleep.conf`.

Nothing software survives a **power cut**; that still needs the power button.

## Optional extras on this machine

Neither is required for a working 5K desktop, and neither is a prerequisite:

- **GPU OpenCL** for DaVinci Resolve — see [Audio](Audio) and the repository's
  `docs/fixes.md`.
- **A better-looking login screen** — SDDM's greeter renders tiny on this panel
  because Xorg reports 96 DPI. See the repository's `docs/fixes.md`.
- **Wide-gamut (P3) colour** — see [iGPU and colour](iGPU-and-colour).

## Keeping it working after an update

Updates can overwrite local configuration, and some of it fails **silently** —
most importantly the GPU OpenCL driver, which lives at a hashed path that changes
when its containing runtime updates.

The repository ships three scripts:

```bash
# see what is broken, change nothing
sudo scripts/imac-reapply --check

# re-establish every local customisation
sudo scripts/imac-reapply

# is the patched audio codec present for this kernel?
sudo scripts/imac-audio-module --check
```

Run `--check` after updates.

### Audio first

Before anything else after a recovery, run `sudo ~/bin/imac-audio-fix --dry-run`
and read it. See **[Audio](Audio)** and the
**[runbook](Runbook-recovery-and-audio-fix)**.

### The audio codec must be rebuilt per kernel

`imac-update` does this for you as step 4b, but the rule matters on its own:
the patched CS8409 codec lives in `updates/ext01` and is **per-kernel**. Boot a
kernel it was not built for and you get the stock codec and silent speakers.

```bash
sudo scripts/imac-audio-module --kernel "$(ls -1 /lib/modules | sort -V | tail -1)"
```

It builds against `/lib/modules/<kernel>/build` and refuses to install a module
whose vermagic does not match. Never use DKMS for this codec — see
[Audio](Audio).

Next: **[The seam](The-seam)** if anything looks wrong, or
**[Hardware facts](Hardware-facts)** for what else to know about this machine.