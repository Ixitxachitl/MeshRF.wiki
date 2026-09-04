# RF Planning

Terrain-aware link and coverage prediction, calibrated against what your radio
has actually heard.

Everything here works from real elevation and real building outlines, and
everything here is checked against your own traffic rather than taken on faith.
Where a prediction cannot be trusted the app says so instead of drawing a
confident shape.

Nothing needs a key or an account. Elevation comes from Terrarium tiles on AWS
Open Data, buildings from OpenStreetMap through Overpass, both cached on disk.

The propagation model behind all of it is
[MeshLab RF](https://github.com/HarukiToreda/MeshLab-RF) by
[Haruki Toreda](https://github.com/HarukiToreda), used under the MIT licence.
MeshLab RF is a simulator that goes out and collects measurements; MeshRF is a
client that already has them, so the model is the same and what it is fed is
not. If you want to plan without a radio in the room, use MeshLab RF.

---

## Where the controls are

Three toggles join follow and cluster in the rail down the left of the map:

| | |
| --- | --- |
| **≋** | **Coverage** — sweep the compass for how far this station reaches. |
| **▒** | **Heatmap** — shade the swept field by the odds of a packet decoding. |
| **◫** | **Buildings** — charge every prediction for the footprints it crosses. |

Across the top of the map:

| | |
| --- | --- |
| **Path loss…** | Fit a propagation model to your direct neighbours. |
| **Horizon…** | The 360° skyline this antenna can see. |
| **Record survey** | Log every directly-heard packet with your position. |

A **link profile** is on each node's right-click menu, on the map and in the
Nodes table.

---

## Link profile

The terrain between you and one node, with the first Fresnel zone drawn around
the sight line.

The silhouette is real elevation; the sight line carries the earth's curvature
at the usual 4/3 refraction allowance, so a path over the horizon reads as
obstructed rather than as a clear link. Where terrain rises through the line,
the fill turns red and the obstruction is charged as a single knife edge
(ITU-R P.526).

Read it from three figures:

- **Path** — clear, grazing, or obstructed.
- **Fresnel clearance** — as a fraction of the first zone. Anything under 0.6
  starts costing you even when nothing crosses the sight line, and the figure
  in brackets is how much clearance the path is short by.
- **Tightest point** — where and how high the worst ground is. Worth checking:
  a ridge two hundred metres away is one a taller mast beats, and one at twenty
  kilometres is not.

For a **direct neighbour** the measured SNR sits beside the predicted one. That
gap is the whole point — it is the clutter the terrain model does not carry,
and it is what the calibration is built from.

## Path loss calibration

Every direct neighbour becomes one measurement of how much loss its range had
to account for, with terrain and buildings taken out first. A log-distance model
is fitted through them:

**L(d) = L(1 m) + 10·n·log₁₀(d) + c**

**n**, the exponent, is the finding. Free space is 2; open ground sits a little
above; suburban clutter reaches 3 to 4. **c**, the offset, is bookkeeping — the
mesh never reports what a peer transmits at, so an error in that assumption
lands here and leaves the exponent alone.

The scatter matters as much as the numbers. Check **RMS** first: under 6 dB the
model describes your neighbours, over 12 dB it does not. Untick any row whose
residual sits well outside the rest — a fuzzed position, a directional antenna,
a node that is actually mobile — and the fit updates immediately.

### Which neighbours count as direct

Meshtastic reports `hops_away` from the *last* packet, and overwrites it every
time. Under flood routing you often hear a node directly and then hear a relay
rebroadcast the same packet seconds later; the relayed copy is discarded as a
duplicate, but not before it has moved that node to one hop. A direct neighbour
whose path faded for a single transmission then reads as relayed and drops out
of the fit.

The nodes that happens to are the far, weak, intermittent ones — exactly the
samples the fit most needs — so losing them drags the exponent shallow.

MeshRF therefore remembers the best path each node has actually been heard
over, tied to the geometry it was heard at, and uses that instead. The Nodes
table shows both: **`1 (0)`** means the last packet took one hop but this node
has been heard direct from where both ends are now. The reading used is the one
measured over *that* path, not the relayed one.

Move either end more than 150 m and the memory is discarded — seven hops away
means seven hops away until we hear otherwise from the new position — and it
expires after a week if the node is never heard direct again.

### When it says the exponent was held at free space

Two neighbours cannot measure a falloff, and neither can twenty that all sit at
the same range. The fit says so rather than inventing a slope, and coverage will
refuse to use it: a model that never measured how signal falls off cannot answer
a question about range, and asked anyway it draws a perfect circle.

The cure is neighbours at a **spread of ranges** — at minimum a factor of two
between nearest and furthest. If your mesh does not give you that, record a
survey.

### When it says the ranges are not ranges

A third case, and the quiet one. If the readings get *stronger* with reported
distance, no environment produces that — what it means is that the distances
are invented: nodes sharing a site, or reporting positions too coarse to tell
apart. The fit holds the exponent at free space and says so.

This one is refused rather than merely flagged, because every other signal
looks good. Points that are all really at one distance sit tightly on whatever
line is drawn through them, so the RMS comes out low and the fit reads as
excellent while the exponent is impossible. A model like that can no longer be
applied at all.

The offset is still measured and still useful — the level those neighbours were
heard at is real. Only the falloff is unknowable from a single site.

## Coverage

A compass sweep from the station, walked outward along each bearing until the
link stops closing.

Reach along a bearing is where **contiguous** coverage ends — the first range
that fails, not the furthest that happens to work. A hilltop past a blocked
valley is a real place a packet reaches, but drawing it as part of one ring
would claim everything nearer works too.

With **Heatmap** on, the whole swept field is shaded by the odds of a packet
decoding, reliable through marginal to fringe. That does show the islands, and
the gradient either side of the boundary that a single edge cannot. With it off
you get each bearing's verdict — clear, weakened or blocked — against the range
the same radio gets over open ground.

The **Coverage margin** picker appears while the layer is on. It is the headroom
over the demodulator's floor that still counts as reach: 0 dB is the cliff edge
where fading alone drops the link, 10 dB is somewhere a packet reliably gets
through. It moves the ring a long way.

The dashed circle is the furthest a node has actually been heard **direct**. It
is the only measured thing on the map, and a prediction several times larger
than it is a prediction to distrust.

### Why the ring sometimes stops early

A fitted model is evidence only over the ranges it was fitted across. The sweep
stops at three times the furthest neighbour it was fitted to — one and a half
if the exponent was never measured — and says so. That is a bound on the
model, not on your radio.

With no calibration at all the sweep spends free-space loss, which at LoRa
sensitivity promises range nobody has, and the summary warns you.

## Horizon

The 360° skyline as seen from your antenna: compass across the width, elevation
angle up the side, the dashed line horizontal.

The silhouette is shaded by **how far away** the ground defining it is — pale
and warm when close, dark and cool when distant, the way haze works in a
photograph. Two ridges can subtend the same angle and mean entirely different
things: a pale one at 800 m is beatable with a taller mast, a dark one at
15 km is not.

Nodes are plotted where they would appear against it. Green where the ground
leaves a clear sight of them, red where a ridge is in the way. That is geometry
only — a node in plain sight can still be out of range, and one just under the
skyline may still be heard by diffraction — but it answers a question nothing
else does: is this neighbour hidden by *one ridge*, or by distance.

**Look out to** picks the radius. A near one resolves the ridge at the end of
the street; a far one shows the hills behind it. Both are real skylines.

## Survey recording

The path-loss fit is starved of one thing: neighbours at a spread of ranges. A
node list offers each peer once, at whatever range it happens to sit.

A client with a GPS attached is already a survey instrument. Switch **Record
survey** on and drive: every packet heard directly is written to
`%APPDATA%\MeshRF\survey.csv` with your position at the time, and an afternoon
measures the same neighbour at fifty ranges. Readings are then binned per peer
per range and averaged, which also removes most of the fading that a
single-packet reading carries.

Pick **Survey** as the source in the Path loss window to fit from it.

> **Your location source must be the USB GPS.** Set to Manual, every row records
> the same coordinates and you get the same one-range problem with more rows.

Two other things to know: the log records no modem settings, so fit under the
same preset you recorded on; and each peer's distance uses the position it
reported, which may be stale or deliberately coarsened.

### Moving a survey between machines

Driving usually means a laptop, and the fit is usually read back at the station
the survey was collected for. **Import…**, **Export…** and **Clear** beside the
source picker move the log between the two.

Import merges rather than replaces, so several drives accumulate — which is
what the fit wants, since each one adds range spread the last did not have. A
reading is the same reading when it is the same node at the same instant, so
importing the same file twice adds nothing the second time and says so.

The file is a plain CSV and copying it by hand works just as well; the buttons
only save you finding the data directory.

## Buildings

With **◫** on, a path is charged a flat cost for each footprint it enters plus a
rate for the distance travelled inside — by default 10.8 dB and 0.3 dB per
100 m. Those are MeshLab RF's figures from a field survey of its own region, so
treat them as a starting point the calibration is meant to correct rather than
as constants.

Footprints come from OpenStreetMap, so coverage depends on what people have
mapped where you are. The status line says what happened: buildings were
charged for, none are mapped around here, or the lookup did not happen — and in
that last case, why. Rural areas are commonly the middle one.

Overpass is a free shared service that allows each user only a couple of
queries at a time, so a failed lookup is usually one of:

| What you see | What it means |
| --- | --- |
| **rate-limiting this machine** | You have used your slots. Wait; the message quotes a time if the service gave one. |
| **busy and shed the query** | Overpass is up but overloaded. Retry, or use a smaller radius — a wide sweep asks for a lot of polygons. |
| **timed out** | The query ran past 90 seconds. A smaller radius asks for less. |
| **could not be reached** | No answer at all. This one really is your network. |
| **not retried yet** | An earlier failure is still in its cool-off, so nothing was asked this time. It says how long is left. |

That last one matters: after a failure MeshRF waits before trying again,
doubling the wait each time, so that a service asking to be left alone is left
alone. Seeing the same message repeatedly does not mean it is failing
repeatedly — it may mean nothing has been asked since.

**How much ground is fetched.** Buildings are looked up within 2.5 km of the
station or chosen point. That is measured rather than chosen: over Minneapolis
a 6 km box returns 95 MB and takes two and a half minutes, while 2.5 km returns
10 MB in twelve seconds. Payload grows faster than area, and a dense downtown
is several times heavier again — a 6 km box over central San Francisco is
simply shed.

If even 2.5 km is too heavy where you are, MeshRF halves the box and asks
again rather than giving up, and the status line then names the smaller
distance the footprints actually cover. Buildings matter most near the antenna,
where the Fresnel zone is tight and a wall genuinely blocks, so the ground
given up is the ground that mattered least — past a couple of kilometres the
path is terrain's story, not a building's.

Off by default, because it puts the app on a shared public service.

## Working from a point other than this station

Right-click bare map for **Coverage from here**, **Horizon from here…** or
**Link profile from here…**. That sets one chosen point, marked with a
crosshair, and every tool works from it until you clear it — because siting a
node means asking several questions about the same spot.

Right-click a node — on the map or in the Nodes table — for **Coverage from
this node**, **Horizon from this node…** and **Link profile from this node…**,
which ask the same questions about where a node already is. Dropping a point on
a marker by eye lands tens of metres out at most zooms, and on a ridge that is
the difference between the near side and the far one.

A node's menu offers the profile in both directions, because a node can be
either end of one. **Link profile to this node…** draws from wherever you are
working — this station, or the chosen point — to the node you clicked. **Link
profile from this node…** makes that node the near end and waits for you to
pick the far one.

There is only ever one chosen point, however it was set: picking a node
replaces a point you dropped on bare ground, and dropping one on bare ground
replaces a node. The question is always "from this spot" — only the way of
naming the spot differs.

A link profile needs two ends, so choosing a point settles only the near one.
The far end can be a node — pick one, from its marker or the grid — or another
place entirely: right-click a second spot and choose **Link profile to here…**.
That covers siting two nodes at once, where neither end exists yet and so
neither can be picked from the node list.

If the chosen point is the node or the spot you are right-clicking, the "to
here"/"to this node" entry is greyed out — that would be a path from somewhere
to itself.

A profile to a place rather than a node shows no measured SNR, and says why:
nothing transmits from a spot on the map, so that path is prediction only.

> Sweeping from another node uses **your** antenna height, gain and modem
> settings, not that node's — the mesh does not report them. Read it as "what
> would my station reach from over there", which is the siting question; it is
> not a measurement of what that node actually reaches.

---

## Reading it honestly

Every model here is wrong in a knowable direction, and the app tries to say
which:

- **Terrain is a single knife edge.** Several ridges in a row are understated.
- **Trees and fading are never modelled.** A clear path can still fail.
- **Peer transmit power is assumed.** It lands in the calibration's offset.
- **Positions may be fuzzed.** Meshtastic's position precision setting coarsens
  what a node reports, and every distance inherits that.
- **A single reading is one packet.** Fading moves it several decibels; only a
  survey averages that away.

The one number on the map that was measured rather than modelled is the dashed
"heard direct" circle. When a prediction and that circle disagree by an order of
magnitude, the circle is right.

---

## Credit

The diffraction, Fresnel, link-budget and building-attenuation models here are
[MeshLab RF](https://github.com/HarukiToreda/MeshLab-RF)'s, by
[Haruki Toreda](https://github.com/HarukiToreda), MIT licensed. The 10.8 dB per
wall and 0.3 dB per 100 m indoors are its field figures, not ours.

---

See also: [[Map and Waypoints]], [[Nodes and Telemetry]].
