# Runbook: recovering the machine and applying the audio fix

Written 2026-10-03 while the machine was unreachable after a reboot through
the Plymouth boot entry.

## 1. Recover physical access

The machine may be powered on and hung at a full-brightness error, or powered
off. Either way there is no network, so there is no way in remotely.

1. **Force off** — hold the power button about 10 seconds.
2. **Power on**, then press `Esc` (systemd-boot has a 15 s timeout).
3. Choose the **fallback** entry, not the default:
   ```
   openSUSE Tumbleweed-Slowroll 20260901 (safe fallback, no Plymouth)
   ```
   Same kernel, plain `initrd-stackC`, no `rd.plymouth=1`.
4. SSH should come back within a minute or two.

If it boots the Plymouth default and hangs again, force-cycle and pick the
fallback. Do not retry the default.

## 2. Immediately take Plymouth out of the boot path

Before anything else, so it cannot recur unattended:

```bash
grep -m1 '^default' /boot/efi/loader/loader.conf
sudo sed -i 's/^default .*/default opensuse-slowroll-<version>-1.conf/' \
  /boot/efi/loader/loader.conf
grep -m1 '^default' /boot/efi/loader/loader.conf   # verify
```

Also extend the timeout so there is time to pick an entry:

```bash
sudo sed -i 's/^timeout .*/timeout 30/' /boot/efi/loader/loader.conf
```

**Photograph the error text on the screen before rebooting** if it appears
again. Every diagnosis of the hang so far is inference; the message would settle
it.

## 3. Confirm the machine will stay awake and reachable

```bash
systemctl is-active keepawake.service      # want active
systemctl is-enabled keepawake.service     # want enabled
systemctl is-enabled sleep.target suspend.target hibernate.target
                                          # want masked, masked, masked
grep -E 'IdleAction|HandleLidSwitch' /etc/systemd/sleep.conf
```

If `keepawake` is missing, recreate it — it must be `enabled` so it comes back
after every reboot:

```bash
sudo tee /etc/systemd/system/keepawake.service >/dev/null <<'EOF'
[Unit]
Description=Prevent idle sleep and suspend on this headless iMac
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/systemd-inhibit --what=idle:sleep --who=keepawake --why="headless iMac, must stay reachable" sleep infinity
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now keepawake.service
```

## 4. Clean up the failed audio module

The hand-built `updates/ext01` module could not load (`disagrees about version
of symbol module_layout`). It was removed, so the stock module should be back.
Verify, and remove any leftovers:

```bash
modinfo -n snd_hda_codec_cs8409    # want .../kernel/sound/hda/codecs/cirrus/...
ls /lib/modules/$(uname -r)/updates/ext01/ 2>/dev/null
sudo ~/bin/imac-audio-module --uninstall   # if the ext01 module is still there
dkms status | grep -i macbookpro            # want nothing, or 0.2 to remove
sudo dkms remove snd_hda_macbookpro/0.2 --all
```

## 5. Apply the audio fix

```bash
sudo ~/bin/imac-audio-fix --dry-run    # read this first
sudo ~/bin/imac-audio-fix
sudo ~/bin/imac-audio-fix --check
```

This writes `power_save=0`, installs davidjo's driver with the DKMS path fix,
forces the 4-channel profile with `api.alsa.soft-mixer = true`, and sets the
PipeWire crossover chain aside. **It does not reboot.**

## 6. Reboot — in person, with a keyboard on the machine

```bash
sudo reboot
```

Do this only when you can press keys if it hangs.

## 7. Verify

```bash
sudo ~/bin/imac-audio-fix --check
cat /sys/module/snd_hda_intel/parameters/power_save        # want N
modinfo -n snd_hda_codec_cs8409                            # want updates/dkms
grep -m1 Codec: /proc/asound/card0/codec#0                 # want CS8409/CS42L83
grep -E '^0[0-9]-00' /proc/asound/pcm                      # want a 4-channel PCM
```

Then play something and listen to **all four** internal speakers.

If silent, capture these three facts:

1. Does `--check` report `power_save=N`?
2. Does the codec dump show the CS42L83 sub-codec?
3. With a 4-channel stream, do channels 0 and 3 play and 1 and 2 stay silent?

Those separate cause 1 (power management) from cause 2 (TDM slots).

## 8. Only then update

The kernel module is per-kernel, so an update needs the codec rebuilt for the
new kernel. `imac-update` does this as step 4b, but expect a long compile and
**only run it when you are at the machine**.

```bash
sudo ~/bin/imac-update --dry-run
```

Note `zypper` offers kernel **7.2.7**. Taking it means a fresh source tree and a
full build. Audio first, updates second.