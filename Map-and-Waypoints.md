# Map and Waypoints

An OpenStreetMap-based view of every node with a known position, plus full
waypoint send and receive including geofences.

## The map

Controls along the top:

| Control | |
| --- | --- |
| **+** / **–** | Zoom. |
| **⌂** | Go to your location. |
| **⛶** | Fit all visible nodes. |
| **◎** | Follow GPS / location — keeps the view centred as your position updates. |
| **⁙** | Cluster overlapping nodes. On by default. |
| **≋** | Coverage sweep — how far this station reaches. See [[RF Planning]]. |
| **▒** | Shade the swept coverage field by the odds of a packet decoding. |
| **◫** | Charge link predictions for the buildings a path crosses. |

Across the top of the map are **Path loss…**, **Horizon…** and **Record
survey**, which are covered in [[RF Planning]].

Clustering and the large-node-count performance tuning matter once a mesh gets
big: a few hundred markers at low zoom is otherwise a lot of overlapping pins.

The map respects the Nodes table's filters, so narrowing the node list narrows
the map with it.

### Node labels

The **label** picker chooses what each marker is captioned with. Any label falls
back to the node number when the value isn't available, so a marker is never
blank.

- **Short Name** (default) and **Long Name**
- **Node Number**
- **Temperature**, **Humidity**, **Pressure**, **Gas Resistance**, **IAQ**
- **PM1.0 / PM2.5 / PM10**, in both **std** and **env** variants
- **Ch1/Ch2/Ch3 Voltage** and **Current**

Labelling by a telemetry field turns the map into a sensor display — every node's
temperature visible at once, without opening anything.

### Basemap

A **tile provider** picker selects the basemap. Tiles are fetched from the
provider you choose, so the map needs network access; nodes and waypoints
themselves are local and render without it.

| Provider | |
| --- | --- |
| **Dark** | OpenStreetMap's own tiles recoloured — inverted, hue rotated a half turn and desaturated. Inverting alone leaves water orange and parks magenta. Full detail at every zoom. |
| **Dark (Vector)** | Drawn on your machine from OpenFreeMap geometry rather than downloaded as pictures, so it stays sharp instead of dissolving into pixels. Street names run along their street. The source stops at zoom 14; deeper zooms magnify the parent tile, so detail stops increasing but the drawing does not blur. |
| **Light** | OpenStreetMap, unmodified. |
| **Street** | Esri World Street Map. |
| **Topographic** | OpenTopoMap — contours and hillshading, which is the basemap the RF tools want under them. Published only to zoom 17, and the map stops there rather than asking for tiles that do not exist. |
| **Satellite** | Esri World Imagery. |
| **None** | No basemap at all. For working offline, and for reading an overlay without a map competing with it. |

None of them need a key or an account. Tiles are cached on disk and the cache is
capped at 256 MB, trimmed oldest-first when it grows past that.

### Finding a place

**Find a place** takes a town or an address and sends the map there. Press Enter
to look it up; it uses OpenStreetMap's Nominatim, which asks that lookups happen
on a keystroke rather than continuously, so it does not search as you type.

### Location history

Recorded position history can be drawn on the map, so a node that moves leaves a
visible track. See [[Nodes and Telemetry]].

### Setting your home location

Your home location can come from a point picked on the map, or from a USB serial
GPS. Either way it feeds the distance filter, the `{my.lat}` / `{my.lon}` script
placeholders, and the `within:` distance tests in scripts and feed syncs.
Configure it in **My Node → Configure**.

## Waypoints

Waypoints are Meshtastic map markers, sent over the mesh and received from it.

**Ctrl+left-click** on the map drops a waypoint at that point using the settings
in the waypoint panel.

### Waypoint settings

| Setting | |
| --- | --- |
| **Icon** | Click to pick an emoji, or **Clear** to send the waypoint with no icon at all. |
| **Name** | Label for new Ctrl+click waypoints. |
| **Description** | Longer text shown when the marker is opened. |
| **Lock to me** | Sets `Waypoint.locked_to` to your node number, so compliant clients refuse edits and deletes from other nodes. |
| **Set expiration** | When the waypoint lapses. Without one it stays on everyone's map until cleared by hand. |

### Who holds the lock

The waypoint list has a **lock column** saying whose marker each one is:

| | |
| --- | --- |
| 🔒 green dot | Locked to this node. Yours to edit, and deleting it retires it on the mesh. |
| 🔒 red dot | Locked to another node. |
| *(nothing)* | Unlocked — anyone may edit it. |

A lock belongs to whoever placed the marker, and firmware only honours a change
from that node. So one locked elsewhere **cannot be edited here** — MeshRF
refuses up front and names the holder, rather than opening a dialog whose result
would be ignored on the air.

It can still be **deleted**, but only from this node's own list. Nothing is
broadcast, because an expiry from a node that does not hold the lock is ignored
anyway: the marker stays on the owner's map and on everyone else's. The status
line says so when it happens.

Sorting the column groups the unlocked markers apart from the locked ones.

### Geofences

A waypoint can carry a fence, and receivers crossing it can be alerted.

**Circular** — tick **Add geofence** and give a radius in metres
(`Waypoint.geofence_radius`). Then:

- **Notify on enter** / **Notify on exit** — alert on the crossing.
- **Favorites only** — raise enter/exit notifications only for nodes marked
  favorite, per receiver.

**Bounding box** — tick **Add bounding box geofence** for a rectangular fence
(`Waypoint.bounding_box`). It can be combined with a circular radius on the same
waypoint. **Pick corners on map** turns on a mode where you click two opposite
corners directly, with no Ctrl needed; **Clear box** discards it.

The geofence and ATAK fields MeshRF uses are upstream official Meshtastic
fields, not extensions.

**What a crossing does.** MeshRF checks every position it hears, and its own,
against every active fence. On a crossing it posts a line to the waypoint's
channel — *"Alice entered geofence Base Camp"* — marks the tab for attention,
stores the line so it survives a restart, and sounds the **geofence tone** (a
short chime by default; see
[Channels and Messaging](Channels-and-Messaging#notifications)). Channel and
per-node mutes apply, as they do to ordinary traffic.

Only a *change* raises an alert. The first position seen for a given node and
fence records where it is without announcing anything — with no previous
reading there is no crossing to report, so nodes already sitting inside a fence
when the app starts stay quiet until they actually leave.

### Retiring a waypoint

There is **no delete on the wire**. A waypoint is retired by sending it again
with an expiry in the past — which is exactly what [[Feed Syncs]] does when a
record leaves its feed.

## Waypoints from scripts

A script can drop a waypoint, with a geofence and enter/exit alerts, from an
`http:` result — a lightning strike, a wildfire perimeter, anything an API will
tell you about. See [[Automation Scripts]] and [[Feed Syncs]].

```yaml
- waypoint:
    lat: "{http.lat}"
    lon: "{http.lon}"
    name: "Lightning"
    icon: ⛈
    radius: 30mi
    expires: 1h
    notify_on_enter: true
```

Scripted waypoints default to **locked to you**, so a script's markers cannot be
rewritten by someone else. Feed syncs default the other way, because a mirrored
marker is placed unattended and may outlive this node's interest in it.

---

Related: [[Nodes and Telemetry]] · [[Feed Syncs]]
