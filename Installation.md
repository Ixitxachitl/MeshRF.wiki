# Installation

Grab a release archive, install the driver for your radio, unzip, run. There is
no installer and nothing is written outside your user profile.

Prefer to compile? See [[Building from Source]].

## Download

[Releases](https://github.com/Ixitxachitl/MeshRF/releases) carries a
self-contained single-file build per platform — the .NET runtime is inside it,
so no SDK or runtime install is needed to *run* MeshRF.

| Platform | Archive |
| --- | --- |
| Windows x64 | `MeshRF-v<version>-win-x64.zip` |
| Linux x64 | `MeshRF-v<version>-linux-x64.tar.gz` |
| macOS Apple silicon | `MeshRF-v<version>-osx-arm64.zip` |

Each bundle contains the app, the native bridge library, `LICENSE`, `README.md`,
and on Linux a `.desktop` entry and icon.

There is no Intel Mac download. CI builds macOS on Apple silicon runners, so the
only published macOS archive is `osx-arm64` — an Intel Mac needs a build from
source, which the release script handles (it picks the `osx-x64` runtime and the
`macos-x64` CMake preset automatically). See [[Building from Source]].

Windows is the most exercised platform. Linux and macOS builds come off CI and
have had far less time on real radio hardware — they build and run, but expect
to be the first person to hit a given rough edge.

## Drivers

MeshRF loads its radio libraries at runtime, so nothing here is required at
install time — only for the device you actually intend to use.

### HackRF One / RTL-SDR

**Windows.** The device needs a WinUSB binding, which normally means
[Zadig](https://zadig.akeo.ie/). If you already use the dongle with SDR#, SDR++,
GQRX or similar, the binding is done and there is nothing to do here. The SDR
runtime DLLs (`hackrf.dll`, `rtlsdr.dll`) ship inside the release bundle.

**Linux.** Install the system libraries and udev rules:

```bash
sudo apt-get install -y libhackrf0 librtlsdr0
```

Your distribution's `hackrf`/`rtl-sdr` packages install the udev rules that let
a non-root user open the device. Log out and back in after installing them.

**macOS.**

```bash
brew install hackrf librtlsdr
```

### CH341 + SX1262 USB stick

**Windows.** Install the WCH
[CH341PAR](https://www.wch-ic.com/downloads/CH341PAR_EXE.html) package. MeshRF
loads `CH341DLLA64.DLL` at runtime, which is the same driver binding meshtasticd
users already have — no Zadig re-bind, nothing to configure.

**Linux.** libusb, the same path meshtasticd uses. The `ch341` kernel module
claims the device first, so it has to be blacklisted or detached, and the device
needs udev permissions.

**macOS.** libusb via Homebrew, as above.

Full detail, including which board to pick and why it matters, is in
[[SX1262 USB Sticks]].

## Running it

Unzip anywhere and launch the executable.

**macOS Gatekeeper.** The archive is unsigned, so the first launch is blocked.
Right-click the app and choose *Open*, or clear the quarantine attribute:

```bash
xattr -dr com.apple.quarantine /path/to/MeshRF
```

**Linux.** Mark it executable if the archive lost the bit:

```bash
chmod +x MeshRF
```

## Where MeshRF keeps its files

Everything lives under one per-user directory. Deleting it resets the app
completely; backing it up preserves your identity, channels and history.

| | Path |
| --- | --- |
| Windows | `%APPDATA%\MeshRF\` |
| Linux | `~/.config/MeshRF/` |
| macOS | `~/Library/Application Support/MeshRF/` |

Inside it:

- `settings.json` — every setting in the app, including your node identity and
  private key.
- the SQLite database — channels, nodes, messages, waypoints, telemetry and
  location history.
- `scripts/` — one YAML file per automation script. See [[Automation Scripts]].

Your private key and stored credentials are in here. Treat the folder the way
you would treat any other keystore, and don't paste `settings.json` into an
issue report.

## Upgrading

Unzip the new version over the old one, or beside it. Settings and history live
outside the install directory, so an upgrade keeps everything and a downgrade
picks up where it left off.

---

Next: [[First Run]] — pick a region, a preset and a channel, and get a decode.
