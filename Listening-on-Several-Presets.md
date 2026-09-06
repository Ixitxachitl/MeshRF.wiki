# Listening on Several Presets

A Meshtastic preset is not just a speed — it is a different mesh. LongFast
traffic and MediumFast traffic sit on different frequencies and are demodulated
differently, so a node on one is deaf to the other. Real hardware has one modem
and has to choose.

MeshRF does not. An SDR hands it a slice of spectrum wide enough to hold several
of those channels at once, and each one can have a receiver of its own in
software. Switch this on and the station becomes a **full node on every one of
those meshes** — their nodes in the node list, their messages in tabs, their
packets acknowledged and relayed — rather than a monitor watching them go past.

Off by default, and off it changes nothing: the receiver runs exactly the
single-channel path it always did.

---

## Turning it on

**Presets…**, next to the frequency box, opens the window. Tick
**Listen for every preset that fits the capture**.

There is nothing to configure after that. The window lists every preset your
region supports, where its channel is, and either that it is being listened for
or what is stopping it.

| Status | Means |
| --- | --- |
| **primary** | Your own toolbar setting. It is always listened for. |
| **listening** | Inside the capture, being demodulated. |
| **out of range — fits at 10 MS/s** | Too far from the centre at this sample rate, and the rate that would reach it. |
| **not listened for** | You unticked it. |
| **US has no room for it** | The preset's bandwidth does not fit the region's band. |

Untick anything you would rather not carry — a preset nobody near you runs is
CPU spent on noise.

## What the sample rate decides

Everything. The sample rate is how much spectrum the capture covers, and that is
what decides which presets are reachable at all.

A HackRF makes this less obvious than it sounds, because it runs its analogue
baseband filter **below** the rate you selected:

| Sample rate | Usable width |
| --- | --- |
| 2.4 MS/s | 1.75 MHz |
| 4 MS/s | 3.5 MHz |
| 8 MS/s | 7 MHz |
| 10 MS/s | 9 MHz |
| 16 MS/s | 15 MHz |

So at 2.4 MS/s you get roughly ±0.79 MHz around the centre, not ±1.2. The window
does this arithmetic for you and shows the result on the **Receive path** line.

Higher rates cost CPU in two places: the capture itself, and a demodulator chain
per channel. Watch for `RX overrun` or `demodulator overrun` in the log — those
say the machine is not keeping up, and the answer is a lower rate or fewer
presets.

> The RX rate picker tops out at 16 MS/s. The native core will not run a HackRF
> faster than that, so offering 20 would have promised a capture you would not
> actually get.

## Where the capture sits

The capture does **not** have to be centred on your primary.

Take the common case: a MediumFast primary on 913.125 MHz, with the
neighbourhood on LongFast at 906.875. Centred on the primary, holding both needs
±6.25 MHz — 16 MS/s. Slid down to sit between them, 10 MS/s is enough.

**Auto** does exactly that: it puts the window where it takes in the most
presets, subject to your own channel staying inside it. Untick Auto to set the
offset in kHz by hand — negative for below the primary. Either way the primary
is always in the capture, because that is the channel that transmits.

## Which channels are listened for

**Presets on their default slots.** That is where a node lands when its primary
channel has never been renamed, so it is where an unconfigured mesh on that
preset actually is.

A mesh sitting on a *renamed* slot is reachable only as your primary, by setting
the toolbar to it. Listening for every preset on every slot would mean hundreds
of receivers rather than a handful, which needs a different kind of DSP than
this.

Presets whose default slots happen to coincide share one receiver chain, so they
cost almost nothing extra.

## What the primary keeps

Some things belong to one mesh even when you are on several.

| | |
| --- | --- |
| **Auto reports** — node info, position, telemetry, status | Primary only |
| **Automation scripts** | Primary only |
| **MQTT** — uplink and downlink | Primary only |
| **Spectrum, waterfall, packet snapshot** | The whole capture, and the primary's channel |
| **Channel utilisation** | The primary's channel |

The reasoning is the same each time: a broadcast schedule, an automated reply and
a broker gateway are all statements about *this* station on *its* mesh. Traffic
from a preset you are merely also listening to is not this gateway's to publish,
and a script written to answer your neighbours should not start answering a
different mesh.

Everything else follows the packet:

- An **acknowledgement** goes back on the listener that heard the packet.
- A **relay** stays on the mesh it came from.
- An **introduction** — your node info, sent when you hear a stranger — goes out
  where you heard them.
- A **message to a node** goes out on the settings that node was last heard on.

## Knowing where a node was heard

The node list gains a **Heard on** column: the preset a node was last heard on,
or **Custom** when it was heard on a primary running custom SF/BW/CR. The
**Heard on** filter narrows the list to one mesh.

Log lines and the [[Spectrum and Diagnostics|decoded JSON feed]] carry it too, so
a packet in the log says which mesh it came off.

## Channels, per preset

A channel is a name and a key **on a particular mesh**. The same name on two
meshes is two different channels, so each listener gets a channel list of its
own, seeded with that preset's default channel the first time it is listened on.

- Decrypt tries the arriving listener's list, and only that list.
- A message sent from a tab goes out on the preset that owns it.
- Tabs for a secondary preset's channels are marked with it — `LongFast ★ ·
  LongFast`.
- Your existing channels stay where they were, in the primary's list.
- A channel's **Settings** says which list it is in, and hides the MQTT boxes off
  the primary's list, where they would promise something that never happens.

Add a private channel while looking at a LongFast tab and it joins the LongFast
list. See [[Channels and Messaging]].

## On the waterfall

Every channel being demodulated is marked: bars at its edges, a faint wash
between them, and its name at the top. The primary is drawn in a different
colour from the rest, and a label that would overprint its neighbour is left off
while its bars stay.

This is worth having even with one listener, because it answers a question the
waterfall alone never did: which of those signals is the demodulator actually
looking at.

## Limits

- **SDR only.** An SX1262 is a hardware modem and receives one channel at a
  time, so the feature is unavailable while one is the receiver. See
  [[SX1262 USB Sticks]].
- **Default slots only**, as above.
- **Adjacent channels are not magically separated.** A channel filter passes
  roughly twice its own bandwidth, so a strong neighbour one slot away is
  audible to a receiver, exactly as it is on real hardware.
- **CPU is the real ceiling.** Each channel costs a resample and a demodulator.

## See also

- [[Radio Hardware]] — sample rates, regions, presets and slots
- [[Channels and Messaging]] — channel lists, keys and tabs
- [[Nodes and Telemetry]] — the node list and its filters
- [[MQTT Bridge]] — why the broker only sees the primary
- [[Spectrum and Diagnostics]] — the waterfall and the packet feed
