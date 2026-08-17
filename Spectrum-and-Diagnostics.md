# Spectrum and Diagnostics

The part of MeshRF that a hardware node cannot do: seeing the signal.

Everything on this page needs an **SDR receiver**. A hardware modem produces
decoded frames and never IQ, so with a stick on RX these panels have nothing to
show and the display says so rather than sitting empty. See
[[SX1262 USB Sticks]].

## Spectrum and waterfall

Live spectrum across the receiver's bandwidth, with a scrolling waterfall
beneath it.

![Spectrum and waterfall](shot-waterfall.png)

Above: an RTL-SDR at 2.4 MS/s, tuned to 913.125 MHz. The trace along the top is
the live spectrum; the frequency axis runs beneath it; the waterfall scrolls
downwards under that. The short bright marks are individual transmissions — the
green ones clustered near the tuned centre are mesh traffic, the fainter ones
elsewhere are other users of the band.

The radio and display controls sit in the toolbar above the panel:

![Radio and waterfall toolbar](shot-toolbar.png)

Reading left to right: the RX backend and sample rate, the TX device, then
region, preset and the derived modem parameters (SF, bandwidth, coding rate,
slot, centre frequency). The second row carries receive gain and the transmit
board and power. The third row is the display itself — units, colormap, **Auto
levels** with its floor and ceiling, waterfall **Speed**, and **DC block**.

| Control | |
| --- | --- |
| **Auto levels** | Track the 5th/99th percentile of recent frames, so the colour scale follows the actual noise floor instead of needing manual adjustment. |
| **Rows/s** | Waterfall scroll speed — time resolution. Caps out at the receiver's native frame rate, which is sample rate ÷ 1024. |
| **DC block** | An IIR high-pass that removes the LO leakage spike at the tuned centre frequency. |

Turn **DC block** on when there's a hard vertical line at the exact centre of
the waterfall. That spike is your own receiver, not the band.

Raising **Rows/s** beyond the native frame rate does nothing — the cap is real,
not a soft limit, because there is no more data to draw.

### Reading it

LoRa is a chirp: on the waterfall it looks like a diagonal sweep, and once you
have seen one you will always recognise it. A burst that appears in the waterfall
but produces no decode means the PHY settings are wrong — spreading factor,
bandwidth, coding rate or frequency. A burst that decodes but won't decrypt means
the PHY is right and the PSK is wrong.

That distinction is the single most useful thing the waterfall buys you, and it
is not available on a hardware node at all.

## Packet-linked snapshots

A decoded packet can be linked back to the IQ that produced it, so you can look
at the spectrogram of that specific burst — useful for a marginal decode, an
interfering signal, or working out why a particular node is unreliable.

IQ capture is available on the same basis.

## The log

The log pane at the bottom of the main window carries everything MeshRF is
doing: device open and close, receive and transmit events, decode results,
routing, MQTT connection state, and every automation script firing (prefixed
`scripts:`).

- **Auto-scroll** keeps the newest line in view.
- **Copy** puts the log on the clipboard.
- **Clear** empties it.

The log is the first place to look for anything on [[Troubleshooting]], and the
main output of an automation **Dry run** — see [[Automation Scripts]].

## Raw JSON feed

**Raw JSON** opens a window showing **every decoded packet as JSON**, with
export.

This is the analysis and replay surface: the full decoded structure of each
packet, including the fields the UI doesn't have a panel for. If you are
investigating protocol behaviour, comparing MeshRF against firmware, or filing
an issue about a packet MeshRF mishandled, this is what to capture.

## Airtime

Channel utilization and TX airtime for your own node are surfaced in the UI.
Check them before enabling automation, and again afterwards: the whole point of
the script engine's hourly budget is that airtime is shared with everyone in
range. See [[Automation Scripts]].

---

Related: [[Radio Hardware]] · [[Troubleshooting]]
