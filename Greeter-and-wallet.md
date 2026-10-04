# Greeter scaling and the KDE Wallet

Two problems, both solved by hand on the machine on 2026-10-04. Recorded here
because the obvious approaches all fail silently.

## Login screen at 100%

The greeter is **Qt 6** (`sddm-greeter-qt6`) running on **Wayland**
(`kwin_wayland`), theme `McMojave`. The working config is
`/etc/sddm.conf.d/hidpi.conf`:

```ini
[General]
GreeterEnvironment=QT_SCREEN_SCALE_FACTORS=2.0,QT_FONT_DPI=192

[Wayland]
EnableHiDPI=true

[X11]
EnableHiDPI=true
ServerArguments=-nolisten tcp -dpi 192
```

### Three traps

**1. `GreeterEnvironment` uses COMMAS, not semicolons.**

```
GreeterEnvironment=QT_SCREEN_SCALE_FACTORS=2.0,QT_FONT_DPI=192    works
GreeterEnvironment=QT_A=1;QT_B=2                                   silently ignored
```

A semicolon makes SDDM treat the whole string as one malformed variable name and
throw it away. No error is printed, so it looks like the setting does nothing.

**2. `EnableHiDPI` belongs in `[Wayland]` / `[X11]`, not `[Theme]`.**

The `sddm.conf(5)` man page lists it under `[Theme]`, which is wrong. It is read
per display-server section.

**3. `DisplayCommand` cannot work here, and replaces the default Xsetup.**

It runs as **root** only when `General.DisplayServer` is `x11`. This greeter is
Wayland, so it runs as the `sddm` user — an `xrandr --dpi` call there does
nothing. Setting `DisplayCommand` also *replaces*
`/usr/share/sddm/scripts/Xsetup`, so a useless wrapper silently disables the
stock one. Don't set it for a Wayland greeter.

### Why scaling is needed at all

`EnableHiDPI` already defaults to `true`, but Qt derives scale from the DPI the
display reports. This panel reports **96 DPI** at 5120x2880, so Qt correctly
chooses 1x and draws the UI 1:1 — tiny. The scale has to be forced.

## KDE Wallet asking for a password at login

**The wallet had a password.** Setting it to **empty** fixes it, because there
is then nothing to unlock:

```
System Settings → Account Details → KDE Wallet → password: (blank)
```

or `kwalletmanager5`.

### What got it wrong first

A long detour concluded `pam_kwallet5.so` could not pass the login password to
`kwalletd6`, because `kwalletd6` has no socket strings and the handoff uses a
unix socket. On that reasoning the PAM entries were commented out — a mistake,
since they were innocent and had been doing nothing for an unrelated reason:

**`/etc/pam.d/sddm` did not exist.** The `sddm-qt6` package ships it as
`/usr/lib/pam.d/sddm`, and libpam only reads `/etc/pam.d`. With no service file,
PAM silently falls back to a compiled-in permissive default — which is why
`sshd` and `sudo` appeared to work while `pam_kwallet` never ran at graphical
login.

```bash
sudo ln -s /usr/lib/pam.d/sddm /etc/pam.d/sddm
sudo ln -s /usr/lib/pam.d/sddm-greeter /etc/pam.d/sddm-greeter
```

Those links are now in place (and `pam_kwallet5.so` is active again).

Creating a `kdewallet` whose password matches the login password is the usual
advice, but it is unnecessary once the wallet password is empty.

## Verifying

```bash
~/bin/imac-reapply --check | sed -n '/greeter/,/^$/p'
```

It flags semicolon separators as the silent failure they are, and checks the
Qt6 scale factor and `EnableHiDPI` are present.
