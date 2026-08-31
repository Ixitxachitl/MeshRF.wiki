# Automation Scripts

MeshRF can answer messages and transmit on a schedule, driven by YAML files in
its scripts folder — one file per script. The shape follows Home Assistant's
automations: a list of **triggers**, **conditions** that all have to hold, and a
sequence of **actions**. The vocabulary is closed and there is no expression
language.

The full key-by-key reference is [[Script Reference]]. This page is how to get
started and what the safety rails are.

## Where scripts live

| | |
| --- | --- |
| Windows | `%APPDATA%\MeshRF\scripts` |
| Linux | `~/.config/MeshRF/scripts` |
| macOS | `~/Library/Application Support/MeshRF/scripts` |

The Scripts window's **Open folder** button takes you there, and **Reload** picks
up anything dropped in.

The sample scripts are written into that folder the first time MeshRF runs, so
there is nothing to copy in. **Every sample ships `enabled: false`**, so nothing
starts transmitting because it was installed. Installation happens once: a folder
that already has scripts in it is left alone, and a sample you delete stays
deleted.

## A complete script

```yaml
enabled: true
alias: Answer !ping with a signal report

trigger:
  - command: ping

condition:
  - scope: direct
  - snr_above: -12

action:
  - reply: "pong — {snr} dB over {hops} hops"

limits:
  cooldown: 60s
  max_per_hour: 6
```

Only `trigger:` and `action:` are required. Comments are preserved when you
save — the enable checkbox edits just the `enabled:` line and leaves the rest of
your file alone.

## The Scripts window

Open it with the **Scripts** button in the My Node row.

![The Scripts window](shot-scripts.png)

The master **Run scripts** switch and **Dry run** sit at the top, next to a
running count of how many scripts are armed and how many times they have fired
in the last hour. The list beneath runs top to bottom; the arrows reorder it and
each checkbox arms one script. **Reload**, **Open folder**, **Credentials** and
**Help** are along the top right. Double-clicking a script opens it in the
editor pane on the right.

- Every script listed in execution order, each with an **enable** toggle.
- An embedded **editor** that refuses to save a script it cannot parse, reporting
  the line and column and suggesting the key you probably meant.
- **Credentials** — API keys, stored outside your scripts.
- **Help** — the full vocabulary, always matching the version you are running.
- **Run scripts** — the master switch.
- **Dry run**.

### Run scripts

The master switch, **off by default**. Until it is on, nothing fires however many
scripts are enabled.

### Dry run

Everything is evaluated and logged, but **nothing is transmitted**. Limits are
still consumed, so the log shows exactly what would have happened.

**Turn this on before you enable anything.** You can watch a script fire, see the
request it made and the values it read, and correct it without putting a single
frame on the air. It is the difference between debugging a script and debugging a
script in public.

Dry run still performs `GET` requests — a read changes nothing, and seeing the
real answer is most of the point — but skips `POST` and `PUT`.

## Samples

| Script | Needs | What it does |
| --- | --- | --- |
| `ping.yaml` | nothing | Answers `!ping` with a signal report. |
| `quick-ping.yaml` | nothing | Adds a **Ping** button to the Quick send bar that sends `!ping` wherever you point it. |
| `test-hops.yaml` | a channel named Test | Answers anything saying "test" there with a keycap emoji for the hop count. |
| `sos.yaml` | one node id | Relays `!sos` to an operator by DM, with a marker at the sender's last position, wherever the call came from. |
| `ask-chatgpt.yaml` | OpenAI key | Answers `!ask <question>` from the chat completions API. |
| `weather.yaml` | OpenWeather key | Answers `!wx` with a report for where the sender is, or for a postcode or place they name. |
| `lightning-sync.yaml` | Xweather id + secret | Mirrors recent nearby strikes as point markers, retiring each as it ages out. |
| `wildfire-sync.yaml` | nothing | Mirrors every nearby Watch Duty fire, keeping markers in step as they change and retiring them when they go out. |

The last two are [[Feed Syncs]] rather than scripts.

`sos.yaml` is the one to read for **answering somewhere other than where the
trigger arrived**: it acknowledges the call on the channel it came in on, relays
it to an operator by DM, and drops a marker at the sender's last known position
addressed to that same operator. See [[Script Reference]] for the
`to:`/`channel:` pair all three use.

**Start with `ping.yaml`.** It needs no account and no network, so if it answers,
the engine is armed and working — and anything that goes wrong afterwards is the
script or the API, not the setup.

Source for all of them is in
[samples/scripts/](https://github.com/Ixitxachitl/MeshRF/tree/main/samples/scripts).

## Calling a REST API

Fetching and sending are two steps. That is what lets a script shape the answer
into a sentence, combine results from more than one endpoint, or send the answer
somewhere other than back to the asker.

```yaml
trigger:
  - command: wx

action:
  - http:
      url: "https://api.example.com/v1/current?q={args}"
      credential: weather      # names a key stored in the app, not here
      json: current.temp_c     # dotted path into the JSON response
      save_as: temp            # becomes {http.temp}
  - reply: "{args}: {http.temp}°C"
```

Conditions are settled before any action runs, so acting on what a fetch
*returned* needs `require:`, which stops the sequence unless a value holds:

```yaml
trigger:
  - every: 10m

action:
  - http:
      url: "https://api.example.com/lightning?p={my.lat},{my.lon}&radius=30mi"
      credential: [api-id, api-secret]   # one name, or several
      optional: true                     # an empty answer is normal here
      json:                              # several values, one response
        lat: response[0].loc.lat
        lon: response[0].loc.long
  - require:
      value: "{http.lat}"
      not_empty: true
  - waypoint:
      lat: "{http.lat}"
      lon: "{http.lon}"
      name: "Lightning"
      radius: 30mi
      expires: 1h
      notify_on_enter: true
```

`{my.lat}` and `{my.lon}` carry this node's home location, so a location-shaped
question needs no coordinates pasted into it.

### Working out an API's JSON paths

The paths are the fiddliest thing to get right, and the fastest way to get them
right is to look:

1. Delete the `json:` block from the `http:` action.
2. With **Dry run** on, trigger the script.
3. The log prints the whole response as `{http.body}`.
4. Read the field names off it, and put the paths back.

### Request safety

- Placeholders inside a `url:` are **percent-encoded**; inside a JSON `body:`
  they are **JSON-escaped**. A received message cannot rewrite the request.
- Responses are capped at 64 KB, stripped of control characters, collapsed onto
  one line, then clamped to the payload size. A response is somebody else's data
  about to go out on a shared channel.
- A failed fetch **skips the rest of the script** rather than broadcasting a
  half-formed sentence.

## Credentials

API keys never live in a script file. A script **names** a credential; the value
is stored under the Scripts window's **Credentials** button, protected at rest
alongside the MQTT password.

A credential can be attached as a bearer token, a named header, or a query
parameter. An API issuing an id *and* a secret is **one credential, not two** —
fill in the second parameter and value on the same entry.

A script can never read a credential's value, so it cannot broadcast it, and keys
are never written to the log.

## Safety rails

Airtime is shared with every other node in range, so a script that answers too
eagerly is antisocial rather than merely noisy. Some of these are not settable
from a script file at all:

- The master switch is **off** until you turn it on.
- Scripts **never** answer your own node, or a node you have ignored.
- A message a script sent can **never** trigger another script — one hop of
  automation, always.
- Each script has a **cooldown** (60s default, applied per sending node) and an
  **hourly cap** (6 default).
- A **global budget of 30 transmissions per hour** applies across every script
  together. A script file cannot raise it.
- Scripted messages go out through the same path as ones you type, so they
  observe the duty cycle, the licensed-mode block on encrypted channels, and
  MQTT uplink identically.

A fetch transmits nothing, so it doesn't count against the budget. The reply that
follows it does.

## The log

Every firing, every skipped action and every refusal is written to the main
window's log, prefixed `scripts:`. See [[Spectrum and Diagnostics]].

Saving, enabling, reordering or deleting a script reloads the engine straight
away. **Reloading also clears every cooldown**, so an edited script can be
tested at once.

---

Next: [[Script Reference]] for every key, or [[Feed Syncs]] for mirroring an
external list onto the map.
