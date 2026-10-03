# Audio

**Status: BROKEN. No working fix is known.**

Rear pair works. Front pair is silent. Nothing in PipeWire, WirePlumber or ALSA
changes this.

> The earlier version of this page blamed gain staging and a missing lookahead
> limiter. **That diagnosis was wrong** — it was a red herring. The problem is
> the codec driver, not the audio graph. The PipeWire chain is not the cause;
> do not spend time there.

## What we know

| Observation | Meaning |
|---|---|
| Rear pair audible, front pair silent | one amplifier channel undriven |
| `line_outs=2 (0x24/0x25) type:speaker`, `speaker_outs=0` | naming artifact, **not** proof of dead hardware |
| `hp_outs=1` | headphone path present |
| A 4-channel sink appears (`Built-in Audio Analog Surround 4.0`) | the format the codec wants is reachable |
| Codec wants 4 channels, 44.1 kHz, S24_3LE | per the driver documentation |

## The codec driver problem

This machine is an **iMac19,1 / A2115**. The driver everyone recommends,
[jackdanyell/imac18-3-cs8409-linux-audio](https://github.com/jackdanyell/imac18-3-cs8409-linux-audio),
is written for the **iMac18,3** and its installer refuses any other model by
design. It has still never produced working front speakers here.

### Why DKMS fails and manual installs work

Its own issue tracker has two contradictory results, and the difference is the
whole story:

| Report | Install method | Result |
|---|---|---|
| issue #2 | by hand into `/lib/modules/<k>/updates/ext01/` | **internal speakers worked** |
| issue #3 | via **DKMS** | no PCM device at all; silent |

`updates/ext01` sorts **before** `updates/dkms`, so a module placed there wins
the codec bind. **DKMS cannot express that ordering**, which is why it fails.
Build and install into `ext01` instead — that is what
`scripts/imac-audio-module` does.

### Two build traps

**1. The Apple code compiles out silently.** `APPLE_CODECS` and
`APPLE_PINSENSE_FIXUP` gate the amplifier and pin handling. Without them the
module builds, loads, and contains no Apple support. Put them in the cirrus
`Makefile` (`ccflags-y`) — **not** `KCFLAGS`, which dirties the whole tree and
forces a full kernel rebuild.

**2. A mismatched tree produces a module that will not load at all:**

```
snd_hda_codec_cs8409: disagrees about version of symbol module_layout
```

`vermagic` **matches**, so a vermagic check does not catch this. The real
discriminator is the `module_layout` CRC:

| Tree | `module_layout` CRC |
|---|---|
| `/usr/src/linux-7.2.2-1-obj/x86_64/default` (correct) | `0xbb7f52aa` |
| self-fetched `linux-7.2.2` source (wrong `.config`) | `0x60b44b0b` |

Always build against `/lib/modules/$(uname -r)/build`.

## Verifying state

```bash
modinfo -n snd_hda_codec_cs8409
# want: .../updates/ext01/snd-hda-codec-cs8409.ko

dmesg | grep -A4 'autoconfig for CS8409'
# want: "Primary patch_cs8409 NOT FOUND trying APPLE"
#       and a PCM named CS8409/CS42L83 Analog
```

If you see `Cirrus Logic Generic` in `/proc/asound/card0/codec#0`, the codec
has fallen back to the generic driver and the patched path is not active.

The external **Behringer UMC204HD** works and is unaffected by any of this.