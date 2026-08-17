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

Channel utilization and TX airtime are surfaced in the UI for your own node as
well, which is the number to watch before turning automation loose.

### History

**Telemetry** (in the My Node row, or in a DM tab, or from the Nodes table)
opens a history window with graphs over the recorded series. Everything is stored
locally, so the graph goes back as far as you have been listening.

## Location history

**Location** opens recorded position history for a node — yours or anyone's.
Positions are stored as they arrive, so a moving node leaves a track.

The map can draw these tracks; see [[Map and Waypoints]].

## Units

A **Units** setting controls display units throughout the app — temperature,
distance and speed. It affects the Nodes table, the map, telemetry graphs and
the distance filter together, so there is one answer rather than per-panel
settings.

---

Next: [[Map and Waypoints]] · [[Spectrum and Diagnostics]]
