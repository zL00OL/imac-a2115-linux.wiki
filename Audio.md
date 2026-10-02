# Audio

**Status: one open problem.** The chain is configured, but the result sounds
wrong. The root cause is now identified; the fix is not yet applied.

## The open problem

**Symptom:** distorted and compressed at *every* volume level. Loud at 15%.
Below 15% there is no sound at all.

**Why that combination is informative:** distortion constant across levels is
**not** clipping. Clipping scales with volume. Constant distortion plus a hard
low-volume cutoff points at a **limiter/compressor or a codec effect**, not at
headroom.

## Most likely cause: a boosted low shelf with no limiter

The sibling project
[ahmadtv/omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3)
documents this exact failure on the iMac18,3, and its analysis fits precisely:

> "The CS8409/CS42L83 codec applies no DSP on Linux, so this supplies the voicing
> macOS does in software: lift the low end the small sealed cabinets cannot
> produce... The limiter replaces a hard clamp used earlier. With a **+7 dB low
> shelf**, bass transients on a loud master **exceed full scale**, and a clamp
> resolves that by **clipping** them. The limiter resolves it by **lookahead gain
> reduction** instead, which is the same protection without the distortion."

So the chain almost certainly does what macOS does — a **low-shelf boost** — and
with no limiter after it, boosted bass transients **clip**. Combined with raising
the ALSA `Master` to 100%, that produces exactly what is heard: loud and squashed
at every level.

Their fix is an **LSP lookahead limiter** as the final node, with **input gain at
unity**. Their cautions, worth carrying over:

- Do **not** raise the limiter threshold to reduce distortion — trim `g_in`
  instead, or the bass audibly pumps.
- Wire it **stereo, with channels explicitly routed**. A mono graph limits each
  side independently and **shifts the stereo image** on bass transients.
- It needs `lsp-plugins-lv2`.
- The codec exposes speakers and headphones as **two ports on one sink**, not
  separate sinks, so a pinned output affects both.

## Diagnose it yourself

Isolate which layer is at fault:

```bash
# 1. raw path, bypasses PipeWire entirely
speaker-test -D hw:0,0 -c2 -t sine -f 440 -l1
```

- **Clean raw** → the fault is in the PipeWire chain
- **Distorted raw** → codec/amp/driver, and the chain is innocent

Then:

```bash
# 2. ALSA-side effects, particularly on the CS8409
amixer -c0 contents | grep -iE "limiter|comp|boost|loudness|smart|effect|dsp"

# 3. any compressor/limiter/volume-ramp node in the chain?
grep -oiE "name = [a-z0-9_]+" \
  ~/.config/pipewire/pipewire.conf.d/90-imac-speakers.conf | sort -u
```

## The chain

`~/.config/pipewire/pipewire.conf.d/90-imac-speakers.conf` — 83 filter nodes,
backed up as `90-imac-speakers.conf.bak-20261001-192120`.

All six linear stages (`prel`, `prer`, `gtwl`, `gtwr`, `gwol`, `gwor`) are at
unity gain.

> ### Do not run `generate-filter-chain.py`
> The authoritative generator still emits the old **attenuated** values and will
> silently revert the unity-gain fix. Update the generator before running it.

## An earlier misdiagnosis, recorded

The original symptom was near-silence. That was read as broken routing and
"fixed" by removing all attenuation and raising ALSA `Master` from 3% to 100%.

**That was the wrong call.** The quietness was simply extreme attenuation
(~55 dB), not a fault. The correct fix was unity gain *plus* a sensible output
level with headroom protection — and the level was never established, which is
probably the actual remaining problem.

## The CS8409 codec

The audio codec is a Cirrus Logic CS8409. The kernel driver cannot drive it
usefully out of the box, and a working driver exists as a **DKMS module**:

- [jackdanyell/imac18-3-cs8409-linux-audio](https://github.com/jackdanyell/imac18-3-cs8409-linux-audio)
  — upstream
- [MarkPronkin's multi-distro fork](https://github.com/MarkPronkin/imac5k-universal-linux-patcher)
  — cross-distro

Because it is DKMS, it rebuilds on kernel updates. **Whether this machine's
module is DKMS-managed or a loose `.ko` has not been confirmed** — if it is
loose, a kernel update would silently lose the audio fix, because a new
`/usr/lib/modules/<version>/` directory would not be populated.

> Watch out: **once the hidden Intel iGPU becomes visible, `snd_hda_intel` waits
> on i915 forever and the speakers and microphones vanish.** See
> [iGPU and colour](iGPU-and-colour).

Related: [Troubleshooting](Troubleshooting), [Hardware facts](Hardware-facts)