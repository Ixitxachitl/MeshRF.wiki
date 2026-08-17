# Troubleshooting

Work top to bottom — the questions are ordered so each one narrows what's left.

The **log** pane at the bottom of the main window is the primary tool here.
**Copy** puts it on the clipboard for an issue report. See
[[Spectrum and Diagnostics]].

---

## The device won't open

**Windows, SDR.** The dongle needs a WinUSB binding, normally via
[Zadig](https://zadig.akeo.ie/). If SDR#, SDR++ or GQRX can open it, the binding
is fine and the problem is elsewhere.

**Windows, SX1262 stick.** Install the WCH
[CH341PAR](https://www.wch-ic.com/downloads/CH341PAR_EXE.html) package — *not*
Zadig. If you previously WinUSB-bound the stick with Zadig for something else,
that binding is what needs undoing.

**Linux, SDR.** Missing udev rules. Install your distribution's `hackrf` /
`rtl-sdr` packages, which ship them, then log out and back in.

**Linux, SX1262 stick.** The `ch341` kernel module claims the device as a serial
port first. Blacklist or detach it, and give the device udev permissions.

**Anything, either.** Another process already owns it. Only one process can hold a
device at a time, so MeshRF and a local `meshtasticd` — or MeshRF and SDR# —
cannot share one. Selecting any other RX/TX device in MeshRF releases it
immediately.

## The waterfall is running but nothing decodes

This is the common case, and it is almost always frequency or PHY settings.

1. **Region, preset and slot.** All three together decide the frequency. If your
   mesh is on a default channel name, MeshRF derives the same default slot
   firmware does — but a custom primary channel name changes the slot.
2. **Preset.** Spreading factor, bandwidth and coding rate auto-fill from it. If
   you overrode any of them by hand, a mismatch is completely silent: the burst
   shows in the waterfall and nothing comes out.
3. **Antenna.** A whip cut for 433 MHz hears very little at 915 MHz.
4. **Gain.** Too little and the signal is under the noise; too much and the front
   end is compressed. On RTL-SDR, try **AGC** first, then adjust manually.
5. **Patience.** A quiet mesh can be minutes between packets.

If you can *see* a chirp — a diagonal sweep in the waterfall — but get no
decode, the frequency is right and the PHY settings are wrong.

## Frames arrive but the text is unreadable

The PHY is correct and the **PSK is wrong**. Real progress.

Open the channel's **Settings**:

- The channel **name** must match the mesh exactly, character for character.
- **PSK** — press **Default** if the mesh is using the well-known Meshtastic
  default key.

See [[Channels and Messaging]].

## I hear far fewer nodes than my hardware node does

Expected. Software demodulation off a general-purpose SDR front end is roughly
**20 dB less sensitive** than a real SX1262. You will hear the nodes a hardware
node hears comfortably and miss the marginal ones.

No setting fixes this — it's the front end. Receiving on an
[[SX1262 USB Sticks|SX1262 stick]] does.

## Transmit is greyed out or does nothing

In rough order of likelihood:

- **No receiver is running.** Transmit is gated on an active receiver.
- **The TX device can't reach the selected region's band.** Transmit is gated on
  that too.
- **No SX1262 board selected.** The board picker starts empty and nothing will
  transmit until you choose. This is deliberate — see
  [[SX1262 USB Sticks]].
- **A band change needs confirming.** Changing to a band that doesn't overlap the
  last one requires clicking the warning, because a stick's PA is built for one
  band and nothing in the hardware reports which.
- **Licensed mode is on and the channel has a PSK.** Licensed operation blocks
  transmit on any channel that still has a key. See [[First Run]].

## Transmits fail intermittently on a MeshToad

**Power.** Above 22 dBm a MeshToad can draw ~900 mA, more than a USB 2.0 port is
obliged to supply. Brownouts show up as failed transmits rather than as anything
obviously power-related. A powered hub is the fix.

## The power the UI reports doesn't match reality

You have the wrong board selected. A **MeshToad driven as a MeshStick radiates
about 8 dB more than the UI reports** — the external PA adds roughly 8 dB, and
the board choice is what tells MeshRF to account for it.

The reverse is harmless: a MeshStick set to MeshToad is clamped to the SX1262's
own +22 dBm ceiling. No board selection can overdrive the radio; the risk is
purely mislabelling.

## The spectrum and waterfall are gone

You have an SX1262 stick selected for **RX**. A hardware modem produces decoded
frames, never IQ, so the spectrum, waterfall, packet snapshot and IQ capture have
nothing to work from. The display says so.

Select an SDR for RX to get them back. The recommended setup — SDR receive,
stick transmit — keeps all of it.

## Two sticks and MeshRF is using the wrong one

With more than one attached, a **Stick** picker appears offering each one's
EEPROM serial number. That's the only thing that distinguishes them: they share
`1a86:5512` and report no product string.

## Scripts never fire

In order:

1. **Run scripts** is the master switch and it is **off by default**.
2. The individual script's **enable** toggle.
3. **Dry run** is on — the script *is* firing, it just isn't transmitting. Check
   the log for `scripts:` lines.
4. Cooldown or hourly cap. Saving or re-enabling a script clears every cooldown.
5. The global budget: **30 transmissions/hour across all scripts**.
6. Scripts never answer **your own node** or an **ignored** node, and a message a
   script sent can never trigger another script.
7. On a **scheduled** trigger, conditions asking about a sender (`scope`, `from`,
   `snr_above`, `hops_below`, `favorite`, `has_key`) never hold, and
   `reply:`/`react:` are skipped — a timer event has no sender.
8. An `every:` trigger fires one interval *after* scripts load, never the instant
   they do.

## A script's HTTP call isn't working

Turn on **Dry run** — it still performs `GET`, so you see the real answer.

Then delete the `json:` block and trigger it again: the log prints the whole
response as `{http.body}`, and you can read the field names off it.

A failed fetch skips the rest of the script by design, rather than broadcasting a
half-formed sentence. The reason is logged.

See [[Automation Scripts]].

## A greeting script says the node's ID instead of its name

A `new_node:` first sighting arrives **before** the node's NODEINFO does. Put a
`delay: 30s` in front of the reply that uses `{from.long}`.

## A feed sync is rebroadcasting everything on every poll

Your `watch:` list contains a field that changes constantly — a `last_updated`
timestamp is the classic. Reduce it to the fields whose change is actually worth
telling the mesh about. See [[Feed Syncs]].

## The map has no tiles

Basemap tiles come from the provider you selected, over the network. Nodes and
waypoints are local and render without it, so an empty grey map with pins on it
means the tiles specifically aren't reaching you.

## macOS won't launch it

The release archive is unsigned. Right-click the app and choose *Open*, or:

```bash
xattr -dr com.apple.quarantine /path/to/MeshRF
```

## Starting over

Everything MeshRF stores is in one per-user directory — see [[Installation]].
Deleting it resets the app completely, including your node identity and private
key. Move it aside rather than deleting if you might want it back.

---

## Filing an issue

[github.com/Ixitxachitl/MeshRF/issues](https://github.com/Ixitxachitl/MeshRF/issues)

Useful to include:

- MeshRF version and platform.
- Which RX and TX devices are selected.
- Region, preset and slot.
- The relevant **log** output (**Copy** button).
- For a protocol problem, a **Raw JSON** export of the packet — see
  [[Spectrum and Diagnostics]].

**Don't paste `settings.json`.** It contains your private key and any stored
credentials.
