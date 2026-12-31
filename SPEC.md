# Lane Status Surface RFC

| | |
|---|---|
| **Status** | Draft for discussion |
| **Version** | 0.1 |
| **Created** | 2026-10-27 |
| **Authors** | Preston Brown (HelixScreen) |
| **Discussion** | Pull request and Discussions in this repository |
| **Detail** | [REFERENCE.md](REFERENCE.md): the `afc` and `lane_data` field tables, command mappings, the Happy Hare bridge, the spool-tracker survey, and a source for every claim |

"Lane Status Surface" is a working name. Nothing here is endorsed yet by the AFC, Happy Hare,
Moonraker, Mainsail, Fluidd or OrcaSlicer projects; this RFC exists to get their input. The
key words MUST, SHOULD and MAY are used as in RFC 2119.

## Summary

A small, shared way for Klipper filament systems to publish what is loaded in each lane, so that
web UIs, touchscreens and slicers can all read it. It keeps today's Mainsail and Fluidd panels
working, tells consumers whether real hardware is behind the data, and gives OrcaSlicer enough to
pick the right filament profile for each lane.

## Motivation

Multi-material printers keep lane state in many different shapes, and nothing outside the
vendor's own screen can see what is loaded. The web UIs understand two systems, AFC and Happy
Hare, so firmware modders impersonate AFC: paxx (Snapmaker U1) and Z-Mod (Flashforge AD5X and
Creator 5 Pro, its built-in `zmod_afc`) each ship a module that reverse-engineers the Mainsail and Fluidd panels. They disagree with each
other and with AFC, and a screen can't tell them from real hardware without guessing.

Slicers get little. OrcaSlicer 2.5.2, the current release, reads six fields from Moonraker's
`lane_data` namespace, and since 2.5.0 can match an exact filament preset from a `filament_id`
there. Its own docs say "the schema is not standardized across the Klipper ecosystem." It writes
nothing back.

This RFC writes down the contract those modules never had:

- one surface any filament system can publish and any UI, screen or slicer can read;
- today's Mainsail and Fluidd panels keep working unchanged;
- a producer says whether it drives hardware or only reports it, and refuses what it can't do;
- enough per-lane data for a slicer to pick the right profile and map tools.

Not in scope: replacing AFC or Happy Hare, or driving hardware the producer doesn't own.

## Specification

### 1. Two halves

| Half | Where | Read by | Changes |
|---|---|---|---|
| Live state: presence, active lane, errors | Klipper printer objects | UIs and screens (subscribe) | constantly |
| Filament identity: profile, temps, spool, tags | Moonraker database, namespace `lane_data` | slicers (poll over HTTP) | when a spool changes |

Both are needed: UIs read only Klipper objects, and Moonraker cannot add Klipper objects. A
producer is therefore a small Klipper module plus a `lane_data` writer.

### 2. Live state

#### 2.1 `lane_status`

Every producer MUST publish a Klipper object named `lane_status`:

| Key | Type | Meaning |
|---|---|---|
| `spec_version` | string | `"0.1"` |
| `producer` | object | `{name, version, url}` |
| `kind` | string | `status_only` (reports another system) or `controller` (drives the hardware) |
| `wraps` | string or null | For `status_only`: the native system read, e.g. `zmod_ifs`, `snapmaker_u1` |
| `capabilities` | list | Commands actually implemented (section 3); empty for status-only |
| `automap` | string | How the producer maps slicer tools to lanes by itself at print start: `none`, `filament_name`, `material`, `closest_color` or `color` (Happy Hare's AUTOMAP strategies, less `spool_id`, which Happy Hare lists but rejects as not yet supported) |
| `compat_profiles` | list | Extra surfaces published: `afc`, `slicer` |
| `units`, `lanes` | lists | Names; lanes in display order |
| `current_lane` | string or null | Lane feeding the active extruder |
| `switches_active_spool` | bool | Whether switching Moonraker's active spool as the feeding lane changes is this producer's job on the machine (section 6.3) |
| `state` | string | `Idle`, `Loading`, `Unloading`, `Ejecting`, `Error`, ... (AFC's words, capitalized; the full list is REFERENCE.md Part A §4.1). A tool changer SHOULD use `ToolSwap` for a whole change, or `ToolDock` and `ToolPickup` for its halves, and SHOULD NOT report a change as `Loading` or `Unloading` |
| `error` | object | `{active, message, type}` |

**One producer per machine, including stacked systems.** A machine has one `lane_status`
object, so when one system feeds another, only one of them publishes it, and each decides at
config load. When a filament system feeds a tool changer (AFC lanes into INDX tools, say), the
filament system publishes and the tool changer does not. The filament system names each lane's
tool in its records' `tool` field (REFERENCE.md Part B §7).

#### 2.2 Rules for every object

- **Every key from the first status.** A producer MUST return every key it will ever return
  from its first `get_status()`, with `null` for unknown. Klipper fixes a subscription's field
  list at its first query, so a key that appears later is missed until something re-subscribes.
- **Register early.** Objects SHOULD exist before `klippy:ready`; UIs read the object list once.
- **Lane names** match `[A-Za-z0-9_]+` and are unique. Colors are `#RRGGBB`.

#### 2.3 Compatibility profile `afc`

This is a transition profile. Mainsail and Fluidd draw their filament panel when a Klipper
object named `AFC` exists, and they do not read `lane_status` yet. Until they do, a
producer that wants those panels MAY publish `AFC`, one `AFC_unit <unit>` per unit and one
`AFC_lane <lane>` per lane. These names are a wire format the UIs require, not a brand; the
producer's own name, config and docs MUST NOT present it as AFC.

Outside those object and command names, a component that is not AFC, producer or not, MUST NOT use "AFC" in its
module name, config section, package name or UI strings. Producers whose names already contain
it, such as Z-Mod's `zmod_afc` and paxx's AFC-Lite, MAY keep them for a transition so that existing user
configs keep working. Such a producer SHOULD move to a name without "AFC": publish under the new
name, accept the old config section as a deprecated alias for at least one release, and say
plainly in its docs that it is not AFC.

A status-only producer of this profile:

- MUST NOT publish `AFC` when one already exists;
- MUST report empty `extruders`, `hubs` and `buffers`, use unit type `unit`, and never publish
  `AFC_extruder`, `AFC_hub`, `AFC_buffer` or `AFC_stepper`;
- MUST send `current_state` capitalized (`Idle`, not `idle`);
- MUST report `weight` greater than 0 (a configurable default if unmeasured). Otherwise the
  panels' lane edit keeps Save disabled until the user types a weight, and a producer that
  refuses `SET_WEIGHT` then ends every such save in an error;
- SHOULD add `"lane_status_kind": "status_only"` to `AFC` (section 4).

A producer of this profile SHOULD let the user turn it off. Once current Mainsail and Fluidd
read `lane_status` directly, a status-only producer SHOULD stop publishing the profile by
default, and a later version of this RFC will deprecate it. Dropping it removes the panel
buttons a status-only producer must refuse (section 3), and the reports AFC's maintainers get
about modules that are not theirs.

Field tables: REFERENCE.md, Part A §5.

#### 2.4 Tag readers

A producer with NFC or RFID readers MAY add `tags` to `lane_status`, every key present from the
first status (section 2.2):

| Key | Type | Meaning |
|---|---|---|
| `tags.readers` | object | Reader name to `{type, alive, lanes}`: `type` is the chip (`rc522`, `pn532`, `pn5180`, `pn7160`, ...), `alive` whether it answers, `lanes` the lanes it serves. One reader MAY serve several lanes; a shared reader the user holds tags up to serves none |
| `tags.lanes` | object | Lane to `{present, uid}`: whether a tag is on that lane's reader now, and the UID last read there (`null` if none) |
| `tags.pending` | object or null | A tag read on a shared reader and not yet assigned to a lane: `{uid, spool}`, with `spool` as in section 6, or `null` |

This is live state only. Once a tag is tied to a lane, its identity goes in the record's `tag`
(section 6). Where two lanes share one reader, both report what that reader sees, so a consumer
cannot tell which of the two lanes a tag is on. Happy Hare 4's per-gate and shared readers are
the model (REFERENCE.md Part B §7a).

A tag reader that is not the producer MAY publish the same `tags` object in a Klipper object of
its own named `lane_tags <name>`, with lanes named as the producer names them. Consumers find it
by that prefix. Since Klipper commands are global, the object also names its own commands for
settling a pending tag. Its keys, every one present from the first status (section 2.2):

| Key | Type | Meaning |
|---|---|---|
| `spec_version` | string | `"0.1"` |
| `version` | string | The reader module's own version |
| `tags` | object | The same object as `lane_status.tags` above, read the same way |
| `assign` | string | The command that ties the pending tag to a lane; it takes `LANE=` with the producer's lane name |
| `cancel` | string | The command that dismisses the pending tag |
| `switches_active_spool` | bool | Whether switching Moonraker's active spool as the feeding lane changes is this reader module's job on the machine (section 6.3) |

A reader entry in `tags.readers`, here or in `lane_status`, MAY add `port`: where the reader is
attached (a serial or USB path), or `null`. For example, a single shared reader with a tag
waiting:

```json
{"spec_version": "0.1", "version": "0.5.0",
 "tags": {"readers": {"ff_nfc": {"type": "pn532", "alive": true, "lanes": [],
                                 "port": "/dev/ttyUSB0"}},
          "lanes": {},
          "pending": {"uid": "04A1B2C3D4E5F6",
                      "spool": {"tracker": "spoolman", "id": "12"}}},
 "assign": "NFC_ASSIGN", "cancel": "NFC_CANCEL"}
```

#### 2.5 Filament box environment

A producer whose units heat or monitor their filament MAY add `environment` to `lane_status`,
every key present from the first status (section 2.2):

| Key | Type | Meaning |
|---|---|---|
| `environment.units` | object | Unit to `{heater, sensor}`: the Klipper object names of the unit's heater and of its temperature or humidity sensor, each `null` if it has none |
| `environment.lanes` | object | Lane to `{drying, heater}`: `drying` is `""` (none), `queued`, `active`, `complete` or `canceled`; `heater` is the lane's own heater object when the unit heats lanes separately, else `null` |

Temperatures, targets and humidity are not copied here: a consumer reads them from the named
objects, which already publish them. A unit that dries all its lanes at once reports the same
`drying` state for each. Happy Hare 4 is the model (REFERENCE.md Part B.I, C).

### 3. Commands

A producer lists each command it implements in `capabilities`. The commands, with their AFC and
Happy Hare spellings and what each existing module maps them to, are in REFERENCE.md Part A
§6.2 and Part B §7a.

- **Never fail silently.** Klipper answers an unregistered command with an info line and no
  error, and the script carries on, so a missing command is a silent no-op. A producer of the
  `afc` profile MUST register the lane and dialog commands the panels send (REFERENCE.md Part A
  §6.3 C1 lists them). One it doesn't implement MUST raise
  `<COMMAND> is not supported by <producer> on <wraps>: <reason>`.
- **Never shadow.** A producer MUST NOT register a command name that already exists.
- **Safe by default.** Load, unload and eject MUST refuse during a print unless the native
  system supports it.

### 4. Telling a status-only producer from real hardware

A consumer reads `lane_status.kind`. If it is `status_only` and the consumer has its own backend
for `wraps`, it SHOULD use that backend. A consumer that reads only `AFC` looks for
`lane_status_kind`; real AFC never sends it, so absent means real hardware. Guessing from which
other objects are present stays only as a fallback for producers that predate this RFC.

### 5. Slicer data: `lane_data`

`lane_data` is the Moonraker database namespace OrcaSlicer reads. The name comes from Moonraker
PR #1022 (jimmyjon711), which proposed a `lane_data` component as "a common API for filament
changers", with a documented field table. Moonraker's maintainer suggested the database
instead, and the PR is still open, so writers have no published schema; OrcaSlicer documents
only the fields its reader takes. This section proposes one, building on that table and on
OrcaSlicer's reader.

- **One writer per machine.** A producer MUST set `writer` and MUST NOT overwrite records another
  live producer wrote.
- **Passive sources hand data to the producer.** A component that is not the producer and does
  not talk to the user, such as a tag reader or a spool-tracker sync, SHOULD pass what it learns
  to the producer, for example through a command the producer lists in `capabilities`, instead
  of writing `lane_data` itself. It SHOULD write records only when the machine has no producer.
- **Interactive clients edit through the producer.** A client where the user edits a lane, such
  as a touchscreen or a web UI, SHOULD send edits through the producer's own commands when the
  machine has one (AFC's and Happy Hare's, for example). When the filament system publishes no
  lane surface at all, the client MAY act as the producer to fill that gap. It then sets
  `writer` to its own name and follows every `lane_data` rule in this section and section 6.
  It cannot publish `lane_status`, which needs a Klipper module.
- **Yield to a producer.** A component writing because no producer is present MUST NOT
  overwrite a record another producer wrote, and SHOULD stop writing once a producer appears
  (a `lane_status` object, or records whose `writer` names another producer).
- **One record per lane**, kept in step with the loaded spool. An empty lane keeps its keys, with
  `null` values.
- **Identity follows the spool, not presence.** A lane with a spool assigned keeps its identity
  fields (`material`, `color`, `name`, `vendor_name`, temperatures, `spool_id`) whatever `loaded`
  says. A writer MUST NOT blank them because it cannot tell whether filament is present: a gate
  not yet checked since power-on still holds the spool the user put there. Only a lane with no
  spool assigned has `null` identity.
- **Ignore the key.** Writers disagree (`lane0`, `lane1`, `T0`, `"0"`); consumers MUST read
  `lane`.

| Field | Type | Req | Meaning |
|---|---|---|---|
| `lane` | string (int) | MUST | Slot index the slicer lays out. PR #1022's table described it as a tool mapping (`T0`); REFERENCE.md Part B §7 reconciles the two |
| `material` | string | MUST | Matchable type, e.g. `PLA`, `PETG-CF` |
| `color` | `#RRGGBB` | MUST if loaded | |
| `nozzle_temp`, `bed_temp` | int, C | SHOULD | |
| `filament_id` | string | SHOULD | OrcaSlicer's filament id, its preset match key. It names a filament product, not a preset: every per-printer variant of a product, and every user preset derived from one, inherits the product's id. Copy the exact id from Orca's filament library when the spool is in it; otherwise MAY mint one. A producer MUST NOT write an id that more than one product carries, and MUST NOT use it to select a particular preset (that is `slicer_preset`). A lane linked to a Spoolman spool takes it from the filament's `orca_filament_id` extra (section 6). A producer MUST NOT write a Bambu `GF*` code here: OrcaSlicer translates those only for Bambu printers, so on this path they never match. It MAY translate one first through Orca's `resources/printers/bambu_filament_ids.json`. REFERENCE.md Part B §3 and §7. A numeric value means a Spoolman id (Happy Hare's usage) |
| `lss_version`, `writer` | string | MUST | `"0.1"`; producer name |
| `lane_name` | string | MUST | Joins the record to `lane_status` |
| `loaded` | bool or null | MUST | Explicit presence; `null` when the producer cannot tell, such as a gate not yet checked since power-on |
| `extruder_index` | int or null | SHOULD | 0-based Klipper `[extruder]` the lane feeds. On a tool changer where several tools share one `[extruder]`, it is `null` and the record's `tool` names the lane's tool (`"T3"`); a tool changer with an `[extruderN]` per tool gives the real index |
| `vendor_name`, `name` | string | SHOULD | Manufacturer and product name (Happy Hare's keys) |
| `spool_id` | int or null | SHOULD | Spoolman spool |

The first five rows (six fields) are what OrcaSlicer reads in 2.5.0 through 2.5.2; 2.4.x reads
the same fields except `filament_id`. Optional fields (multi-color,
temperature ranges, weights, pressure advance, tags) are in REFERENCE.md Part B §7.

**Writes from a slicer** are G-code through Moonraker, and only commands in `capabilities`:

- map tools before the print: `SET_MAP LANE=<lane> MAP=T<n>` per tool (Happy Hare:
  `MMU_TTG_MAP`), all before the print starts;
- or no write at all: the producer reads Moonraker's per-file metadata (`referenced_tools`,
  `filament_colors`, `filament_type`, `filament_name`) at print start and maps by its `automap`
  strategy.

### 6. Spools and trackers

A lane points at a spool; it does not copy a tracker's data model.

- **Reference, don't model.** A record MAY carry `spool: {tracker, id}`, where `tracker` is a
  short name (`spoolman`, `filaman`, `simplyprint`, ...) and `id` is that tracker's spool id as a
  string (REFERENCE.md Part B §7). `spool_id` stays for Spoolman compatibility; when
  `spool.tracker` is `spoolman`, the two MUST agree.
- **The tracker wins on identity; the producer wins on presence.** When a lane references a
  spool, the producer SHOULD copy the tracker's identity fields into the record (`material`,
  `color`, `vendor_name`, `name`, temperatures, weights), as AFC does today. Only the producer
  sets `loaded`.
- **The slicer id lives on the tracker's filament.** In Spoolman, OrcaSlicer's `filament_id` is
  a filament extra field with the key `orca_filament_id`, the key spoolman-lane-sync already
  uses. It goes on the filament, not the spool, because the id names a product. Spoolman stores
  extra values JSON-encoded, so the text field holds `"\"OFDSrzZ8\""`.
  - A producer whose lane references a Spoolman spool SHOULD copy the filament's
    `orca_filament_id` into `filament_id`. It takes precedence over an id the producer derives
    on its own, such as from a built-in catalog, because the tracker wins on identity.
  - A producer that knows a lane's id from another source MAY write it back to an empty
    `orca_filament_id`, creating the extra field definition if it is missing (Happy Hare does
    the same for its own extras). It MUST NOT overwrite a non-empty value.
  - The rules on `filament_id` in section 5 apply to the extra as well: a string id naming one
    product, never a `GF*` code passed through untranslated.
- **Tracker internals stay outside this RFC.** Anything tracker-specific copied into a record
  MUST be vendor-prefixed (section 7).
- **Tags are physical identity.** An NFC/RFID reading goes in `tag` (`{format, uid, data}`). A
  tag MAY resolve to a tracker spool, for example through Spoolman's tag table. Where a tag and
  the tracker disagree, the tracker wins, because the user edited it after the tag was written.

The trackers, lane-to-tracker links and tag formats in use today are surveyed in REFERENCE.md
Part C.

#### 6.1 Local spool records

A printer without Spoolman keeps its spools in one local spool registry (section 6.2), whose
tracker name is `local` whichever program owns it. The registry holds each spool as a local
spool record, so a consumer shows local and Spoolman spools with one view. The record takes the
field names, units and nesting of Spoolman's spool object
(`GET /api/v1/spool/{id}`, Spoolman 0.27), with three differences: `id` is a string,
`filament.orca_filament_id` and `filament.pressure_advance` are plain fields instead of
JSON-encoded extras, and `filament.pressure_advance_nozzle_mm`,
`filament.pressure_advance_nozzle_high_flow`, `last_lane`, `exported` and `updated` are added.
The registry's owner is the only writer. Consumers change a record through the owner's own
interface, never by writing its storage.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | The `id` a lane's `spool` ref carries with tracker `local`: digits, never reused |
| `registered` | string, ISO 8601 UTC | yes | When the spool was added |
| `first_used`, `last_used` | string or null | no | ISO 8601 UTC |
| `initial_weight` | number or null, g | no | Net filament on the spool when added |
| `spool_weight` | number or null, g | no | Empty spool |
| `used_weight` | number, g | yes | Filament taken off the spool |
| `location`, `lot_nr`, `comment` | string or null | no | |
| `archived` | bool | yes | |
| `tags` | list | yes, may be empty | `{uid, format}` per physical tag: `uid` uppercase hex without separators, `format` as in a lane record's `tag` |
| `last_lane` | string or null | no | Name of the lane that last held the spool. History only; the lane records say what is loaded now |
| `exported` | `{tracker, id}` or null | no | The spool this record became in another tracker (Export to Spoolman, below) |
| `updated` | string, ISO 8601 UTC | yes | Last change to the record |
| `filament.name`, `filament.material` | string or null | no | |
| `filament.density` | number, g/cm³ | yes | |
| `filament.diameter` | number, mm | yes | |
| `filament.weight` | number or null, g | no | Net filament of a full spool of this product |
| `filament.spool_weight` | number or null, g | no | |
| `filament.color_hex` | string or null | no | `RRGGBB`, optionally `AA`, no `#` (Spoolman's form) |
| `filament.multi_color_hexes` | string or null | no | Comma-separated, as `color_hex` |
| `filament.multi_color_direction` | string or null | no | `coaxial` or `longitudinal`; set only with `multi_color_hexes` |
| `filament.settings_extruder_temp`, `filament.settings_bed_temp` | int or null, °C | no | |
| `filament.orca_filament_id` | string or null | no | Section 6's slicer id, as a plain string |
| `filament.pressure_advance` | number or null, s | no | Klipper's linear pressure advance K for the product on this printer, 4 decimals; a value outside 0 to 2 is unset |
| `filament.pressure_advance_nozzle_mm` | number or null, mm | no | Nozzle diameter the K was found with; null when unknown |
| `filament.pressure_advance_nozzle_high_flow` | bool or null | no | Whether that nozzle was high-flow; null when unknown |
| `filament.vendor` | object or null | no | null when the maker is unknown |
| `filament.vendor.name` | string | with `vendor` | |
| `filament.vendor.empty_spool_weight` | number or null, g | no | |

Remaining filament is `initial_weight - used_weight`, or `filament.weight - used_weight` when
`initial_weight` is null, never below 0, and unknown when both are null; this is Spoolman's
rule. The record does not store it, so it cannot disagree with `used_weight`. Anything else an
owner keeps in a record is vendor-prefixed (section 7).

**Export to Spoolman.** The owner maps each record as below. It then sets `exported` to
`{"tracker": "spoolman", "id": "<new id>"}` and `archived` to true, and keeps the record.

- A record with `exported` set is never exported again, so an interrupted export can be rerun.
  Before it creates a spool, the owner looks the record's tags up in Spoolman and uses the spool
  that already holds one of them.
- Whoever writes a lane's record replaces a `spool` ref to an exported spool with its `exported`
  ref, and sets `spool_id`.

| Record | Spoolman |
|---|---|
| `filament.vendor` | The vendor with that `name`, else a new one with `name`, `empty_spool_weight` |
| `filament` | The filament of that vendor with the same `name`, `material` and `color_hex`, else a new one with every `filament.*` field above |
| `filament.orca_filament_id` | Filament extra `orca_filament_id`, JSON-encoded (section 6); never over a non-empty value |
| `filament.pressure_advance` | The filament extra where the owner keeps this printer's K for that nozzle, else filament extra `pressure_advance`; JSON-encoded, never over a non-empty value. A K differs between printers, and `pressure_advance` is one value for all of them |
| `first_used`, `last_used`, `initial_weight`, `spool_weight`, `used_weight`, `location`, `lot_nr`, `comment`, `archived` | The new spool's fields of the same names |
| `tags` | `POST /api/v1/spool/{id}/tag` per tag, `{uid, format}` (Spoolman 0.27.0 and later) |
| `id`, `registered`, `last_lane`, `exported`, `updated` | Not exported. Spoolman sets `registered` itself when it creates the spool |

#### 6.2 Local spool registry

One registry per printer, in Moonraker's database, for printers without Spoolman.

**Storage.** Namespace `local_spools`. Keys hold no `.`, which Moonraker reads as a nested path.

| Key | Value |
|---|---|
| `meta` | `{"format": "1.0", "owner": string, "next_id": int, "revision": int}` |
| `lanes` | Lane name to spool id, for each lane whose spool the owner was told: `{"lane1": "3"}` |
| `spool_<id>` | One local spool record (section 6.1) |

**Owner.** Exactly one program writes the namespace: the one `meta.owner` names.

- A program becomes owner by itself only when there is no `meta` and no `spool_` key. Otherwise
  it takes over only when the user says so, and then it changes `owner` and nothing else. Ids and
  lane refs stay valid.
- A registry with no `owner`, or with `spool_` keys and no `meta`, belongs to lanetag-klipper:
  its 0.15.0 stores spools without `format` and `owner`. No other program treats it as free.
  lanetag-klipper takes it as format 1.0 and adds both keys before its first other write. It also
  raises `next_id` above the highest id in use, and changes no record for it. An absent `lanes`
  is an empty one, and an absent optional field of a record is null.
- `format` is `<major>.<minor>`. A program that does not know the major neither writes nor
  deducts. Keys it does not know, in a major it does know, are kept when it writes a record back.
- The owner writes nothing until it has read the namespace. A failed read is not an empty
  registry: starting over would hand out used ids.
- Each write is one key, so a crash can land between two. The owner writes `meta` with the new
  `next_id` before a new record, writes a changed record before `meta.revision`, and raises
  `revision` by one when it starts.
- Any client can write to the database. Readers and the owner check what they read: numbers
  finite and not negative, `density` and `diameter` above 0, and strings of at most 256 bytes
  (`comment` 1024) without control characters. A record that fails is skipped and left in place.

**Spoolman.** When Moonraker has a `[spoolman]` section, the registry is read-only except for
export, deducts nothing and answers no tag lookup. What counts is the section, not whether the
server answers, so an outage never switches trackers. If the section goes away, the records that
were not exported are in use again.

**Tags.** A UID is in at most one record; linking it to another spool moves it. A lookup skips
archived spools, and a new spool takes the UID from an archived one. So a sticker moved to a new
spool does not bring the old one back. A 4-byte UID that starts with `08` is random on every
read (ISO/IEC 14443-3) and is never stored.

**A new spool** made from a tag takes the weight the tag states as `initial_weight` and
`filament.weight`, and `used_weight` is 0. A tag that states both a full and a remaining weight
gives `filament.weight` and `initial_weight` in turn. `density` comes from the material, 1.24
when that is unknown; `diameter` defaults to 1.75. A tag that is already in a record changes
nothing in it: what the user or deduction wrote wins over the tag.

**Correcting the weight.** A client sends what is left, or what the spool weighs, and the owner
does the arithmetic, so no client computes from a `used_weight` that is already out of date.

- *Remaining* `r`: `used_weight` becomes the full weight minus `r`, where full is
  `initial_weight`, else `filament.weight`. With no full weight, or with `r` above it,
  `initial_weight` becomes `r` and `used_weight` 0.
- *Gross* `g`: the same with `r = g - empty`, never below 0. Empty is the first that is set of
  `spool_weight`, `filament.spool_weight` and `filament.vendor.empty_spool_weight`. With none
  set, the call is refused: a guess would be saved as a measurement.

Deduction goes on from the new value; filament counted before the correction but not yet written
is dropped.

**Deduction.** Only the owner deducts, always, whether or not a print runs.

- It charges the spool in the feeding lane. A lane record with a `spool` key decides, null
  included; for a lane without that key, `lanes` does. With no lane known or no local spool in
  it, nothing is charged.
- It charges the rise of the extruder position above its highest value since the spool began to
  feed, as Moonraker's `[spoolman]` does, so a retraction and its return are not charged.
  Grams are `mm * pi * (diameter / 2)^2 * density / 1000`.
- It writes at most once a minute per spool, and also when the spool stops feeding, when a print
  ends and at shutdown where it can. `used_weight` may pass the full weight. A spool at 0 is
  never archived for it.

**`lanes`.** A producer whose lane records cannot hold a `local` ref (AFC's, for one) leaves the
owner no way to see which spool a lane holds, so the screen that links a lane also tells the
owner. A spool is in at most one lane; linking it to a second moves it. The owner never clears a
lane on its own.

**Size.** At most 200 spools that are not archived; a new one is refused past that. At most 100
archived ones, the longest unchanged pruned first. No usage history is kept.

#### 6.3 The active spool

Moonraker's `[spoolman]` charges filament to one active spool per machine. On a machine with
several lanes or tools, something has to switch that spool each time the feeding lane changes,
or a multicolor print is charged to one spool. Today AFC, Z-Mod's `zmod_afc`, the U1 extended
firmware's SpoolLink and screens such as HelixScreen each do it, and nothing tells one of them
that another already does (REFERENCE.md Part C, "Who links lanes to a tracker today").

- **One switcher per machine.** At most one component switches the active spool as the feed
  changes.
- **The switcher says so.** `switches_active_spool: true` means switching is that
  component's job on this machine. Only two objects carry the key, the ones a consumer can
  find: the producer's `lane_status` and a tag reader's `lane_tags <name>`. It stays `true`
  while no lane is linked to a spool, so an unlink mid-print doesn't hand switching back to a
  screen. Like every key, it is present from the first status (section 2.2).
- **Others stand down.** While either object reports `switches_active_spool: true`, a
  consumer (a screen, a web interface, a Moonraker plugin) MUST NOT set the active spool. With
  no object reporting `true`, a consumer MAY switch it itself.
- **Edits go to whatever keeps the links.** A consumer that changes a lane's spool sends the
  change to the component that keeps the lane-to-spool links (`SET_SPOOL_ID LANE= SPOOL_ID=`,
  section 3), not to Moonraker. The switcher applies it at once when that lane is feeding.
- **How a switcher switches.** At each change of `current_lane`, tool changes included, it
  makes the new lane's spool the active one: the record's `spool_id`, or `spool.id` when
  `spool.tracker` is `spoolman`. When nothing feeds, or the feeding lane has no Spoolman spool,
  it clears the active spool. It calls Moonraker's remote method `spoolman_set_active_spool`
  (`spool_id` null clears), which Moonraker offers only with a `[spoolman]` section; without
  one the call fails and the switcher MUST NOT stop a print over it.
- **Local spools.** A printer without Spoolman has no active spool. Usage of local spools is
  the registry owner's deduction (section 6.2), not a switcher's.

A switcher that predates this section (SpoolLink's `spoollink`) MAY be treated by a consumer
as reporting `true`; it keeps its own links, so a consumer leaves its edits to it.

### 7. Versioning

`spec_version` and `lss_version` are `major.minor`; a minor version adds optional keys or
capabilities only.
Consumers ignore unknown keys. Vendor-specific keys MUST be prefixed `<vendor>_`.

## Rationale and alternatives

- **Why not a Moonraker component alone?** Moonraker passes object lists, queries and
  subscriptions through to Klipper and cannot add objects, and the UIs read only Klipper objects.
- **Why reuse AFC's object names instead of new ones?** Apart from Happy Hare's `mmu` (next
  point), they are the only filament-system objects current Mainsail and Fluidd draw a panel
  from. A neutral `lane_status` object sits beside them for consumers that adopt it.
- **Why not imitate Happy Hare's `mmu` object?** It would make every consumer treat the printer
  as Happy Hare, draw a selector panel with servo, encoder and sync state a status-only producer
  would have to fake, and send it `MMU_*` commands. Happy Hare is instead the precedent for the
  `lane_data` field names, the automap strategies and the per-file metadata.
- **Why `lane_data` for slicer data, not a new endpoint?** OrcaSlicer already reads it with one
  HTTP request, it persists across Klipper restarts, and any process can write it. A
  product-specific endpoint would need product-specific code in every slicer.

## Compatibility

- **Current Mainsail and Fluidd:** unchanged; the `afc` profile is what they already read. It
  lasts until they read `lane_status` (section 2.3).
- **Real AFC:** unaffected. A producer stands down when an `AFC` object already exists.
- **Happy Hare:** unaffected. REFERENCE.md Part B §7a maps lanes, presence, filament fields,
  tool maps and commands to its `mmu` fields and names the gaps (lane to extruder, runout
  groups), so a consumer can read most of a Happy Hare printer through this RFC's terms.
- **OrcaSlicer as shipped:** 2.5.2 reads the six fields in section 5 (2.4.x all but
  `filament_id`). Everything else is ignored until it opts in.
- **Existing `lane_data` writers:** records without `writer` are treated as legacy and still read.

## Prior art

AFC-Klipper-Add-On; Happy Hare (`mmu` object, `lane_data` writer, Moonraker PR #962 file
metadata); paxx's U1 AFC-Lite; Z-Mod's built-in AFC emulation (`zmod_afc`); Moonraker PR #1022; OrcaSlicer's
Moonraker agent and its `lane_data` documentation; spoolman-lane-sync's `source` key; Spoolman's
native tags (v0.27.0). Each is described from source in REFERENCE.md.

## Unresolved questions

1. The name of this RFC, and of the `afc` compatibility profile. ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/2))
2. The `afc` profile is a transition (section 2.3). What should end it: a `lane_status` panel
   in Mainsail and Fluidd, a version of each, or something else? Until then, should a
   status-only producer publish it by default, given every panel button it can't serve must
   refuse? ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/3))
3. When a consumer has a native backend for what a status-only producer wraps, should the native
   backend always win (section 4)? ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/4))
4. How `writer` relates to spoolman-lane-sync's existing `source` key, and how ownership of
   `lane_data` is handed over. ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/5))
5. Should a `lane_data` key style be required, or is "ignore the key" enough? Writers split
   between 0-based and 1-based keys; REFERENCE.md Part B §7 V-S3 surveys them and lists the
   options. ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/6))
6. Where the `lane_data` schema should live long term, for example Moonraker's
   `integrations.md`. ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/7))
7. Whether `spool: {tracker, id}` is the right shape for non-Spoolman trackers. ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/8))
8. The open questions listed in REFERENCE.md Part C (tag formats and tracker APIs). ([discussion](https://github.com/prestonbrown/lane-status-spec/discussions/9))

## Feedback wanted

| From | On |
|---|---|
| AFC maintainers | The `afc` profile's accuracy, naming, and section 2.3's rules |
| Happy Hare maintainers | The bridge in REFERENCE.md Part B §7a and the `lane_data` fields borrowed from Happy Hare |
| Moonraker maintainers | `lane_data` as a documented namespace (question 6) |
| OrcaSlicer maintainers | Section 5 and REFERENCE.md Part B §11 |
| Shim authors (paxx, Z-Mod) | Sections 2.3 and 3 against your modules |
| Spool tracker authors | Section 6 and REFERENCE.md Part C |
| Mainsail, Fluidd, KlipperScreen and touchscreen authors | Sections 2 and 4 |
