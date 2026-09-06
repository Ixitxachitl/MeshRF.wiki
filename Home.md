# MeshRF

MeshRF is a cross-platform Meshtastic transceiver that needs no LoRa modem chip.
It takes IQ from an SDR — a HackRF One or an RTL-SDR — demodulates LoRa in
software on the host CPU, decodes Meshtastic frames, decrypts channel payloads,
parses the protobufs, and puts the result in a desktop UI with channels, nodes,
a map, telemetry and messaging. Transmit runs the same pipeline backwards onto a
HackRF, or hands framed bytes to a CH341+SX1262 USB stick.

That is the whole of it: a general-purpose radio and a computer, doing what a
dedicated node does, with the signal visible at every stage.

**Current release line: v2.5.0** — [Releases](https://github.com/Ixitxachitl/MeshRF/releases)

---

## Start here

| If you want to | Read |
| --- | --- |
| Download it and get a waterfall on screen | [[Installation]] then [[First Run]] |
| Know what hardware to buy | [[Radio Hardware]] |
| Transmit at a useful power level | [[SX1262 USB Sticks]] |
| Send and receive messages | [[Channels and Messaging]] |
| Be on more than one preset's mesh at once | [[Listening on Several Presets]] |
| Put nodes on a map | [[Map and Waypoints]] |
| Work out what your station reaches, and where to put the next one | [[RF Planning]] |
| Bridge the mesh to a broker | [[MQTT Bridge]] |
| Make it answer messages by itself | [[Automation Scripts]] |
| Build it from source | [[Building from Source]] |
| Work out why something is not working | [[Troubleshooting]] |

## What it does

**Radio.** Runtime-selectable backend, with RX and TX chosen independently — an
SDR receiver paired with a hardware transmitter is the intended setup. Software
LoRa demod and mod with the Meshtastic presets, live spectrum and waterfall,
packet-linked snapshots, and IQ capture. One capture can carry several presets
at once, making the station a full node on each of those meshes. See
[[Radio Hardware]], [[Listening on Several Presets]] and
[[Spectrum and Diagnostics]].

**Protocol.** Channel decode and decrypt with PSK handling, channel and direct
messaging, PKC direct messages over X25519 with AES-256-CCM, routing ACK/NACK
delivery state, reply threading, emoji reactions, waypoints with circular and
bounding-box geofences, traceroute, position and node-info exchanges, and
relay routing. See [[Channels and Messaging]].

**Data.** SQLite-backed channels, nodes, messages and waypoints. Device and
environment metrics with history graphs, channel utilization and TX airtime,
an OpenStreetMap view with clustering and location history, and a raw
decoded-packet JSON feed with export. See [[Nodes and Telemetry]].

**RF planning.** Terrain-aware link profiles, coverage sweeps and a 360° horizon
from real elevation and OpenStreetMap building outlines, with a propagation model
fitted to what this station has actually heard rather than assumed. Every tool
works from a chosen point as readily as from home, so it answers where to put the
next node as well as what the current one reaches. See [[RF Planning]].

**Bridging and automation.** A full MQTT bridge mirroring firmware's module,
including map reports and optional JSON publish/subscribe
([[MQTT Bridge]]); and YAML automation scripts that answer messages, call REST
APIs and mirror external feeds onto the map
([[Automation Scripts]], [[Script Reference]], [[Feed Syncs]]).

## What it is not

MeshRF is an independent project, **not affiliated with or endorsed by the
Meshtastic project**. It is not Meshtastic firmware and does not claim to be —
it presents a compatibility baseline version (`2.8.0` / `VANILLA` by default)
because the protocol expects one.

Software demodulation on a general-purpose SDR front end is roughly 20 dB less
sensitive than a real SX1262, and HackRF transmit is about 10 dBm of unfiltered
wideband output. Both of those are why [[SX1262 USB Sticks]] exists.

Licensed under [GPL-3.0-or-later](https://github.com/Ixitxachitl/MeshRF/blob/main/LICENSE).
