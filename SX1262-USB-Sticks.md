# SX1262 USB Sticks

MeshRF normally modulates and demodulates LoRa in software using an SDR. It can
instead hand framed bytes to a CH341+SX1262 USB stick, which does the preamble,
sync word, FEC and chirping itself. The stick is selectable for **RX, TX or
both**.

## Why bother

**The intended setup is SDR receive + SX1262 transmit.** It keeps everything
that makes MeshRF worth using — the spectrum, waterfall, packet spectrogram and
IQ capture — while fixing the weak leg.

HackRF transmit is about 10 dBm of unfiltered wideband output. These sticks put
out 22 or 30 dBm through a matched front end. And because the stick is a
separate USB device, **RX is never paused for a burst**: the waterfall stays
live throughout, and the receiver hears the transmission go out.

**Receiving on the stick as well** makes MeshRF a complete node for someone who
owns a LoRa stick and no SDR. One stick serves both directions half-duplex, the
way real Meshtastic hardware does.

The cost is everything an SDR gives you. A hardware modem produces decoded
frames, never IQ, so the spectrum, waterfall, packet snapshot and IQ capture all
go away — and the display says so rather than showing you a dead panel. In
exchange:

- RSSI and SNR are the radio's own measurements, not estimates off an IQ stream.
- Sensitivity is roughly 20 dB better.
- The CPU is idle.

Every layer above the PHY — decrypt, protobuf, routing, MQTT, the whole UI — is
unchanged, because the hardware path emits the same frame events the software
demodulator does.

## Supported boards

Selected in the TX toolbar, next to the power control.

| Board | Radio | Antenna-port power |
| --- | --- | --- |
| Elecrow MeshStick | bare SX1262 | −9 .. 22 dBm |
| NullHop / muzi MeshToad V3 | SX1262 + E22P-915M30S | −1 .. 30 dBm |

## Why you have to pick the board

Both boards enumerate as `1a86:5512` with an identical pin map, and **neither
reports a USB product string** to tell them apart. There is nothing for MeshRF
to detect. So the board picker **starts empty, and nothing will transmit until
you choose**.

That gate exists because a wrong guess is silent in the worse direction:

- A **MeshToad driven as a MeshStick** radiates about **8 dB more than the UI
  reports**, with no warning about the current draw.
- The reverse — a **MeshStick set to MeshToad** — is harmless, because the
  requested power is clamped to the SX1262's own +22 dBm ceiling either way.

**No board selection can overdrive the radio.** The risk is purely
mislabelling — but a transmitter that lies about its output by 8 dB is not a
transmitter you want on a shared band.

The choice only selects the power model. The MeshToad's external PA adds roughly
8 dB, so the dBm shown in the UI is what leaves the antenna, not what is
programmed into the chip.

### Current draw

Above 22 dBm a MeshToad can draw **~900 mA**, more than a USB 2.0 port is
obliged to supply. The UI warns about this. A powered hub is the fix, and
brownouts show up as failed transmits rather than as anything obviously
power-related.

### The band confirmation

A stick's matching network, filter and PA are built for **one band**, and
nothing in the hardware reports which one. Changing to a band that does not
overlap the last one therefore has to be confirmed by clicking the warning.

Transmitting far outside the band a stick was built for can damage its PA. The
confirmation is asking you to vouch for hardware MeshRF cannot inspect.

## Drivers

### Windows

Install the WCH
[CH341PAR](https://www.wch-ic.com/downloads/CH341PAR_EXE.html) package. MeshRF
loads `CH341DLLA64.DLL` at runtime, the same way it loads `hackrf.dll`, so it
works against the driver binding meshtasticd users already have.

**No Zadig re-bind, and nothing to configure.** If you have previously
WinUSB-bound the stick with Zadig for something else, that binding is what will
need undoing.

### Linux

libusb, the same path meshtasticd uses. Two things are needed:

1. The `ch341` kernel module has to be **blacklisted or detached** — it claims
   the device as a serial port first.
2. The device needs **udev permissions** so a non-root user can open it.

### macOS

libusb, via Homebrew. See [[Installation]].

## Device sharing

**Only one process can own a stick at a time**, so MeshRF and a local
`meshtasticd` cannot share one. Selecting any other RX/TX device releases it
immediately, which is the clean way to hand it back.

## Multiple sticks

With more than one stick attached, a **Stick** picker appears offering each
one's **EEPROM serial number** — the only thing that distinguishes them, since
they all share `1a86:5512` and report no product string.

With a single stick the picker stays hidden and the first device found is used.

---

Related: [[Radio Hardware]] · [[Troubleshooting]]
