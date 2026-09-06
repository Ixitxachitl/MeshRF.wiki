# Nodes and Telemetry

Every node MeshRF hears goes into a SQLite-backed table that survives restarts,
along with its telemetry and position history.

## The Nodes table

Columns cover the node's names and ID, when it was last heard, signal quality,
hop count, and whatever telemetry it has reported.

### Markers

| Marker | Meaning |
| --- | --- |
| ★ | Favorite. |
| 🔑 | Public key on file. **Green dot** — node ID is derived from the key, as firmware derives it. **Red dot** — key mismatch; the node's key changed. |
| 🛡 | Verified: a valid XEdDSA signature was confirmed from this node. |
| 🚫 | Node advertises that it shouldn't be messaged. Informational only. |
| 📍 | Position known. **Red dot** — the reported position is invalid. |
| 🌉 | Last heard via MQTT rather than over the air. |
| 🐇 | Hops away. |

The 🌉 marker matters more than it looks: a node heard only through the broker is
not a node you can reach on RF, and MeshRF keeps the distinction rather than
flattening everything into one list.

### Search and filters

A search box matches on long name, short name or node ID. The **Filters** panel
adds:

| Filter | |
| --- | --- |
| **Hops** | By hop distance. |
| **Key status** | Whether a public key is on file. |
| **Signed** | Whether a signature has been verified. |
| **Position** | Whether a position is known. |
| **Invalid pos** | Hide nodes whose reported position is invalid. |
| **Ignored nodes** | Show, hide or show only ignored nodes. |
| **Favorites** | |
| **Via MQTT** | |
| **Heard on** | Which preset a node was last heard on. See [[Listening on Several Presets]]. |
| **Heard within** | Minutes since last heard. |
| **Max distance** | Needs a home location set in **My Node → Configure**. |
| **Has temperature / humidity / pressure** | And the other telemetry fields — filter on presence. |

**Clear** resets the lot.

Filtering on telemetry *presence* rather than value is the useful primitive: it
answers "which nodes actually have a sensor" without you guessing at thresholds.

### Per-node actions

From the table you can favourite a node, mark it ignored, open a DM, request its
position or node info, run a traceroute to it, and open its location or
telemetry history.

Ignoring a node keeps it out of the way and also excludes it from automation:
scripts never answer an ignored node.

## Telemetry

MeshRF decodes and displays:

- **Device metrics** — battery level, voltage, channel utilization, TX airtime.
- **Environment metrics** — temperature, relative humidity, barometric pressure,
  gas resistance, IAQ.
- **Air quality** — PM1.0, PM2.5 and PM10, in both standard and environmental
  variants.
- **Power metrics** — channel 1/2/3 voltage and current.

### Your own device metrics

MeshRF reports the same four figures every other node does, and they are real
measurements rather than placeholders.

- **Channel utilization** — everything heard or sent in the last minute.
- **Air TX** — your own transmissions over the last hour.
- **Uptime** — how long **RX has been running**, not how long the app has been
  open. A node that is not listening is not up.
- **Battery and voltage** — the **host machine's**, read per platform
  (`GetSystemPowerStatus` plus WMI on Windows, sysfs on Linux, `pmset`/`ioreg`
  on macOS). A laptop running MeshRF is as much a battery-powered node as a
  handheld. A desktop with no battery reports mains, and an unknown reading is
  distinct from zero — a battery reading 0% is flat, one reading nothing was not
  found.

Firmware counts utilisation off the radio's own timers. There is no such counter
here, so each frame's time on air is estimated from the preset and its length and
kept in a rolling window — the same one-minute and one-hour windows firmware
uses. Received frames count before they are decoded, since a frame not addressed
to you still occupied the channel.

Channel utilization and TX airtime are the numbers to watch before turning
automation loose.

### History

**Telemetry** and **Location** (in the My Node row, in a DM tab, or from the
Nodes table) open history windows over the recorded series. Everything is stored
locally, so a graph goes back as far as you have been listening, and each
conversation keeps **one** window rather than stacking up duplicates.

The windows open with their layout up — the telemetry window keeps its four
groups and column headers, the location window keeps a map — rather than
replacing everything with a line of text until the first sample arrives. Graphs
update live as samples land, so a window left open follows the node.

Every grid is multi-select. **Delete selected** on the grid's own context menu,
or the **Delete** key, removes just those points — which is how a bad GPS fix or
a sensor spike goes without clearing the whole series. **Clear** still removes
everything, and neither is undoable.

## Location history

**Location** opens recorded position history for a node — yours or anyone's,
including your own position and telemetry, which MeshRF logs the same way it
logs everyone else's. Positions are stored as they arrive, so a moving node
leaves a track.

The map can draw these tracks; see [[Map and Waypoints]].

## Units

A **Units** setting controls display units throughout the app — temperature,
distance and speed. It affects the Nodes table, the map, telemetry graphs and
the distance filter together, so there is one answer rather than per-panel
settings.

---

Next: [[Map and Waypoints]] · [[Spectrum and Diagnostics]]
