# Building from Source

MeshRF is a C++20 native core with a .NET 8 Avalonia front end. Windows, Linux
and macOS all build both from source.

Just want to run it? [[Installation]] has prebuilt archives.

## Requirements

Common to every platform:

- **CMake 3.25+**
- **.NET 8 SDK**
- Radio hardware — a HackRF One or RTL-SDR, and/or a CH341+SX1262 USB stick. A
  stick alone is enough for both directions; an SDR alone can receive, and needs
  a HackRF to transmit. See [[Radio Hardware]].

### Windows 10/11 x64

Visual Studio 2022 or newer with **Desktop development with C++** and **.NET
desktop development**. The `windows-x64` preset pins no generator, so CMake uses
the newest Visual Studio it finds.

Also: SDR drivers as needed (typically Zadig/WinUSB), and for an SX1262 stick the
WCH CH341PAR driver package — not Zadig.

### Linux x64

```bash
sudo apt-get install -y ninja-build cmake libhackrf-dev librtlsdr-dev \
                        libusb-1.0-0-dev libudev-dev \
                        autoconf autoconf-archive automake libtool
```

### macOS (arm64 or x64)

```bash
brew install ninja cmake hackrf librtlsdr libusb autoconf autoconf-archive automake libtool
```

Linux and macOS also need **`VCPKG_ROOT`** pointing at a vcpkg checkout.

The autotools packages are for vcpkg's own `libusb` port, which configures from
source.

## Submodules

```powershell
git submodule update --init --recursive
```

If you use the VS Code **Build Native** / **Build & Run** tasks, this happens
automatically via the `Init Submodules` task.

| Submodule | |
| --- | --- |
| `third_party/meshtastic_protobufs` | Meshtastic protobuf schemas. Tracks the `games` branch of [Ixitxachitl/meshtastic-protobufs](https://github.com/Ixitxachitl/meshtastic-protobufs/tree/games), a fork of [meshtastic/protobufs](https://github.com/meshtastic/protobufs) whose **only** addition is a set of game/leaderboard messages. Every other field MeshRF uses — geofence, ATAK and the rest — is upstream Meshtastic. |
| `third_party/hackrf` | HackRF source. Built during the native build **on Windows only**. |
| `third_party/rtlsdr` | RTL-SDR source. Same. |

To pull the latest protobuf schemas later:

```powershell
git submodule update --remote -- third_party/meshtastic_protobufs
```

**Run the tests after a bump.** The schemas themselves are compiled — `Grpc.Tools`
runs protoc over every `.proto` in the submodule, so `Meshtastic.Protobufs.*` is
generated and follows a bump on its own. Two tables in `MeshRF.Core` do not:
`Region` and `LoraPreset` are declared by hand, because what MeshRF needs from
them is band edges, channel spacing and SF/BW/CR — firmware C++ constants that
appear in no `.proto` at all. Only their names and numbers can be checked against
the schema, and `RegionSyncTests` and `LoraPresetSyncTests` do that by parsing
`config.proto` and diffing.

`HardwareModelsSyncTests` looks similar and is doing something else. Hardware
models used to be a hand-written table too, until a bump added one and the copy
sat a version behind — every node reporting it read as `UNKNOWN_144` in the
Nodes table, which looks like somebody else's node misbehaving rather than like
MeshRF being out of date. `HardwareModels` now derives its list from the
generated enum's `OriginalName` attributes, and the test checks the derivation
against the `.proto` as text.

## Quick start (VS Code)

From a fresh clone, run the task **Build & Run**. The chain initializes
submodules, configures and builds the native components, deploys the bridge and
runtime DLLs into the app output, builds the managed app, and runs it.

Tasks are also included for configure, build, test and run individually.

## Native (CMake)

```powershell
# Windows
cmake --preset windows-x64
cmake --build build/windows-x64 --config RelWithDebInfo -j
```

```bash
# Linux. Ninja is single-config, so the build type is set at configure time.
cmake --preset linux-x64 -D CMAKE_BUILD_TYPE=Release
cmake --build build/linux-x64 -j

# macOS (use macos-x64 on Intel)
cmake --preset macos-arm64 -D CMAKE_BUILD_TYPE=Release
cmake --build build/macos-arm64 -j
```

**Build `RelWithDebInfo` or `Release`, not `Debug`.** The default development
flow expects `RelWithDebInfo` for practical SDR throughput — a Debug native
build will not keep up with a live IQ stream.

### Platform differences

- **Windows** builds the native SDR dependencies from the source submodules and
  copies the resulting runtime DLLs next to the app outputs.
- **Linux and macOS** take them from system packages and load them at runtime via
  `dlopen`, so those submodules are not built there.
- **Windows** auto-provisions a repo-local `.vcpkg` when no toolchain is
  supplied. It is cloned in full on purpose: `vcpkg.json` pins a
  `builtin-baseline` commit that a shallow clone cannot resolve.

## Managed app

```powershell
dotnet build app/MeshRF.App.Avalonia/MeshRF.App.Avalonia.csproj -c Debug --nologo
```

The app project copies the native bridge — `MeshRF.Native.dll`,
`libMeshRF.Native.so` or `libMeshRF.Native.dylib` — and on Windows the SDR
runtime DLLs, from `build/<preset>/bin/` into the managed output folder after
build.

## Run

```powershell
dotnet run --project app/MeshRF.App.Avalonia/MeshRF.App.Avalonia.csproj -c Debug --no-build
```

## Tests

```powershell
# Native
ctest --test-dir build/windows-x64 --output-on-failure -C RelWithDebInfo

# Managed
dotnet test tests/managed/MeshRF.Tests.csproj --nologo
```

## Release packaging

`scripts/build-release.ps1` runs under **PowerShell 7** on all three platforms.
It detects the host, picks the matching CMake preset, RID and archive format, and
builds a self-contained single-file release into `dist/`.

```powershell
# Package for the host platform
pwsh scripts/build-release.ps1

# Override the version, and optionally tag it
pwsh scripts/build-release.ps1 -Version 2.0.1
pwsh scripts/build-release.ps1 -Tag
```

| Host | Artifact |
| --- | --- |
| Windows | `MeshRF-v<version>-win-x64.zip` |
| Linux | `MeshRF-v<version>-linux-x64.tar.gz` |
| macOS | `MeshRF-v<version>-osx-arm64.zip` (or `-osx-x64`) |

The version comes from the app project's `VersionPrefix`, falling back to
`Directory.Build.props`. The bundle includes the published app, the native bridge
(plus the SDR runtime DLLs on Windows), `LICENSE`, `README.md`, and on Linux a
`.desktop` entry and icon.

### CI

Native libraries cannot be cross-compiled, so each platform's artifact must be
built on that platform — or in CI. `.github/workflows/release.yml` builds all
three on their own runners and drafts a GitHub release when a `v*` tag is pushed.
It checks the tag against `VersionPrefix` first and **fails loudly on a
mismatch**.

## Repository layout

| Path | Purpose |
| --- | --- |
| `app/MeshRF.App.Avalonia/` | Cross-platform desktop application |
| `app/MeshRF.Core/` | Managed protocol/interop/storage library |
| `native/core/` | C++ SDR/DSP/LoRa core, plus the CH341+SX126x packet radio |
| `native/bridge/` | C ABI bridge DLL for P/Invoke |
| `tests/managed/` | Managed unit tests |
| `tests/native/` | Native unit tests |
| `scripts/` | Utility and release scripts |
| `samples/scripts/` | Sample automation scripts |
| `third_party/` | Submodules |

## Licensing

**GPL-3.0-or-later.** See
[LICENSE](https://github.com/Ixitxachitl/MeshRF/blob/main/LICENSE).

Upstream references influencing licensing and implementation:

- [gr-lora_sdr](https://github.com/tapparelj/gr-lora_sdr)
- [meshtastic/protobufs](https://github.com/meshtastic/protobufs)
- [meshtastic/firmware](https://github.com/meshtastic/firmware)

---

Next: [[Architecture]]
