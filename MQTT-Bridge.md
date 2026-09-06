# MQTT Bridge

MeshRF gateways mesh traffic to and from an MQTT broker, mirroring Meshtastic
firmware's MQTT module. The defaults match firmware exactly, so pointing it at
the public broker requires no configuration beyond turning it on.

**It is off by default.** Open it with the **MQTT** button in the My Node row.

## Settings

| Field | Default |
| --- | --- |
| **Enabled** | off |
| **Server** | `mqtt.meshtastic.org` |
| **Username** | `meshdev` |
| **Password** | `large4cats` |
| **Root topic** | `msh` |

**Status** shows the live connection state.

### Options

- **Publish/accept channel-encrypted packets (not decrypted contents)** — on by
  default, matching firmware. With it on, MeshRF publishes the
  channel-encrypted ServiceEnvelope; with it off, the plaintext-decoded wire
  form goes out instead.
- **Connect over TLS**
- **Also publish human-readable JSON** — firmware's `json_enabled`. See below.

### Map reporting

- **Publish periodic map reports** — with an **Interval** and a **Precision**.

A map report carries your node's name, role, hardware, firmware version, region
and preset, and a **fuzzed** location at the precision you choose, published to
the broker's map topic. This is firmware's map-reporting feature, and the
precision control is there because appearing on a public map is a choice about
how precisely you want to appear on it.

The firmware version reported here is the one from **My Node → Configure**,
defaulting to `2.8.0` / `VANILLA`.

## Per-channel uplink and downlink

The bridge is enabled globally but gated per channel. Each channel's **Settings**
has **Uplink** and **Downlink** checkboxes — see [[Channels and Messaging]].

- **Uplink** — packets on this channel are published to the broker.
- **Downlink** — packets from the broker on this channel are injected into the
  mesh.

Nothing is bridged for a channel with neither box ticked, however the global
switch is set.

## Gating rules

MeshRF applies the same rules firmware does, independent of SNR:

- **`ok_to_mqtt`** — a node's own preference about whether gateways may uplink
  its packets is respected. Your own setting is in **My Node → Configure**
  (*OK to MQTT*).
- **Default-server port suppression** — certain ports aren't published to the
  default public broker.
- **PKI awareness** — encrypted direct messages are handled according to their
  key status rather than blindly forwarded.

Self-originated packets are uplinked the same as received ones. A gateway that
hid its own traffic would be a confusing gateway.

**The bridge is the primary's alone.** When the receiver is listening on several
presets, packets heard on the others are not uplinked, and downlinked packets go
out on the primary. A gateway speaks for one mesh; traffic from a preset you are
merely also listening to is not this one's to publish. See
[[Listening on Several Presets]].

## JSON publish and subscribe

With **Also publish human-readable JSON** on, MeshRF publishes a readable
per-port JSON document alongside every uplink — the same parallel feed firmware's
`json_enabled` produces.

It also enables remote commands on the downlink side. On a channel named
**`mqtt`**, MeshRF accepts:

- **`sendtext`** — broadcast a text message.
- **`sendposition`** — broadcast a position.

That is a remote transmit path into your radio. It is off unless you turn JSON
on *and* have a channel named `mqtt` with downlink enabled, but be deliberate
about that combination — particularly on a public broker.

## Nodes heard via MQTT

A node last heard through the broker rather than over the air is marked 🌉 in the
Nodes table, and can be filtered on. See [[Nodes and Telemetry]].

**Ignore MQTT** in **My Node → Configure** stops the relay rebroadcasting
anything that arrived via downlink, or anything from a node marked
heard-via-MQTT — firmware's `ignore_mqtt`. It's **off** by default, because
relaying downlinked traffic onto RF is what makes a downlink gateway a gateway.
Turn it on if you want to bridge in one direction only.

## Credentials at rest

The broker password is protected at rest, alongside script credentials. It is
stored in the same per-user directory as the rest of your settings — see
[[Installation]].

---

Related: [[Channels and Messaging]] · [[Nodes and Telemetry]]
