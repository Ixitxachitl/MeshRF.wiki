# FAQ

## Is this Meshtastic?

No. MeshRF is an **independent project, not affiliated with or endorsed by the
Meshtastic project**. It speaks the Meshtastic protocol and interoperates with
real nodes, but it is not firmware and does not claim to be.

It reports a self-declared firmware version — `2.8.0` / `VANILLA` by default —
because the protocol expects one. That is a compatibility baseline, not a claim.

## Do I need a LoRa radio?

No, and that's the point. With an SDR — a HackRF One or an RTL-SDR — MeshRF does
LoRa demodulation and modulation **in software on the host CPU**. No modem chip
is involved.

You *can* use a CH341+SX1262 USB stick, for either direction or both, and for
transmit you probably should. See [[Radio Hardware]].

## What's the cheapest way to try it?

An RTL-SDR dongle that covers your region's band, and an antenna cut for it.
That gets you a full receiver — decode, decrypt, nodes, map, telemetry, MQTT,
the lot — with no transmit.

## Why does it hear fewer nodes than my real node?

Software demod off a general-purpose SDR front end is roughly **20 dB less
sensitive** than a real SX1262. You'll hear the nodes a hardware node hears
comfortably and miss the marginal ones at the edge.

No setting fixes it — it's the front end, not the software. Receiving on an
[[SX1262 USB Sticks|SX1262 stick]] does fix it, at the cost of the spectrum and
waterfall.

## Can I transmit with an RTL-SDR?

No. RTL-SDR is receive-only hardware. To transmit you need a HackRF One or an
SX1262 stick.

## Why is HackRF transmit discouraged?

It works, but it's ~10 dBm of **unfiltered, wideband** output, and the HackRF is
one device doing one thing at a time — so **receive pauses for every burst** and
you can't hear your own transmission.

An SX1262 stick puts out 22 or 30 dBm through a matched front end on a separate
USB device, so the waterfall stays live throughout. See
[[SX1262 USB Sticks]].

## Why won't my stick transmit until I pick a board?

Because MeshRF genuinely cannot tell which board you have. The MeshStick and the
MeshToad enumerate as the same `1a86:5512` with an identical pin map and no
distinguishing product string.

A wrong guess is silent in the worse direction: a **MeshToad driven as a
MeshStick radiates about 8 dB more than the UI reports**. The reverse is
harmless — power is clamped to the SX1262's own +22 dBm ceiling either way. No
board selection can overdrive the radio; the risk is purely mislabelling.

## Can MeshRF and meshtasticd share one stick?

No. Only one process can own a USB device at a time. Selecting any other RX/TX
device in MeshRF releases it immediately, which is the clean way to hand it
back.

## I have two sticks. How does MeshRF tell them apart?

By **EEPROM serial number** — the only thing that distinguishes them. With more
than one attached, a **Stick** picker appears. With one, it stays hidden.

## Why did the spectrum and waterfall disappear?

You selected an SX1262 stick for **RX**. A hardware modem produces decoded
frames, never IQ, so there is nothing to draw — and the display says so rather
than showing a dead panel. Packet snapshots and IQ capture go with it.

Select an SDR for RX to get them back.

## Does it relay traffic?

Yes, if you turn it on. **Routing** in **My Node → Configure** enables
rebroadcast after a contention delay, following the role and rebroadcast mode set
there. It needs a TX-capable device and is off by default. See
[[Channels and Messaging]].

## Does it do PKC direct messages?

Yes — X25519 key exchange with AES-256-CCM protecting the DM payload, the same as
firmware. It needs the other node's public key, which arrives with its NODEINFO.

Licensed (amateur) mode disables PKC entirely, because encryption is not
permitted on amateur allocations.

## What does Licensed mode actually change?

Real behaviour, not just a label:

- PKC direct messages disabled.
- Rebroadcast forced to local-only.
- Traffic for nodes known to be unlicensed is not relayed.
- **Transmit blocked** on any channel that still has a PSK.
- Your long name is transmitted as the call sign, exactly as firmware stores it.

## Is the MQTT bridge the real one?

It mirrors firmware's MQTT module closely: the same default server, credentials
and root topic, encrypted ServiceEnvelope publishing, self-originated packets
uplinked like received ones, the same SNR-independent gating rules (`ok_to_mqtt`,
default-server port suppression, PKI awareness), optional MapReport publishing,
and optional parallel JSON publish/subscribe.

It is **off by default**, and gated per channel. See [[MQTT Bridge]].

## Can it answer messages automatically?

Yes — YAML automation scripts with triggers, conditions and actions, including
REST API calls, waypoints and reactions. See [[Automation Scripts]].

The safety rails are on by default: the master switch starts off, scripts never
answer your own node or an ignored one, a script's own message can never trigger
another script, and a **global budget of 30 transmissions per hour** applies
across all scripts and cannot be raised from a script file.

## Where are my settings and messages?

One per-user directory: `%APPDATA%\MeshRF\` on Windows,
`~/.config/MeshRF/` on Linux, `~/Library/Application Support/MeshRF/` on macOS.
Settings, the SQLite database and the scripts folder are all in there. See
[[Installation]].

Your **private key** is in `settings.json` — don't paste it into an issue.

## Which platform should I use?

Windows is the most exercised. Linux and macOS builds are produced by CI and
build and run fine, but have had far less time on real radio hardware.

## What licence?

**GPL-3.0-or-later.**

---

Not answered here? [[Troubleshooting]], or
[open an issue](https://github.com/Ixitxachitl/MeshRF/issues).
