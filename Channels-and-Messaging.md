# Channels and Messaging

MeshRF speaks the Meshtastic text protocol: channel broadcasts, direct messages,
reply threading and emoji reactions, with delivery state driven by routing
ACK/NACK.

## Channels

Channels are tabs above the message pane.

- `+` adds a secondary channel with a random PSK.
- `−` removes the selected one.
- Secondary channel tabs can be **dragged to reorder**; the primary stays put.
- **Auto-scroll** keeps the newest message in view.

Each tab has **Settings**, **Copy** (messages to clipboard) and **Clear**
(clears this channel's messages — not undoable).

### Channel settings

| Field | Notes |
| --- | --- |
| **Name** | Must match the mesh exactly. The primary's name also feeds the Auto slot calculation — see [[Radio Hardware]]. |
| **Role** | Primary, secondary or **Disabled**. |
| **PSK** | **Default** for the well-known Meshtastic key; **Rnd 16** / **Rnd 32** to generate a private one. |
| **Location sharing** | Whether positions go out on this channel. |
| **Mute ringtone** | Suppress the incoming alert tone for this channel only. |
| **MQTT** | **Uplink** and **Downlink**, per channel. See [[MQTT Bridge]]. Hidden on a preset's own list, which never reaches the broker. |
| **Listened on** | Which list this channel is in — the primary, or a preset being listened for beside it. |

### One list per preset

A channel is a name and a key **on a particular mesh**, so when the receiver is
listening on several presets each one has a channel list of its own, seeded with
that preset's default channel. Decrypt tries the arriving listener's list and
only that list, and a message sent from a tab goes out on the preset that owns
it. Tabs on a secondary preset's list are marked with it — `LongFast ★ ·
LongFast` — and `+` adds to whichever list you are looking at.

With the feature off there is one list, exactly as before. See
[[Listening on Several Presets]].

A channel's name and PSK have to match the rest of the mesh or nothing decodes.
If a frame arrives and fails to decrypt, the PHY settings are right and the key
is wrong — see [[First Run]].

### Keys, the way firmware does them

The key rules are firmware's, not a simplification of them. This matters because
a channel configured any of these ways is on the air and perfectly readable by
real nodes, so a monitor that refused them would simply be deaf to traffic that
is really there.

- **A secondary with no key of its own borrows the primary's.** The borrowed key
  feeds the channel *hash* too, so such a channel is not merely undecodable
  without this — it cannot be matched to an incoming packet at all.
- **A short PSK is zero-padded** up to the next AES key size, rather than being
  refused.
- **An empty PSK means plaintext.** Encrypting with a zero-length key is a no-op
  in firmware, so those frames carry the message in the clear and MeshRF reads
  them as such.
- **One-byte shorthands work outside the documented 0–10 range.** A one-byte
  value expands to the published default key with its last byte bumped, which
  looks like a private channel and is not one — the PSK box says so.
- **A bare 32- or 64-character hex key is read as hex**, not as the base64 it
  also happens to be well-formed as.
- **Keys longer than 32 bytes are refused**, because no node can carry one.

### Disabled channels

The **Disabled** role is real, and matches firmware: a disabled channel reports
no key and no hash. Nothing decodes on it, nothing sends on it, it drops out of
the channel picker and out of channel-by-name lookups (including a script's
`channel:`), its tab reads `(off)`, and its settings show
`disabled — matches no traffic` where the hash byte would be.

## Direct messages

DM conversations open as their own tabs, and they persist across restarts.
Like secondary channels, DM tabs can be dragged to reorder, and each has a
close button.

Per-conversation controls: **Clear** (clears the view), **Mute Ringtone** (for
that node only), **Location** (that node's recorded location history) and
**Telemetry** (that node's recorded telemetry history).

### PKC

MeshRF supports Meshtastic's public-key direct messages: **X25519** key
exchange with **AES-256-CCM** protecting the DM payload.

A node's key status shows in the Nodes table as a 🔑 marker:

- **green dot** — the node ID is derived from the key, the way firmware derives
  it. This is the strong case.
- **red dot** — key mismatch; this node's key changed since MeshRF learned it.

A 🛡 marker means a valid **XEdDSA** signature was confirmed from that node.

PKC needs the other node's public key on file, which arrives with its NODEINFO.
Until then a DM falls back to the channel path.

Under **Licensed** operation, PKC direct messages are disabled outright —
encryption isn't permitted on amateur allocations. See [[First Run]].

## Composing

The compose box sits under the message list, with a 😀 button for the emoji
picker and **Send**.

The **emoji picker** is built from the colour emoji font's actual glyph
coverage, so it offers every emoji your system can draw and nothing it can't —
no boxes.

### Replies

A message can be threaded under the one it answers. Replies show their parent,
so a conversation on a busy channel stays followable.

### Reactions

Emoji tapbacks attach to individual messages. Hovering a reaction shows who
reacted. A reaction landing on one of your own messages can trigger an
automation script — see [[Script Reference]].

## Delivery state

Messages you send carry a mark that updates as routing information arrives:

| Mark | Meaning |
| --- | --- |
| (none) | Sent, nothing heard back yet. |
| ✓ | Delivered to the mesh — a relayer acknowledged it. |
| ✓ | Delivered — the destination acknowledged it. |
| ✗ | Failed — a NACK came back. |

The two ✓ states are distinguished by colour rather than by glyph. An implicit
ack names **the relayer**, not you, so the mark tells you the truth about who
confirmed it.

## Notifications

RTTTL ringtones, in the same format Meshtastic firmware uses. The
**Notifications** button, beside the other settings buttons on the My Node bar,
opens them.

| Tune | |
| --- | --- |
| **Message tone** | A direct message, or unmuted channel traffic. Defaults to the stock Meshtastic ringtone. |
| **Geofence tone** | A node entering or leaving a waypoint's geofence. Defaults to a short chime, `chirp:d=32,o=5,b=160:c,e,g`, so a crossing reads differently from someone talking to you. |
| **Alert bell tone** | A message carrying Meshtastic's alert bell — the sender saying this one matters. Defaults to a struck-bell pattern, `bell:d=16,o=7,b=180:c,p,c,4p,c,p,c`. |

Each tune has its own **duration**: Off, play once, or 5/10/30 seconds. They are
separate settings on purpose — silencing geofence crossings has to leave
messages audible. Setting the **message tone** to Off also silences a script's
`ring:` action, which follows it.

**Volume** is shared by all three: how loud alerts are is one decision, how long
each kind goes on for is three.

Each tune has a **Test** button, and **Restore defaults** puts all three back
without touching the durations or the volume.

Mute per channel (channel Settings) or per conversation (**Mute Ringtone** in
the DM tab); both also suppress geofence chimes for that channel or node.

### Alert bells

Meshtastic marks an urgent message with `ASCII_BELL` (0x07) in the message text
itself, not with a flag on the packet. Firmware's external notification module
scans for it and sounds the buzzer or vibrates for that message alone, when its
`alert_bell` options are on.

The 🔔 button beside the compose box adds one. It inserts the bell **emoji**
into what you are typing, and the control character is added when the message is
sent — the character is non-printing, so carrying it in the text box would show
you a placeholder box beside your bell. The rule is the visible one: **a bell
shown is a bell sent**. That also means a 🔔 typed from the emoji picker becomes
an alert, so use a different glyph if you want a decorative bell.

An incoming alert is marked with 🔔 in the message's header line, and the
control character is stripped before the text is drawn. The marker matters most
for messages from other clients, which send the character alone — with nothing
visible in the body, an alert would otherwise be indistinguishable from any
other message.

## Control and management packets

The **My Node** row broadcasts one-shot payloads on the primary channel:

| Button | Sends |
| --- | --- |
| **Node info** | Your NODEINFO — names, hardware, public key. |
| **Position** | Your POSITION payload. |
| **Device metrics** | Battery, voltage, channel utilization, TX airtime and uptime — see [[Nodes and Telemetry]] for where those numbers come from. |
| **Env telemetry** | Fetches weather for your home location, then broadcasts environment metrics. |
| **AQ telemetry** | Fetches PM2.5/PM10 from the Open-Meteo air quality API, then broadcasts air-quality metrics. |
| **Status** | Your NODE_STATUS_APP text. |

Each of these can also be automated on an interval from **My Node →
Configure** — see [[First Run]].

**Traceroute** and **request position** / **request node info** exchanges are
available from the Nodes table, and as script actions.

## Relay routing

With **Routing** enabled in the identity window, MeshRF rebroadcasts other
nodes' traffic after a contention delay, following the **role** and
**rebroadcast mode** set there. It needs a TX-capable device, and stays off
entirely while the Routing box is unchecked.

**Ignore MQTT** stops the relay rebroadcasting anything that arrived via MQTT
downlink, or anything from a node marked heard-via-MQTT — mirroring firmware's
`ignore_mqtt`. It is **off** by default, because relaying downlinked traffic
onto RF is precisely what makes a downlink gateway a gateway.

---

Next: [[Nodes and Telemetry]] · [[Map and Waypoints]]
