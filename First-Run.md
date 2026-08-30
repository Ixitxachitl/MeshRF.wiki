# First Run

The goal of this page is one decoded packet. Everything else in MeshRF is easier
to reason about once you have seen a frame come out of the air.

## 1. Pick the receiver

Top toolbar, left: the **RX** device picker. Choose HackRF or RTL-SDR — the
sample-rate list next to it narrows to the rates that receiver actually
supports.

Leave the TX picker alone for now. Receiving first is deliberate: transmit is
gated on a receiver being active anyway, and a transmit attempt into a
misconfigured setup is antisocial.

## 2. Pick the region, preset and channel slot

These three settings decide the frequency, and if any is wrong you will hear
nothing at all.

- **Region** — your regulatory domain. `US`, `EU_868`, `EU_433`, `ANZ`, `JP`,
  `CN`, `KR`, `TW`, `IN`, `TH`, `RU`, `NZ_865`, `UA_433`, `UA_868`, `MY_433`,
  `MY_919`, `SG_923`, `ANZ_433`, `LORA_24`.
- **Preset** — the modem configuration the mesh is using: `ShortTurbo`,
  `ShortFast`, `ShortSlow`, `MediumTurbo`, `MediumFast`, `MediumSlow`,
  `LongTurbo`, `LongFast`, `LongMod`, `LongSlow`, `LiteFast`, `LiteSlow`,
  `NarrowFast`, `NarrowSlow`, `TinyFast`, `TinySlow`.
- **Slot** — which channel within the region's band. MeshRF derives the default
  slot from the primary channel name the same way firmware does, so if your mesh
  is on a default channel name you can leave it.

Spreading factor, bandwidth and coding rate auto-fill from the preset. They are
editable if you need to override one, but a mismatch here is silent — the
waterfall still shows the burst and nothing decodes.

**If you don't know what your mesh uses**, `LongFast` on the default slot is the
Meshtastic out-of-the-box configuration and the best first guess.

## 3. Start receiving

Press the RX toggle. The spectrum and waterfall come alive.

Gain, per backend:

- **HackRF** — `LNA` (RF stage, 0–40 dB in steps of 8), `VGA` (baseband,
  0–62 dB in steps of 2), and an `AMP (+14 dB)` front-end amplifier.
- **RTL-SDR** — a manual tuner `Gain` slider (0–49 dB), an `AGC` toggle that
  overrides it, and `Bias-T` to feed 5 V up the coax to an active antenna or
  external LNA.

Turn `DC block` on if there is a hard spike at the exact centre of the
waterfall — that is LO leakage, and the IIR high-pass removes it.

Then wait. A quiet mesh can be minutes between packets. Watch for a chirp — LoRa
looks like a diagonal sweep, distinctive once you have seen one — and check the
log pane at the bottom.

## 4. Set up the primary channel

A decode is not a *readable* decode until the PSK matches. Right-click the
primary channel tab, or use its **Settings** button:

- **Name** — must match the mesh exactly. It also feeds the default slot
  calculation.
- **Role** — primary or secondary.
- **PSK** — **Default** is the well-known Meshtastic default key, which is what
  an unconfigured mesh uses. `Rnd 16` / `Rnd 32` generate a private key for a
  channel of your own.
- **Location sharing**, **Mute ringtone**, and MQTT **Uplink** / **Downlink**
  per channel.

`+` and `−` above the tab strip add and remove secondary channels; a new one
gets a random PSK. Secondary channel tabs and DM tabs can be dragged to
reorder.

Getting a frame that decodes but shows as gibberish or fails to decrypt means
the PHY is right and the key is wrong — which is real progress.

## 5. Configure your own node

**My Node → Configure** opens the identity window. Nothing below is required to
receive, but all of it matters before you transmit.

- **Node ID** — read-only. It is derived from your public key exactly as
  Meshtastic derives it, so the identity chain runs private key → public key →
  node ID with each step a pure function of the one before. **Generate** on the
  key row is how you change it; doing so gives you a different identity on the
  mesh. The MAC address follows the ID (`02:00` + the last four bytes).

  This is the state the Nodes table calls the strong case: a node whose number
  hashes back to its own key. It used to be typeable, which made the mismatch —
  the red dot beside 🔑 — something you could put yourself into. If you are
  upgrading and your stored number did not match your key, MeshRF adopts the
  derived one on the next start and says so in the log; nodes that knew the old
  number will see a new node.
- **Long name** / **Short name** — as they appear to everyone else.
- **Role** — with the rebroadcast defaults that role implies.
- **Public / private key** — X25519. **Generate** makes a fresh pair. The public
  key is derived and read-only; the private key is hidden until you press
  **Show**, and never leaves the machine.
- **Hardware** — the model to report.
- **Firmware** — the self-reported version and edition, defaulting to `2.8.0` /
  `VANILLA`. MeshRF isn't real firmware; this is the compatibility baseline it
  presents.
- **Hop limit** — 0–7, the same range the official apps offer; Meshtastic's
  default is 3. At 0 nothing this node sends is ever repeated, so it reaches
  direct neighbours only. A reply to a directed request is sized from that
  request instead — the hops it actually took, plus a small margin — so a
  neighbour's question does not cost the whole mesh a reply. A script can set
  its own per message; see [[Script Reference]].
- **Location source** — a fixed manual home location (latitude, longitude,
  optional altitude), or an auto-detected USB serial GPS with optional COM-port
  and baud overrides. You can also set home by picking a point on the map.
- **Routing** — enable relay routing, with a rebroadcast mode. Needs a
  TX-capable device.
- **Licensed** — amateur-radio operation. See the warning below.
- **Auto-report intervals** — node info, position, device metrics, environment
  and air-quality telemetry, and status text, each independently enabled with
  its own interval.

### Licensed mode

Encryption is not permitted on amateur allocations, so ticking **Licensed**
changes real behaviour rather than just labelling you:

- PKC direct messages are disabled.
- Rebroadcast is forced to local-only.
- Traffic for nodes known to be unlicensed is not relayed.
- Transmit is **blocked** on any channel that still has a PSK.
- Your long name is transmitted as the call sign, exactly as firmware stores it.

## 6. Transmit

Set up the TX device only when the receive side is working and the channel
decodes.

- **HackRF** — a TX VGA `Gain` slider (0–47 dB) and an `AMP (+14 dB)` toggle.
  Around 10 dBm of unfiltered wideband output; RX pauses during a burst.
- **SX1262 stick** — a much better transmitter, and RX never pauses. **You must
  pick your board before it will transmit**; read [[SX1262 USB Sticks]] first,
  because the reason for that gate is a real one.

Transmit is gated on the region's band and an active receiver. If the TX
controls look inert, that is usually why.

## Sanity check

The fastest end-to-end proof that everything is armed:

1. **My Node → Node info** — broadcasts your NODEINFO on the primary channel.
2. Watch the log for the transmission, and the waterfall for your own burst.
3. If another node is in range, you should appear in its node list.

The same row also has **Position**, **Device metrics**, **Env telemetry**,
**AQ telemetry** and **Status** buttons for one-shot broadcasts.

---

Next: [[Channels and Messaging]], or [[Troubleshooting]] if nothing decoded.
