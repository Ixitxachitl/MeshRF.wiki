# Radio Hardware

MeshRF supports two entirely different kinds of radio, and understanding the
difference is most of understanding the app.

An **SDR** hands MeshRF raw IQ samples. Everything above that — filtering,
demodulation, dechirping, FEC, framing — happens in software on your CPU. That
is what makes the spectrum, waterfall, per-packet spectrogram and IQ capture
possible, because MeshRF is holding the actual signal.

An **SX1262 USB stick** is a real LoRa modem. It hands MeshRF finished frames.
Everything the SDR path computes, the chip did in hardware, so there is no IQ to
look at — but the sensitivity is about 20 dB better, the RSSI and SNR are the
radio's own measurements rather than estimates, and the CPU is idle.

RX and TX are picked independently, so you can mix them.

## Which combination

| RX | TX | What you get |
| --- | --- | --- |
| SDR | SX1262 stick | **The intended setup.** Full spectrum and IQ tooling, 22–30 dBm through a matched front end, and RX never pauses for a burst. |
| SDR | HackRF | All the visualisation, weak transmit (~10 dBm, unfiltered, wideband), RX pauses during each burst. |
| SDR | none | A monitoring receiver. Decodes everything, says nothing. |
| SX1262 stick | SX1262 stick | A complete node with no SDR at all. Half-duplex, like real hardware. No spectrum, waterfall, packet snapshot or IQ capture. |

## Receivers

### HackRF One

Wide tuning range, transmit-capable, and the only backend that can do both
directions in software.

- **LNA** gain — RF stage, 0–40 dB in steps of 8.
- **VGA** gain — baseband, 0–62 dB in steps of 2.
- **AMP (+14 dB)** — front-end RF amplifier.

### RTL-SDR

Receive only, and cheap enough that it is the obvious way to try MeshRF.

- **Gain** — manual tuner gain, 0–49 dB.
- **AGC** — tuner automatic gain control; overrides the manual slider.
- **Bias-T** — 5 V on the antenna port to power an active antenna or external
  LNA.

An RTL-SDR needs to cover your region's band. The common R820T2 dongles reach
into the 868/915 MHz range; the 433 MHz regions are comfortably within reach of
almost anything.

### Sample rate

The **RX rate** picker offers only the rates your selected receiver actually
supports. Higher rates give more visible spectrum and cost more CPU. The
waterfall's maximum scroll speed is the receiver's native frame rate — sample
rate divided by 1024 — so a higher rate also buys finer time resolution.

## Transmitters

### HackRF One

Modulates LoRa in software and plays it out. It works, and it is genuinely
useful for testing, but be clear about what it is: roughly **10 dBm of
unfiltered, wideband output**, and because the HackRF is one device doing one
thing at a time, **receive pauses for the duration of every burst** — you cannot
hear your own transmission or anything else during it.

- **Gain** — TX VGA, 0–47 dB.
- **AMP (+14 dB)** — RF amplifier for transmit.

### SX1262 USB stick

22 or 30 dBm through a matched front end, on a separate USB device, so the
waterfall stays live throughout and the receiver hears the transmission. This is
the recommended transmitter. It has its own page, including the board-selection
gate that stops it transmitting until you choose: [[SX1262 USB Sticks]].

## Antennas

Nothing in software compensates for the wrong antenna. A resonant antenna for
your region's band, as high and as clear as you can get it, does more for decode
rate than any setting in the app. A 20 cm whip cut for 433 MHz will hear very
little at 915 MHz.

If you are transmitting, an antenna is not optional — a HackRF or an SX1262 PA
driven into no load is a way to damage the PA.

## Sensitivity, honestly

Software demodulation off a general-purpose SDR front end is roughly **20 dB
less sensitive** than a real SX1262. In practice that means MeshRF-on-SDR hears
the nodes a hardware node hears comfortably, and misses the marginal ones at the
edge of the mesh.

This is not a bug to be tuned out; it is the front end. It is also exactly why
receiving on a stick is offered, and why the recommended setup keeps the SDR for
looking at the signal and lets a real modem do the hard listening.

## Regions and bands

| Region | Band (MHz) |
| --- | --- |
| `US` | 902.0 – 928.0 |
| `EU_868` | 869.4 – 869.65 |
| `EU_433` | 433.0 – 434.0 |
| `CN` | 470.0 – 510.0 |
| `JP` | 920.8 – 927.8 |
| `ANZ` | 915.0 – 928.0 |
| `ANZ_433` | 433.05 – 434.79 |
| `RU` | 868.7 – 869.2 |
| `KR` | 920.0 – 923.0 |
| `TW` | 920.0 – 925.0 |
| `IN` | 865.0 – 867.0 |
| `NZ_865` | 864.0 – 868.0 |
| `TH` | 920.0 – 925.0 |
| `UA_433` | 433.0 – 434.7 |
| `UA_868` | 868.0 – 868.6 |
| `MY_433` | 433.0 – 435.0 |
| `MY_919` | 919.0 – 924.0 |
| `SG_923` | 917.0 – 925.0 |
| `LORA_24` | 2400.0 – 2483.5 |

Region, preset and slot together produce the centre frequency, matching upstream
Meshtastic's channel plan. Transmit is gated on the region's band, so a device
that cannot reach the selected region will not be allowed to transmit into it.

Picking a region is a statement about what you are legally allowed to do. MeshRF
enforces the band and the plan; it does not know your licence.

---

Next: [[SX1262 USB Sticks]] or [[Spectrum and Diagnostics]].
