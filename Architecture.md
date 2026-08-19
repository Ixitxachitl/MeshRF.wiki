# Architecture

Three layers: a C++ native core that owns the radio and the DSP, a managed
library that owns the protocol and the database, and an Avalonia app that owns
the UI.

```text
MeshRF.App.Avalonia  (.NET 8 Avalonia — Windows/Linux/macOS)
  - UI, map, waterfall, view models, app settings
  - P/Invoke into native bridge library

MeshRF.Core  (.NET 8 class library)
  - Native interop bindings
  - Meshtastic frame decode/encode helpers
  - Crypto helpers and key handling
  - SQLite stores (channels, nodes, messages, waypoints)

MeshRF.Native  (C++20, built with CMake)
  - SDR HAL (HackRF, RTL-SDR) — IQ in, IQ out
  - Packet-radio HAL (CH341 USB-SPI + SX126x) — framed bytes, no IQ
  - DSP + LoRa modem pipeline
  - Spectrum/waterfall and native packet plumbing
```

## The receive path

```
SDR IQ → DSP → LoRa demod → Meshtastic frame decode → decrypt → parse → UI
```

The interesting part is where an SX1262 stick joins:

```
SX1262 stick ──────────────────────────→ frame decode → decrypt → parse → UI
```

**A hardware modem takes the place of everything left of the frame decode.** It
hands up finished frames instead of IQ, and emits *the same frame events the
software demodulator does*.

That is the design decision the whole hardware-radio feature rests on. Every
layer above the PHY — decrypt, protobuf, routing, MQTT, scripts, the entire UI —
is unchanged and doesn't know which path a frame came from. The only things that
notice are the panels that need IQ specifically: spectrum, waterfall, packet
snapshot and IQ capture, which report that they have nothing to show.

## The transmit path

Either the DSP pipeline runs backwards, modulating LoRa in software and playing
IQ out through a HackRF, or the framed bytes go to an SX1262 stick which does
preamble, sync word, FEC and chirping itself.

Because a stick is a separate USB device, transmitting through one doesn't
interrupt an SDR receiver. A HackRF is one device doing one thing at a time, so
its receive path pauses for the duration of each burst.

## Two HALs

The native core carries two hardware abstraction layers, and they have genuinely
different shapes:

- **SDR HAL** — IQ in, IQ out. HackRF and RTL-SDR.
- **Packet-radio HAL** — framed bytes in, framed bytes out. CH341 USB-SPI
  talking to an SX126x.

They are not variants of one interface, because a sample stream and a frame
queue are not the same kind of thing. What unifies them is the frame event they
both eventually produce.

## Runtime library loading

The SDR and CH341 libraries are loaded **at runtime**, not linked at build time:

- Windows — `hackrf.dll`, `rtlsdr.dll`, `CH341DLLA64.DLL`.
- Linux and macOS — `dlopen` against system packages.

This is why MeshRF runs on a machine with no SDR drivers installed at all, and
only complains when you select a device it can't open. For the CH341 stick it
also means MeshRF works against the same driver binding meshtasticd users already
have, with no Zadig re-bind.

## Storage

SQLite, in the per-user application data directory alongside `settings.json` —
see [[Installation]]. Channels, nodes, messages, waypoints, telemetry series and
location history all persist, which is what makes the telemetry graphs and
location tracks go back as far as you have been listening.

## Protobufs

Schemas come from a git submodule at `third_party/meshtastic_protobufs`, tracking
the `games` branch of
[Ixitxachitl/meshtastic-protobufs](https://github.com/Ixitxachitl/meshtastic-protobufs/tree/games).

That fork's **only** addition to upstream is a set of game/leaderboard messages.
Every other field MeshRF uses — geofence, ATAK, and the rest — is upstream
official Meshtastic.

A few enums are mirrored into `MeshRF.Core` as hand-maintained tables rather than
generated — hardware models, regions and LoRa presets — because they drive
pickers and frequency maths that want to be plain C# data. Tests parse the
`.proto` and diff it against each table, so a submodule bump that adds a model or
renumbers a region fails the build instead of quietly reporting `UNKNOWN_144`.
See [[Building from Source]].

## The scripting engine

Deliberately not a scripting language. `MeshRF.Core/Scripting` implements a
closed vocabulary: a fixed table of triggers, conditions, actions, placeholders
and filters, each a named thing the editor can check for and the help window can
list.

A template engine would need a sandbox, a timeout, and an error surface of its
own; every use these scripts actually have is "paste a value into a sentence".
Filters are pure string-to-string functions, so a chain cannot loop or reach
anything the token did not already carry.

Feed syncs get their own engine rather than being another trigger type, because a
record leaving a feed is not an event — only something holding the previous list
can notice it went. See [[Feed Syncs]].

## UI

Avalonia with MVVM. `RadioViewModel` is split across partial classes by concern —
`.Radio`, `.Map`, `.Mqtt`, `.Scripting`, `.MyNode`, `.NodeFilter`, `.JsonFeed`,
`.TabOrder` — rather than living in one file.

The emoji picker is built from the colour emoji font's **actual glyph coverage**,
so it offers every emoji the system can draw and nothing it can't.

---

Related: [[Building from Source]] · [[Radio Hardware]]
