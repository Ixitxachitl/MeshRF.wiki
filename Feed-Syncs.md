# Feed Syncs

A file in the scripts folder whose top level is `sync:` is **not** a script.
Instead of answering something that happened, it keeps a set of waypoints in step
with a list of records from an API: placing a marker for each one it has not seen,
resending one whose watched fields changed, and retiring one that has gone.

Wildfires, lightning strikes, road closures, anything an API will give you as a
list with positions.

## Why it isn't a script

**A record leaving a feed is not an event.** Nothing happens when something stops
being in a list — only something holding the previous list can notice it went.
That's why this has its own engine rather than being another trigger type.

## Example

```yaml
enabled: true
alias: Watch Duty fires

sync:
  every: 15m
  url: "https://api.watchduty.org/api/v1/geo_events/?geo_event_types=*"
  headers:
    Accept: "application/json, text/plain, */*"

  items: ""            # the response is the array itself
  id: id               # identity, so a resend replaces
  active: is_active    # what "still here" means
  lat: lat
  lon: lng
  within: 30mi

  require:             # and only records that pass this
    - value: "{item.data.is_prescribed}"
      not_equals: true

  watch:               # resend only when one of these moves
    - data.acreage
    - data.containment

  waypoint:
    name: "Fire: {item.name}"
    description: "{item.data.acreage} acres"
    icon: "🔥"
    radius: 10mi
    channel: "{primary}"   # or a name, or to: for one node
```

## Keys

| Key | |
| --- | --- |
| `every: 15m` | How often the feed is re-read. Minimum 1m. It reads once **as soon as it is enabled**, rather than waiting an interval. |
| `url:`, `headers:` | As for `http:`, including `credential:` — the same request machinery. See [[Script Reference]]. |
| `items: results` | Path to the array of records. Leave empty when the response *is* the array. |
| `id: id` | Path to each record's identity. This is what makes a resend **replace** a marker instead of adding another, so it must be stable for the record's life. |
| `active: is_active` | Path to the flag saying a record is still live. One that goes false is retired exactly like one that stops being returned. Omit if every record returned counts. |
| `lat:` / `lon:` | Paths to the position within each record. |
| `within: 30mi` | Only mirror records this close to home. Omit to mirror the lot. |
| `require:` | Tests a record has to pass to be worth a marker, written like a script's `require:` — a `value:` over `{item.*}` and one comparison. Give a list for more than one; all have to hold. |
| `timeout: 20s` | How long to wait for the feed. Default 10s, maximum 30s. |
| `watch: [a, b]` | Paths whose changes are worth resending for. |
| `watch: []` | Says the records never change. |
| `waypoint:` | The marker. Same keys as a script's, minus `lat`/`lon` — those come from the paths above — and its `name` and `description` are templates over `{item.*}`. |
| `  expires:` | Usually omitted. A mirrored marker is retired when its record goes, not on a clock. |
| `  channel: Fires` | Which channel the markers go out on. Defaults to the primary; `channel: "{primary}"` says so out loud, which is the only way to name a primary that has no name of its own. Braces, so it cannot be confused with a channel called "primary". |
| `  to: "!a1b2c3d4"` | Or address them to one node. A **literal** id only — a feed places its markers unprompted, so there is no message for a placeholder to come from. Use one of `to:`/`channel:`, not both. |
| `  lock_to_me:` | **Off** by default here, unlike a script's waypoint. |
| `  hops: 2` | Hop limit for the markers, 0–7, instead of the app-wide setting. A feed places far more frames than a script does, so the hops it does not need are the ones most worth not spending. |

A feed worth mirroring at all is usually worth its own channel: a busy source
puts a lot of markers on everyone's map, and a channel people opt into is
kinder than the one the whole mesh shares. A `channel:` naming nothing that
exists falls back to the primary and says so in the log, which is not what you
want discovering during a storm.

## Narrowing a feed with `require:`

A feed is one publisher's idea of one list, and its idea is rarely exactly a map
layer. Watch Duty files prescribed burns as wildfires, which is right for a feed
and wrong for a marker that means "fire near you", and the endpoint ignores any
query parameter that might have said so.

Failing a `require:` counts as **gone**, not as unseen. A record that stops
qualifying has its marker retired by the same pass that retires one the feed has
dropped, and one that starts qualifying is placed. So a fire reclassified as a
burn clears itself off everyone's map without waiting for the feed to forget it.

## Getting `watch:` right

This is the key that decides whether your sync is well-behaved or a broadcast
storm.

**With the wrong fields in it, a feed that restamps every record rebroadcasts
everything on every poll.** A `last_updated` timestamp is the classic mistake:
it changes constantly and means nothing on a map.

Put in only the fields whose *change* is worth telling the mesh about. For a fire,
acreage and containment. Not the ingest time.

**`watch: []`** declares that the records never change — a lightning strike is a
moment, not a situation. A marker is placed once and retired once, with nothing
in between, and never refreshed. This is different from **leaving `watch:` out**,
which is only an omission and is warned about.

## What it sends

- A marker for each record it hasn't seen.
- A resend for one whose watched fields changed.
- **An expiry in the past** for one that has gone. There is no delete on the wire;
  a past expiry is how a waypoint is retired.

### Keeping one alive

If the marker has an `expires:`, one still present is resent at **half that age**
so it doesn't lapse while its record is live. `watch: []` turns that off, since
something that cannot change is meant to lapse.

### After a restart

The first poll re-places what is still there, over the top of itself, because a
marker's id comes from the **record's** id rather than being random. Nothing
accumulates, and restarting MeshRF does not re-broadcast markers that are already
out there.

### Airtime

A feed sends only what actually changed, so it is **not** charged against the
script budget. `watch:` is what keeps that true — which is the other reason to
get it right.

### Dry run

Applies here too: every place, update and removal is logged and nothing is
transmitted. See [[Automation Scripts]].

## Before you enable one

**Read the sync's header.** How many markers it can place depends entirely on how
busy the feed is, and a storm makes far more lightning than a fire season makes
fires. A sync pointed at a busy feed with a wide `within:` can put a great many
markers on everyone's map.

The two shipped samples are a good illustration of the difference:

| Sample | Behaviour |
| --- | --- |
| `wildfire-sync.yaml` | Watch Duty fires, watching acreage and containment. Records change, so markers are kept in step. Needs no credential. |
| `lightning-sync.yaml` | Xweather strikes, `watch: []`. Each strike is placed once and retires as it ages out. Needs an id + secret. |

Both ship `enabled: false`.

---

Related: [[Automation Scripts]] · [[Script Reference]] · [[Map and Waypoints]]
