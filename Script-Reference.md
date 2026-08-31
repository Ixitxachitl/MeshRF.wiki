# Script Reference

Every key an automation script accepts. This mirrors the **Help** window in the
Scripts dialog, which is generated from the parser itself — if the two ever
disagree, the in-app one is authoritative for your version.

For how to get started, see [[Automation Scripts]].

A file whose top level is `sync:` is not a script; see [[Feed Syncs]].

---

## Triggers — what wakes the script up

Any one trigger firing runs the script.

| Key | |
| --- | --- |
| `command: ping` | Message starts with `!ping`. The rest becomes `{args}`. |
| `text: "^!wx\\b"` | Message matches this regular expression. Capture groups become `{cap1}`, `{cap2}`, … |
| `  ignore_case: false` | Option on a `text:` trigger. Matching ignores case unless you turn this off. |
| `new_node: true` | A node MeshRF has never heard before is decoded for the first time. |
| `reaction: 👍` | An emoji tapback lands on one of your messages. Use `any` for any emoji. |
| `every: 4h` | Fires on a fixed interval. Minimum 1m. |
| `at: "08:00"` | Fires once a day at this local time. |
| `quick_send: Ping` | Adds a button labelled Ping to the **Quick send** bar. The script runs when you press it. |
| `  to: ask` | Option on a `quick_send:` trigger. Where the button sends: `ask` to be prompted like the built-in quick sends (the default), or a channel name or node id to go straight there. |

### Running a script yourself

Every other trigger waits for something to arrive. `quick_send:` is the one you
fire, and the label is also how the press finds the script — a button runs only
the scripts that asked for it by that name. Two scripts may share a label; one
button appears and pressing it runs both.

A press has a **destination but no sender**, which splits the conditions in two.
`scope:` and `channel:` read the destination and behave as usual. The conditions
that ask who sent it — `from:`, `snr_above:`, `hops_below:`, `favorite:`,
`has_key:` — can never hold, so a script using one will never fire from a
button. Firing anyway would mean transmitting as though somebody had asked.

Inside the actions, a `send:` naming neither `to:` nor `channel:` goes wherever
the button was pointed. `reply:` does too, since the destination is the only
thing there is to answer.

```yaml
trigger:
  - quick_send: Ping
    to: ask

action:
  - send:
      text: "!ping"
```

## Conditions — what has to be true

Every condition listed has to hold, or the actions are skipped. Omit the whole
block to act on anything the trigger matched.

| Key | |
| --- | --- |
| `scope: direct` | Only direct messages. Also `channel`, `any`, and `primary` for the primary channel whatever it is named. |
| `channel: [LongFast]` | Only these channels. One name or a list. |
| `channel: "{primary}"` | The primary **by role**, whatever it is called. A list may mix the two: `["{primary}", Alerts]`. |
| `not_channel: [Test]` | Every channel **except** these. One name or a list. |
| `from: ["!a1b2c3d4"]` | Only these senders. |
| `not_from: ["!deadbeef"]` | Never these senders. |
| `snr_above: -12` | Only packets heard at better than this signal-to-noise ratio, in dB. |
| `hops_below: 3` | Only packets that travelled fewer than this many hops. 0–7. |
| `between: "08:00-22:00"` | Only inside this local-time window. A window may wrap past midnight. |
| `favorite: true` | Only senders marked favourite in the Nodes table. |
| `has_key: true` | Only senders whose public key is known, so a reply can be PKC-sealed. |

### The `not_` conditions and things they cannot see

`not_from:` and `not_channel:` hold when there is nothing to compare against,
rather than refusing. A timer trigger has no sender, so it is not from the
excluded node; a direct message arrives on no channel at all, so it is not on
the excluded channel. That is what keeps each the inverse of its positive
counterpart — `channel:` never matches a DM either, and if `not_channel:`
refused one too, no pair of them would cover it.

If you want "every channel except Test, and no DMs", say so with both:

```yaml
condition:
  - scope: channel
  - not_channel: [Test]
```

### `channel: "{primary}"` and `scope: primary`

`{primary}` means the primary by role everywhere it can appear — where a
destination is chosen (`send:`, `waypoint:`, a sync) and in a condition alike.
Against a single entry, `channel: "{primary}"` is `scope: primary` with one
difference:

| | `scope: primary` | `channel: "{primary}"` |
| --- | --- | --- |
| Broadcast on the primary | matches | matches |
| Any PKC direct message | no | no |
| **Legacy direct message sent on the primary** | **no** | **matches** |

A legacy (non-PKC) DM is encrypted with a channel key, so it carries that
channel's name. `channel:` matches it exactly as `channel: [LongFast]` would;
`scope: primary` excludes every direct message on purpose.

Reach for `scope: primary` when you mean "a broadcast everyone sees". Reach for
`channel:` when you want a set — `["{primary}", Alerts]` is not expressible
with `scope:` at all.

## Actions — what to do

Actions run top to bottom.

### Messaging

| Key | |
| --- | --- |
| `reply: "text"` | Answer in the conversation the trigger arrived on, threaded under the message. To answer anywhere else, use `send:`. |
| `send:` | Send somewhere specific. Takes the indented keys below. |
| `  to: "{from.id}"` | Destination node. A node id, or a placeholder that becomes one. |
| `  channel: LongFast` | Destination channel instead of a node. Use one of `to:`/`channel:`, not both. |
| `  channel: "{primary}"` | The primary **by role**. On a mesh running a default preset the primary has no name of its own, so this is the only way to name it. Braces, so it can never be confused with a channel actually called "primary" — a bare word in a `channel:` is always a name. |
| `  text: "…"` | The message body. **Required.** |
| `  reply_link: true` | Thread the message under the one that triggered it. |
| `  hops: 0` | Hop limit for this one message, 0–7, instead of the app-wide setting. `0` reaches direct neighbours only and is never relayed. |
| `react: 👍` | Emoji tapback on the triggering message. |

#### Answering somewhere other than where it came from

`reply:` goes back to the conversation the trigger arrived on, which is right for
a signal report and wrong for anything that has to reach a particular person or a
particular channel. `send:` is the form that names its own destination, and
`reply_link: true` keeps it threaded under the message that set it off:

```yaml
action:
  - send:
      to: "{from.id}"      # the sender, by DM, off a busy channel
      text: "…"
      reply_link: true
  - send:
      channel: Alerts      # one channel, whatever the trigger arrived on
      text: "…"
```

Naming neither means the primary. A `channel:` that matches no configured
channel — or one whose role is **Disabled** — falls back to the primary and says
so in the log.

Writing the old bare `channel: primary` still parses, and now warns: it names a
channel called "primary", which on most meshes is nothing at all.

#### How far a message goes

A `send:` or a `waypoint:` travels at the hop limit set under **My Node**, the
same one the compose box uses. `hops:` gives one message its own, 0 to 7:

```yaml
action:
  - send:
      to: "{from.id}"
      text: "heard you at {snr} dB"
      hops: 0
```

`hops: 0` is the cheapest thing MeshRF can transmit. No node repeats it, so it
costs one airtime slot rather than one per relay in range — the right answer for
a signal report, an acknowledgement, or anything else that only means something
to whoever can already hear you. Raise it above the setting only for a message
that genuinely has to cross the mesh; a relayed frame is spent from everyone's
airtime, not yours.

`reply:` does not take the key. It is a bare scalar with nowhere to hang one, so
a reply that needs its own reach is a `send:` with `reply_link: true` — which
answers the same conversation. Writing `hops:` under a `reply:` says so rather
than simply refusing.

### Protocol

| Key | |
| --- | --- |
| `position: true` | Send this node's position. |
| `nodeinfo: true` | Send this node's name, hardware and public key. |
| `traceroute: true` | Request the route to the triggering node. |

### HTTP

| Key | |
| --- | --- |
| `http:` | Call a REST endpoint and keep the answer for a later action. |
| `  url: "https://…"` | The endpoint. Placeholders in it are percent-encoded, so a message containing `&` or a space cannot rewrite the request. **Required**, and must be `https://` or `http://`. |
| `  method: GET` | `GET` (default), `POST` or `PUT`. |
| `  credential: weather` | Authenticate using a key stored under **Credentials**. The value never appears in the script. |
| `  credential: [a, b]` | Or several, for an API wanting an id and secret as separate parameters. |
| `  json: current.temp_c` | Pull one value out of a JSON response. Supports `a.b` and `lists[0].c`. Omit to use the whole body. |
| `  json:` | Or a set of `name: path` entries, to take several values from one response — a latitude and longitude are useless apart. |
| `  save_as: temp` | Name the result is stored under, so it becomes `{http.temp}`. Defaults to `body` → `{http.body}`. |
| `  optional: true` | Treat a path that is not in the response as empty rather than a failure. For APIs where an empty answer is normal; pair with `require:`. |
| `  headers:` | Extra request headers as `name: value` entries, for an API expecting a particular client. Naming `User-Agent` replaces MeshRF's. Secrets belong in a credential, not here. |
| `  timeout: 10s` | How long to wait. Default 10s, maximum 30s. |
| `  body: '{"q":"{args}"}'` | Request body for `POST`/`PUT`. Placeholders are JSON-escaped, so a quote in a message cannot break the field. |
| `  content_type: …` | Defaults to `application/json`. |

### Flow control

| Key | |
| --- | --- |
| `require:` | Stop the sequence unless something holds. The only way to act on what an `http:` returned, since conditions are settled before any action runs. |
| `  value: "{http.n}"` | The value under test. **Required.** |
| `  above: 30` | One comparison per `require:`. Also `below`, `at_least`, `at_most`, `between: [a, b]`, `equals`, `not_equals`, `contains`, `matches`, `is_empty`, `not_empty`. |
| `  within: 30mi` | The value is a `"lat,lon"` no further than this from your home location. For an API that returns everything and leaves the filtering to you. |
| `  ignore_case: false` | Text comparisons ignore case unless you turn this off. |
| `when:` | Optional on **any** action: run this one only while a test holds, and carry on with the rest either way. Takes the same `value:`/comparison keys as `require:` — two replies with opposite `when:` entries is how a script chooses between them. |
| `delay: 30s` | Wait before the next action. Maximum 1h. |
| `log: "text"` | Write a line to the MeshRF log. Transmits nothing — useful while testing. |
| `ring: default` | Sound the ringtone on this machine. Transmits nothing, so it does not count against the airtime budget. |
| `ring: "chirp:d=32,o=5,b=160:c,e,g"` | A bare scalar is the tune, as RTTTL. `default` means the message tone configured under **Notifications**. |
| `  tune: "…"` | Indented form. Optional — omit, or say `default`, for the configured message tone. |
| `  volume: 40` | Optional, 0-100. Omit for the configured volume. |

`ring:` follows the **message tone's** duration and never sounds while that is
set to **Off** — the geofence and alert bell durations are separate and do not
affect it. Tune and volume are preferences a script may override; Off is a
decision the operator made, and a script does not get to overrule it.

```yaml
action:
  - ring:
      tune: "chirp:d=32,o=5,b=160:c,e,g"
      volume: 60
  - log: "someone is at the gate"
```

### Waypoints

| Key | |
| --- | --- |
| `waypoint:` | Drop a marker on the map. |
| `  lat: "{http.lat}"` | Latitude, usually from an `http:` result. Or `lat: home` to use this node's home location, with no `lon:` needed. |
| `  lon: "{http.lon}"` | Longitude. |
| `  name: "Lightning"` | Marker label. |
| `  description: "…"` | Longer text shown when the marker is opened. |
| `  icon: ⛈` | Emoji shown on the map. |
| `  radius: 30mi` | Geofence radius. Accepts `mi`, `km`, `m`; a bare number means metres. |
| `  expires: 1h` | How long it lasts. Without one it stays on everyone's map until cleared by hand, and the editor warns. |
| `  notify_on_enter: true` | Alert receivers crossing into the fence. Needs a radius. Also `notify_on_exit`. |
| `  to: "{from.id}"` | Address the marker to one node instead of broadcasting it. A node id, or a placeholder that becomes one. |
| `  channel: LongFast` | Channel to broadcast on. Use one of `to:`/`channel:`, not both. Defaults to the primary; `channel: "{primary}"` says so out loud. |
| `  lock_to_me: false` | Let others edit the marker. **On** by default, so a script's markers cannot be rewritten. |
| `  hops: 2` | Hop limit for the marker, 0–7, instead of the app-wide setting. A marker only means something to nodes near enough to act on it, so it is often worth fewer hops than the setting. |

A marker addressed to a node still travels under the primary channel's key. The
address only says who it is for, so it saves every other node drawing it rather
than keeping it from them.

## Placeholders

Any of these may appear inside message text and are replaced when the script
fires. Anything else in braces is sent as literal text, and the editor warns
about it.

| Token | |
| --- | --- |
| `{msg.text}` | The full text of the triggering message. |
| `{args}` | Everything after the command word, for a `command:` trigger. |
| `{arg1}` | The first whitespace-separated argument (`arg2`, `arg3`, … follow). |
| `{cap1}` | The first regex capture group from a `text:` trigger (`cap2`, … follow). |
| `{from.id}` | Sender's node id, e.g. `!a1b2c3d4`. |
| `{from.short}` | Sender's short name. |
| `{from.long}` | Sender's long name. |
| `{from.lat}` | Sender's last reported latitude, from the node table. Empty if they have never sent a position. |
| `{from.lon}` | Sender's last reported longitude. |
| `{channel}` | Channel the message arrived on, or `PKC` for a direct message. |
| `{snr}` | Signal-to-noise ratio of the triggering packet, in dB. |
| `{rssi}` | Received signal strength of the triggering packet, in dBm. |
| `{hops}` | Hops the triggering packet travelled. |
| `{time}` | Current local time, `HH:mm`. |
| `{date}` | Current local date. |
| `{my.id}` | This node's id. |
| `{my.short}` | This node's short name. |
| `{my.long}` | This node's long name. |
| `{my.lat}` | This node's home latitude. Empty if no home location is set. |
| `{my.lon}` | This node's home longitude. |
| `{node.battery}` | This node's battery level, percent. |
| `{http.body}` | Result of the preceding `http:` action (the default `save_as` name). |
| `{http.status}` | HTTP status code of the last `http:` action. |
| `{item.name}` | In a feed sync, any field of the record being mirrored — `{item.data.acreage}` works too. |

## Filters

A placeholder may be piped through one or more of these, left to right —
`{snr|round:0} dB`, `{args|trim|truncate:40}`. A filter that cannot do anything
with the value, like `round:` on a missing reading, leaves it alone. The editor
warns about a name that is not on this list.

| Filter | |
| --- | --- |
| `upper` | Upper-case. |
| `lower` | Lower-case. |
| `trim` | Drop leading and trailing whitespace. |
| `round:1` | Round a number to this many decimal places. `0` gives a whole number. A value that is not a number is left alone. |
| `keycap` | A whole number 0–10 as a keycap emoji, 0️⃣ through 🔟. Anything else is left alone. |
| `truncate:40` | Cut to this many characters, ending with `…` when something was cut. |
| `default:—` | Use this text when the value is empty, which is what an unset location or a field an API left out expands to. |
| `compass` | A bearing in degrees as a 16-point compass name, N through NNW. |
| `arrow` | A bearing in degrees as an arrow, pointing the way its compass name reads: 0° is ↑, 45° is ↗. |
| `weather` | A condition description — "light rain", "broken clouds", "thunderstorm" — as one emoji. Reads the words, so it works with any API that describes conditions in English. |
| `clock` | A unix timestamp — or a 24-hour time like `{time}` — as a local wall-clock time, `6:12 AM`. Seconds since the epoch is how most weather APIs report sunrise and sunset. |
| `moon` | The moon phase as an emoji, 🌑 through 🌘. Takes a date, a timestamp, a 0–1 phase from an API, or a phase name — `{date\|moon}` needs no API at all. |
| `fahrenheit` | A temperature in °C as °F, for answering a reader who thinks in them. Fetch in metric and convert, rather than fetching twice. |
| `mph` | A speed in metres per second as miles per hour, the companion to `fahrenheit`. |
| `inches` | A depth in millimetres as inches, for rain and snow in the same report. |
| `prefix:, ` | Put this text in front of the value, but only when there is a value. For an optional field that needs a separator — a state that not every country has. |

Filters run on the resolved value and **before** any escaping, so a
percent-encoded URL or a JSON body still escapes whatever the chain produced.

## Limits

| Key | |
| --- | --- |
| `cooldown: 60s` | Minimum gap between firings. Default 60s. |
| `per_node: true` | Apply the cooldown separately per sending node, so one chatty node cannot mute the script for everyone. Default `true`. |
| `max_per_hour: 6` | Hard ceiling on firings per rolling hour. Default 6. |
| *(global budget)* | **30 transmissions per hour across every script together.** Not settable from a script file — it is the ceiling a mistaken pattern cannot raise. |

Scripts never answer your own node, never answer a node you have ignored, and a
message a script sent can never trigger another script — one hop of automation,
always.

## Values

| Form | |
| --- | --- |
| `30s` `5m` `4h` `1d` | Durations. A bare number means seconds. |
| `30mi` `50km` `500m` | Distances. A bare number means metres. |
| `"08:00"` | Times are 24-hour and local. **Always quote them.** |
| `!a1b2c3d4` | Node ids, as shown in the Nodes table. |
| `mode: single` | What a re-trigger does while a `delay:` is in flight. Also `restart`, `queued`. |
| `alias: My script` | Name shown in the list. Defaults to the file name. |

## Running

| | |
| --- | --- |
| **Run scripts** | Master switch, off by default. Until it is on, nothing fires however many scripts are enabled. |
| **Dry run** | Everything is evaluated and logged, but nothing is transmitted. Limits are still consumed, so the log shows exactly what would have happened. |
| **The log** | Every firing, every skipped action and every refusal, prefixed `scripts:`. |
| **Reloading** | Saving, enabling, reordering or deleting a script reloads the engine straight away — and clears every cooldown, so an edited script can be tested at once. |
| **`every:` on startup** | A scheduled trigger first fires one interval after scripts load, never the instant they do — otherwise every enabled beacon would transmit at once. |
| **Scheduled triggers** | A timer event has no sender, so conditions asking about one (`scope`, `from`, `snr_above`, `hops_below`, `favorite`, `has_key`) never hold, and `reply:`/`react:` are skipped. Only `between:` is useful on a schedule. |
| **`new_node:` timing** | A first sighting arrives *before* the node's name does. A greeting using `{from.long}` wants a `delay:` of 30s or so in front of it. |

## In the editor

| | |
| --- | --- |
| **Enter** | Keeps your indentation, indents after a `key:`, and starts the next `- ` in a list. |
| **Tab / Shift+Tab** | Indents or outdents by two spaces. YAML forbids tab characters, so pasted tabs are converted. |
| **Save** | Blocked while the script has errors — an unparseable file would be a script that silently never runs. |
| **Click a problem** | Selects the line it came from. |
| **Warnings** | Do not block saving. They flag things that parse but probably are not what you meant. |
| **Suggestions** | A list of what this node already knows appears while you type a `to:`, `from:`, `not_from:`, `channel:` or `credential:` value — your configured channels, the nodes you have heard most recently, and your stored credentials. **Ctrl+Space** asks for it, **Enter**/**Tab** accepts, **Esc** closes. |
| **Node names** | A node id is inserted quoted, since a bare `!a1b2c3d4` opens a YAML tag and the file stops parsing, and the node's name goes in after it as a comment. Eight hex digits say nothing about whose radio they are six months later. |

---

Related: [[Automation Scripts]] · [[Feed Syncs]]
