# TVRa1n

<p align="center">
  <img src="icon.png" width="180" alt="TVRa1n icon">
</p>

A native macOS app that automates the full tethered jailbreak chain for the
**Apple TV 4K (2nd generation)** — `AppleTV11,1`, A12 / T8020.

One button: DFU detection → checkm8 boot chain → bootstrap → package
installation. Fully offline — every artifact ships inside the app bundle.

![platform](https://img.shields.io/badge/platform-macOS%20(Apple%20Silicon%20%2B%20Intel)-lightgrey)
![device](https://img.shields.io/badge/device-AppleTV11%2C1-blue)
![tvOS 26.6](https://img.shields.io/badge/tvOS%2026.6-tested-brightgreen)
![tvOS 18.x](https://img.shields.io/badge/tvOS%2018.x-compatible-yellow)

## Supported tvOS versions

| tvOS | Status |
|---|---|
| **26.6** | ✅ Tested end-to-end with TVRa1n |
| **18.x** (18.4 / 18.5 / 18.6) | 🟡 Compatible — supported by the upstream boot chain, all bundled binaries target tvOS 12–14+, not yet tested with TVRa1n |
| Other versions | ⚪️ Untested |

Tested on tvOS 18.x? Please open an issue with your log (the log panel has a
copy button) so the status can be updated.

## What it does

```
DFU detect → iBSS (patched) → yoloDFU → PongoOS → KPF → jbinit → bootstrap → packages
```

1. **Prepare** — verifies all bundled components and the required Mac tools
   (`irecovery`, `python3`, `pyusb` + `libusb`), and shows how to install
   anything missing
2. **DFU Mode** — detects the Apple TV in PWND DFU over USB (IOKit),
   live — no manual refresh
3. **Boot Chain** — runs the checkm8 boot chain: patched iBSS → yoloDFU →
   PongoOS → KPF → `bootx`; fails loudly if the device never leaves PongoOS
4. **Bootstrap** — installs a rootless Procursus bootstrap into `/var/jb`
   via preboot, with automatic retry on transient failures
5. **Packages** — installs the bundled `.deb` packages over SSH:
   **ElleKit** first, then **Pyra**. Packages you installed before a
   re-jailbreak are restored automatically

Everything after DFU entry runs unattended, and every step reports its real
result — failures are shown as failures, not as "done".

## What's included on the Apple TV

- **Pyra** — native package manager for jailbroken Apple TV
- **ElleKit** — tweak injection (tvOS rootless build), so tweaks work right
  after the jailbreak
- **SSH** on port 44 (key-based login is set up and repaired automatically)

## Requirements

**Hardware:**
- Apple TV 4K 2nd gen (`AppleTV11,1`, A12/T8020)
- A DCSD cable (or equivalent) to enter DFU
- A Foxlink X892 (or similar) breakout adapter for the hidden Lightning port
- A Waveshare RP2350 USB-A board, flashed with `usbliter8`
  (the app includes a step-by-step flashing wizard)

**Software:**
- macOS 14 or later, Apple Silicon or Intel
- `irecovery`, `python3`, `pyusb` + `libusb`:

```sh
brew install libirecovery libusb python
pip3 install --break-system-packages pyusb
```

- No Xcode required to run the pre-built app

## Installation

Download `TVRa1n.app.zip` from the
[latest release](https://github.com/Fauxly/TVRa1n/releases/latest), unzip it
and move `TVRa1n.app` to `/Applications`.

The app isn't notarized, so on first launch: right-click → **Open** → **Open
Anyway**, or run:

```sh
xattr -cr /Applications/TVRa1n.app
```

### Updates

TVRa1n checks GitHub for new releases on launch (or via the **Update** button).
Updates download with a progress bar, install in place and relaunch the app.
The current version is shown in the title bar.

> Launch the app from `/Applications`, not from Downloads — macOS doesn't
> allow apps to update themselves from a quarantined location.

## Usage

1. Enter your Apple TV into **PWND DFU**:
   - DCSD → Foxlink → Apple TV → power on (enters DFU)
   - Disconnect DCSD, connect the flashed RP2350 → wait for the green LED
   - Disconnect the RP2350, connect the Mac directly via Lightning → Foxlink
2. Open **TVRa1n** and start the jailbreak — the boot chain starts
   automatically as soon as PWND DFU is detected
3. Enter your Apple TV's IP address when asked (it's remembered for next
   time) — Bootstrap and Packages run automatically
4. Done — SSH is available on port 44:

```sh
ssh -p 44 -i ~/.ssh/atv_jailbreak_key root@<apple-tv-ip>
```

(default password `alpine` if you don't use the key)

## Re-jailbreaking after a reboot

The jailbreak is **tethered**: repeat steps 1–2 after every reboot.

- Before a planned reboot, press **Prepare for reboot** on the final screen —
  it removes the bootstrap so the next DFU boot starts clean
- If TVRa1n finds the previous jailbreak still active, it cleans it up
  automatically
- Apps installed via Pyra survive re-jailbreaks; the bootstrap and your
  previously installed packages are reinstalled for you

## Bundled components

Everything is bundled inside the app — nothing is downloaded at runtime:

| Component | Purpose |
|---|---|
| `ibss.yolodfu.bin` | Patched iBSS with yoloDFU wrapper/runtime |
| `pongo-container.bin` | Compressed PongoOS payload |
| `checkra1n-kpf-pongo` | Kernel patchfinder module |
| `ramdisk.dmg` / `binpack.dmg` | jbinit userspace payloads (patched for clean re-jailbreaks) |
| `boot.sh`, `send_pongo.py`, `pongoterm` | Boot chain driver scripts |
| `bootstrap-ssh-iphoneos-arm64.tar.zst` | Rootless Procursus bootstrap |
| `ellekit.deb` | ElleKit 1.1.3 tweak injector (appletvos-arm64-rootless) |
| `pyra.deb` | Pyra package manager |
| `usbliter8.uf2` | Firmware for the RP2350 checkm8 delivery board |

## Troubleshooting

| Problem | Fix |
|---|---|
| App won't open ("damaged" / "can't be opened") | `xattr -cr /Applications/TVRa1n.app` |
| "DFU not found" | Check the cable chain and that the RP2350 LED was green; the Prepare step lists missing Mac tools |
| Stuck after `bootx` | Your tvOS version may not be supported — see the table above, and send the log |
| SSH "Permission denied" | TVRa1n re-installs its SSH key automatically via password; make sure the root password is `alpine` or set it in the app |

## Building the boot chain artifacts yourself

If you want to rebuild the artifacts from source (e.g. for a different tvOS
build), see [atv2nd-jailbreak](https://github.com/Fauxly/atv2nd-jailbreak)
for the underlying component repositories (`usbliter8`, `yolodfu`, `PongoOS`,
`jbinit`) and the `Makefile`/`boot.sh` this app wraps.

## Credits

Built on top of:
- [usbliter8](https://github.com/Fauxly/usbliter8) — checkm8 delivery via
  RP2350, with T8020 trampoline preservation
- [yoloDFU](https://github.com/Fauxly/yolodfu) — EL1 runtime and PongoOS
  transport
- [PongoOS](https://github.com/Fauxly/PongoOS) / checkra1n KPF — kernel
  patchfinder
- [jbinit](https://github.com/Fauxly/jbinit) / palera1n — rootless userspace
  bootstrap
- [ElleKit](https://github.com/tealbathingsuit/ellekit) — tweak injection
  (tvOS build from the [palera1n repo](https://repo.palera.in/))

## Disclaimer

For security research, device recovery research, and devices you own or
have permission to test. Use responsibly and follow local laws.
