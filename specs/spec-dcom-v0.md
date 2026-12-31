# dcom Plugin Specification

**dcom** — *design · configuration · operation*. One axis, three positions, for anything a designed system
produces. This plugin puts that axis on the grid as a vocabulary other plugins inherit.

## Plugin Identity

| Field | Value |
| --- | --- |
| Slug | `dcom` |
| Display name | TAP dcom |
| Description | The design / configuration / operation axis as a dimension pack: four dimension nodes and the rules for stamping the `dcom` label on nodes and edges. |
| Kind | Vocabulary plugin (a substrate, like a `*_core`): ships dimension nodes and rules, no models of its own, no collector, no pages, no credential, no network. |
| Dist | `dcom-tap` (`tap/plugin_identity.py:dist_name_for_slug` derives it from the slug; the `tap-plugin-<slug>` prefix this spec was written against is legacy) |
| Import namespace | `tap_plugin.dcom` |
| Entry point | `dcom = "tap_plugin.dcom.apps:DcomConfig"` under `[project.entry-points."tap.plugins"]` |
| AppConfig | `tap_plugin.dcom.apps.DcomConfig` (`name` derived from the module path, `label` / `verbose_name` from the manifest) |
| Repo | `unified-systems-com/dcom-tap`, standalone from the first commit |
| Depends on | Nothing. Core's `Dimension` model is the only type this plugin writes. |
| Inherited by | Any plugin that declares `dcom` in `depends_on` and stamps the label on the types it owns (`req-dcom-inheritance`). |
| GRIFT | `grift/dimensions.grift.json` — the dimension pack (`req-dcom-pack`) |
| Boot records | `ci` (in-package): installs this plugin alone, seeds the pack, and is the stack the plugin's own tests run in. |
| Spec home | This file, in this repository, from the first commit. Core is never edited to define dcom. |

**Default dimensions** (on every node this plugin ships)

| Dimension | Value | Why |
| --- | --- | --- |
| `tap.meta` | `dimension` | Core's `Dimension` model stamps it; the pack's nodes are the dictionary, not entries in it, and carry no `dcom` value themselves. |

## Philosophy

Every designed system has three kinds of fact about it, and they age differently.

There is what was *intended*: a design, a policy as authored, an architecture. It is edited, argued over,
and superseded. There is what is *declared to the system*: the file, the setting, the rule that the system
actually reads to decide what may happen. It has history; it changes under you; the version that was true
last week is not the version that is true now. And there is what *happened*: the run, the scan, the
execution, the finding a tool emitted at a moment in time. It never changes, because it already occurred.

These three do not look different on a graph. A workflow file and a run of that workflow are both nodes with
a name and a timestamp. A policy and the enforcement of it are both nodes with a repository beside them. A
reader — human or AI — who cannot tell which kind of fact a node is will ask the wrong question of it: "is
this still true?" of a run that cannot change, or "did this happen?" of a file that only says what may.

`dcom` makes the distinction a label every node and edge can carry, in one vocabulary shared by every plugin
that opts in. It is not universal: a system that was never designed — a person, a place — has no
configuration and no operation, and a plugin that models such things leaves the axis alone. For everything
TAP collects from designed systems, it is the first question to answer.

Two properties follow from the axis and are the reason it exists as a shared vocabulary rather than a
convention each plugin re-invents:

- **Only configuration goes stale.** A fact derived from the *content* of a configuration node — a
  reference it contains, a line number in it, a permission it grants — was true for the version it was
  derived from. When that node changes, the derivation may no longer hold. A fact derived from an operation
  never needs re-checking, because operations do not change. The axis is how the grid knows which
  derivations to re-examine, in one place, for every plugin at once.
- **One query reads a whole side of the grid.** "Everything that is declared" and "everything that
  happened" are each a single containment predicate across every plugin that inherits the axis, with no
  enumeration of types.

The axis is deliberately small: three values, one key, four nodes. Everything else a reader needs — what a
*particular* configuration means, how a *particular* operation ran — belongs to the plugin that owns the
type. dcom says which kind of fact it is, and stops.

## Goals

| | | |
| :---: | --- | --- |
| 1. | One vocabulary | Every plugin that models a designed system says "declared" and "happened" the same way, with the same key and the same three values. |
| 2. | Legible to Player 3 | The axis and each value are nodes on the grid with descriptions written for an AI reader, so the vocabulary is read from the grid, never inferred from a type name. |
| 3. | Derivable, not stored | Parent, children and the label a node defines are all derived from its name. Nothing about the hierarchy is stored twice. |
| 4. | Opt-in | Inheriting the axis is one manifest line; a plugin that does not inherit it is untouched. |
| 5. | Permissive first | v0 defines the rules and ships the pack; enforcement of stamping (which types must carry a value) is deferred until the rules have been used in the field (`Out of Scope`). Which values exist is not deferred: the axis is closed (`req-dcom-axis-4`). |

## Requirements

| RID | Name | Status | Notes |
| --- | --- | :---: | --- |
| req-dcom-axis | [The Axis](#the-axis) | Implemented | Key `dcom`; values `design`, `configuration`, `operation`, declared on the axis node so the grid refuses any other; the meaning and mutability of each |
| req-dcom-pack | [The Dimension Pack](#the-dimension-pack) | Implemented | Four `Dimension` nodes, dotted names, descriptions for Player 3, no edges |
| req-dcom-naming | [Dotted Names Carry the Hierarchy](#dotted-names-carry-the-hierarchy) | Implemented | Parent, children and label are derived from the name |
| req-dcom-inheritance | [Inheriting the Axis](#inheriting-the-axis) | Implemented | `depends_on = dcom` is the opt-in; stamping via default dimensions on the plugin's own types |
| req-dcom-stamping | [Stamping Rules](#stamping-rules) | Implemented | One value or none; property of the observation; edges stamp from their type or their source |
| req-dcom-promises | [What a Value Promises](#what-a-value-promises) | Implemented | Configuration is versioned and can go stale; operation is immutable; design is edited |
| req-dcom-queries | [Canonical Queries](#canonical-queries) | Implemented | The Gryphon a reader uses to read a side of the grid or enumerate the axis |
| req-dcom-record | [CI Record and Tests](#ci-record-and-tests) | Implemented | The `ci` boot record seeds the pack; tests prove the four nodes and the naming rules |

---

### The Axis
----
RID: `req-dcom-axis`

Status: `Implemented`

#### Implementation

The label key is `dcom`. It takes exactly one of three string values.

| Value | Meaning | Mutability | Examples |
| --- | --- | --- | --- |
| `design` | Intent that precedes any concrete instance: what the system is *meant* to do, as authored by people. | Edited. A design changes by being rewritten, and the rewrite supersedes it. | A requirement; an architecture; a policy as a document before it is encoded anywhere the system reads. |
| `configuration` | A declared instance the system *reads to decide what may happen*. | Versioned. It changes under you; each change is a new version of the same node, and facts derived from an older version may no longer hold. | A pipeline definition file; a job as declared in it; a protection rule on a branch or environment; a set of labels that selects where work may run; a secret's existence and scope. |
| `operation` | Something that *happened*: an execution, a scan, a measurement, a finding emitted at a moment. | Immutable once recorded. It can be re-observed, never changed; a later observation is a later operation. | A pipeline run; a job execution; a scanner run and each finding it produced; a deployment. |

The value is a property of the **observation**, not of the thing observed. The same pipeline appears as a
`configuration` node (its definition) and, separately, as `operation` nodes (its runs). Nothing carries both.

The axis is **closed**. The `dcom` axis node declares the three values as its allowed values, in core's
`values` field on the `Dimension` node (`req-grid-dimension-knobs` in core's `spec-grid-dimension.md`): a
list there bounds the dimension. Core reads that list from the live node on every write, so a `dcom` value
other than `design`, `configuration` or `operation` is refused by the grid wherever it is written (a type's
default dimensions, a bundle, a collector, a service call), and nothing in this plugin or an inheriting one
checks it a second time. The list is the three value nodes' last segments, in the order of the table above.
This needs a core that has the field (from 0.4.1); the manifest's `requires_tap` floor is now `>=0.10.0-rc.1`, the first tap 0.10 candidate. Tap 0.10 is a breaking release: it boots fresh grids only, and it requires every boot record to state `install.offline` and every edge type to state `at_most_one_live_per_source` (tap#1760).

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-axis-1 | Key and Values Fixed | Implemented | The key is `dcom`; the value set is exactly `design`, `configuration`, `operation`, lower case. | |
| req-dcom-axis-2 | Meaning Stated per Value | Implemented | Each value's meaning and mutability rule is stated in this spec and in the corresponding node's description (`req-dcom-pack-3`). | |
| req-dcom-axis-3 | Observation, Not Thing | Implemented | The spec states that the value describes the observation and that no entity carries two values. | |
| req-dcom-axis-4 | Allowed Values Declared and Enforced | Implemented | The `dcom` axis node's `values` is exactly `design`, `configuration`, `operation`; the three value nodes declare none. A write that stamps one of the three is accepted, and a write that stamps any other `dcom` value is refused by core. | Proven on a grid in `test_dcom_pack.py::TestTheAxisIsBounded`. The refusal is core's (`req-grid-dimension-knobs-2`); this plugin only declares the list. |

---

### The Dimension Pack
----
RID: `req-dcom-pack`

Status: `Implemented`

#### Implementation

`grift/dimensions.grift.json` seeds four nodes of core's `dimension` type. Nothing else: no edges, no
pages, no searches.

| Name | Role | Description (verbatim; written for an AI reader) |
| --- | --- | --- |
| `dcom` | axis | The design / configuration / operation axis. Every node or edge that describes a designed system may carry one `dcom` label saying which kind of fact it is: `design` (intent, edited), `configuration` (declared to the system, versioned, changes under you), or `operation` (happened, immutable). An entity carries one value or none, never two. The value describes the observation, not the thing: a pipeline's definition is configuration; each run of it is an operation. Only facts derived from configuration can go stale, because only configuration changes. The three values are the nodes named `dcom.design`, `dcom.configuration` and `dcom.operation`. |
| `dcom.design` | value | The `design` position on the dcom axis: intent that precedes any concrete instance — what a system is meant to do, as authored by people. A design is edited, not versioned by the system it describes; a rewrite supersedes it. Nothing the system reads at run time is a design; the moment a design is encoded where the system reads it, that encoding is `configuration`. |
| `dcom.configuration` | value | The `configuration` position on the dcom axis: a declared instance that a system reads to decide what may happen — a definition file, a job as declared, a protection rule, a selector for where work may run. Configuration has history: it changes under you, each change is a new version of the same node, and any fact derived from the content of an older version (a reference it contained, a line it flagged, a permission it granted) may no longer hold. When you ask "is this still true?", ask it of configuration. |
| `dcom.operation` | value | The `operation` position on the dcom axis: something that happened — a run, an execution, a scan, a finding emitted at a moment in time. An operation is immutable once recorded; it can be observed again but never changed, and a later occurrence is a later operation. Its status or conclusion are fields on it, not a change to it. Facts derived from an operation never go stale. When you ask "did this happen, and how did it end?", ask it of an operation. |

Every node carries `tap.meta: dimension` (core's default for the type) and **no** `dcom` value: the pack is
the dictionary, and dictionary entries are not entries in themselves.

The axis node `dcom` also carries `values`: `design`, `configuration`, `operation` (`req-dcom-axis-4`). The
three value nodes carry no `values`: each is a description of one position, not an axis anyone stamps.

Entity ids are minted once (`scripts/uuid7`) and never change; the batch id and version move on every edit
of the bundle, and the description text is edited in place under a new batch so the ids stay stable.

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-pack-1 | Four Nodes | Implemented | Importing the pack yields exactly four `dimension` nodes named `dcom`, `dcom.design`, `dcom.configuration`, `dcom.operation`. | |
| req-dcom-pack-2 | No Edges | Implemented | The bundle declares no edges. | `req-dcom-naming` makes them redundant. |
| req-dcom-pack-3 | Descriptions Present and Specific | Implemented | Each node's description is non-empty, names its own value, and for the three value nodes states the mutability rule. | The text in the table above is the source; the test checks the properties, not a byte-match, so the prose can be improved without a spec edit. |
| req-dcom-pack-4 | Dictionary Carries No Value | Implemented | None of the four nodes has a `dcom` key in its dimensions. | |

---

### Dotted Names Carry the Hierarchy
----
RID: `req-dcom-naming`

Status: `Implemented`

#### Implementation

Dimension nodes are flat peers. There is no parent/child edge and no container node. The hierarchy lives in
the name, the way it does in DNS and in package names, and everything about it is derived:

| Fact | Derivation |
| --- | --- |
| Parent of a node | Its name with the last dot-separated segment removed. `dcom.operation` → `dcom`. A name with no dot is an axis and has no parent. |
| Values of an axis | Every dimension node whose name starts with the axis name followed by a dot. |
| Label a value node defines | Key = everything before the last dot; value = the last segment. `dcom.configuration` defines the label `dcom: configuration`. |
| Depth | v0 defines one level: axis and value. Deeper names are not forbidden by the model but are not used by this pack and carry no defined meaning. |

One constraint makes the derivations unambiguous: **a value segment never contains a dot.**

This rule is stated here because dcom is the first dimension pack, and the next axis anyone defines should
have the same shape. The rule is about *dimension node names*; it says nothing about which characters a
label key may contain in an entity's `dimensions` column.

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-naming-1 | Prefix Enumerates Values | Implemented | `MATCH (d:dimension) WHERE d.name STARTS_WITH "dcom." RETURN d` returns exactly the three value nodes. | |
| req-dcom-naming-2 | Last Segment Is the Value | Implemented | For each value node, the last segment of its name equals a value in `req-dcom-axis-1`, and the prefix equals `dcom`. | |
| req-dcom-naming-3 | No Dot in a Value | Implemented | No value node's last segment contains a dot. | |

---

### Inheriting the Axis
----
RID: `req-dcom-inheritance`

Status: `Implemented`

#### Implementation

A plugin inherits dcom by doing two things, both in files it already owns:

1. **Declare it.** `depends_on = [{ slug = "dcom", note = "…" }]` in `tap-plugin.toml`. This is the opt-in
   and the conformance claim in one line: the plugin is saying every type it ships is either stamped or
   deliberately exempt. Because it is a real dependency, the pack is seeded before the plugin's own data
   lands, and the plugin's `ci` boot record installs dcom in its closure like any other dependency.
2. **Stamp it.** On each node type, `DEFAULT_DIMENSIONS` gains `"dcom": "<value>"`. On each edge type, the
   edge file's `default_dimensions` gains the same. The value is authored once per type, in the type's own
   declaration, and applied by core's default-dimension merge at create time. No collector code writes the
   key by hand, except in the one case `req-dcom-stamping-4` names.

A type the plugin decides **not** to stamp is exempt, and the plugin's own spec says so, per type, with the
reason. Silence is not exemption; it is an omission, and v0 tolerates it (`Goals` 5) without pretending it is
a decision.

The plugin's own spec gains a **dcom** section listing every node and edge type with its value or its
exemption. That table is the plugin's statement of conformance until a check exists to derive it.

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-inheritance-1 | Dependency Is the Opt-In | Implemented | The spec states that declaring `dcom` in `depends_on` is how a plugin inherits the axis, and that no other manifest surface is required in v0. | |
| req-dcom-inheritance-2 | Stamp via Defaults | Implemented | The spec states that the value is authored on the type's default dimensions and applied by core's merge, never written per-entity by collector code except under `req-dcom-stamping-4`. | |
| req-dcom-inheritance-3 | Exemption Is Stated | Implemented | The spec requires an inheriting plugin to list each unstamped type with a reason in its own spec. | |

---

### Stamping Rules
----
RID: `req-dcom-stamping`

Status: `Implemented`

#### Implementation

| # | Rule |
| --- | --- |
| 1 | **One value or none.** An entity carries at most one `dcom` label. There is no "both", and there is no value meaning "unknown"; an entity whose side is unknown carries no `dcom` key, which is distinguishable from every value. |
| 2 | **The observation, not the thing.** The same real-world object may appear as a `configuration` node and, separately, as `operation` nodes. They are different entities and are joined by an edge the owning plugin defines, never by sharing a value. |
| 3 | **Edges carry it from their type.** An edge type whose every instance sits on one side declares that value in `default_dimensions`. |
| 4 | **Mixed-source edge types stamp from the source endpoint.** An edge type whose sources span both sides declares no `dcom` default; the collector stamps each instance with its source node's value at emit time. This is the only case in which collector code writes the key. |
| 5 | **Not a lifecycle state, timestamp, confidence or provenance.** `operation` does not mean recent, finished or successful; those are fields on the node. Whether a link was observed or inferred is an edge property, not a dcom value. |
| 6 | **Dictionary nodes carry no value.** The four pack nodes, and any future dimension node, are stamped `tap.meta: dimension` and nothing from the axis they define. |

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-stamping-1 | Rules Stated | Implemented | The six rules above appear in the spec and are cited by the inheriting plugins' dcom sections. | |
| req-dcom-stamping-2 | No Unknown Value | Implemented | The value set contains no sentinel for "unknown"; absence of the key is the third state. | Three states, never two: `configuration` / `operation` / not stamped. |

---

### What a Value Promises
----
RID: `req-dcom-promises`

Status: `Implemented`

#### Implementation

Carrying a value is a promise about how the node behaves over time, and core mechanisms may rely on it:

| Value | Promise | What may rely on it |
| --- | --- | --- |
| `design` | Changes by being rewritten; the system does not read it. | Nothing in v0. Named so the axis is complete and so a design-side plugin has somewhere to land. |
| `configuration` | Changes under you and is versioned: each change is a new version of the same node, recorded as history on the spine. A fact derived from the node's *content* is true for the version it was derived from. | The grid's stale-derivation mechanism: an edge derived from a configuration node's content records the node version it was derived against and is marked potentially out of date when the node changes (`unified-systems-com/tap#447`). Only edges from `configuration` nodes enter that check. |
| `operation` | Immutable once recorded. A re-observation that finds the same operation is not a change; a later occurrence is a new node. | Anything that wants to skip re-checking: derivations from operations are never stale. Read models may cache them indefinitely. |

A plugin that stamps `configuration` on a type it then overwrites in place without a version, or `operation`
on a type it mutates, has broken the promise, and the failure will surface as a stale check that never fires
or a cache that is wrong. The promise is the reason to get the value right, and the reason `Out of Scope`
names enforcement as the next thing to build.

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-promises-1 | Promises Stated | Implemented | The spec states the mutability promise of each value and names what may rely on it. | |
| req-dcom-promises-2 | Stale Check Scoped to Configuration | Implemented | The spec states that only derivations from `configuration` nodes are subject to the grid's stale-derivation check. | Mechanism itself is core's (tap#447), not this plugin's. |

---

### Canonical Queries
----
RID: `req-dcom-queries`

Status: `Implemented`

#### Implementation

The queries a reader — a panel, a test, an AI assistant — uses to read the axis. Each runs against the
search role with no plugin-specific knowledge.

| Question | Gryphon |
| --- | --- |
| Everything declared, across every plugin | `MATCH (n) WHERE n.dimensions["dcom"] = "configuration" RETURN n` |
| Everything that happened | `MATCH (n) WHERE n.dimensions["dcom"] = "operation" RETURN n` |
| What the axis means | `MATCH (d:dimension) WHERE d.name = "dcom" RETURN d` |
| What values it allows, with their meanings | `MATCH (d:dimension) WHERE d.name STARTS_WITH "dcom." RETURN d` |
| Nodes of a type that are not stamped (the third state) | `MATCH (n:<type>) WHERE n.dimensions["dcom"] IS NULL RETURN n` |

The last row is how conformance is *read* before any check *enforces* it: an inheriting plugin's test may
assert it returns nothing for each type its dcom section stamps.

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-queries-1 | Queries Execute | Implemented | Each query above parses and executes against a grid with the pack seeded. | Proven in this plugin's tests: the two dictionary queries return the pack; the three containment queries parse and execute and return nothing, because nothing on a dcom-only grid carries a value. What they return once a value IS on the grid is proven by the first inheriting plugin. |

---

### CI Record and Tests
----
RID: `req-dcom-record`

Status: `Implemented`

#### Implementation

The in-package `ci` boot record installs this plugin alone (it has no dependencies), seeds the pack, and is
the stack the plugin's own tests run in. Offline, credential-free, no network.

Tests (`tap_plugin/dcom/tests/`):

| Test | Proves |
| --- | --- |
| `test_dcom_manifest.py` | Identity chain (slug, dist, namespace, entry point) agrees; no `[models]`, no `[edges]`, one `[grift]` entry. |
| `test_dcom_pack.py` | `req-dcom-pack-1..4` after import; `req-dcom-axis-4` (the declared values, and core accepting the three and refusing another); `req-dcom-naming-1..3` via Gryphon; the two dictionary queries in `req-dcom-queries`. |

#### Acceptance Criteria

| ACID | Title | Status | Description | Notes |
| --- | --- | :---: | --- | --- |
| req-dcom-record-1 | CI Record Present | Implemented | `boot/ci.boot.json` exists, is named `ci`, installs only this plugin, and seeds the pack. | |
| req-dcom-record-2 | Tests Ship in the Wheel | Implemented | The tests above are inside `tap_plugin/dcom/tests/` and pass against the `ci` record. | |

## Out of Scope (v0)

- **Mandatory stamping.** No manifest entry declares which dimensions a plugin's types must carry, and no
  build or boot step refuses an unstamped type. v0 is permissive on purpose: the shape of that entry should
  be dialled in after the rules have been used, not before. The likely home is a manifest field consumed at
  plugin build time, applying to every type a plugin ships.
- **Conformance tracking over time.** Whether a plugin that declares dcom has in fact stamped every type is
  readable today (`req-dcom-queries`, last row) and not yet computed or reported anywhere.
- **Edges between dimension nodes.** Redundant with the naming rule; not shipped.
- **A `design` collector.** Nothing on the grid carries `design` yet. The value is defined so the axis is
  whole and so the first design-side plugin has a place to stand.
- **Deeper hierarchy.** One level, axis and value, is all v0 defines.

## Future

- **Mandatory dimensions in the manifest.** A `[dimensions]` table (or similar) naming the keys every type
  in the plugin must carry; validated when the plugin is built; the dcom section of a plugin's spec becomes
  derived from it rather than authored.
- **Conformance as a three-state report.** Per plugin, per type: stamped / exempt with a reason / omitted —
  computed, never declared.
- **More dimension packs.** Any axis that more than one plugin needs follows this plugin's shape: its own
  spec, its own repo, dotted dimension nodes, no edges, inherited by dependency.
- **Design on the grid.** Requirements and architecture as `design` nodes, joined to the configuration that
  encodes them, so the question "does the configuration still match the design?" becomes a query.

## Status Vocabulary

| Status | Meaning |
| --- | --- |
| Proposed | Written; awaiting review |
| Approved for Development | Reviewed and accepted; ready to implement |
| In Development | Being built |
| Implemented | Built and tested |
| Verified | Observed correct on a running instance |
| Deprecated | Retired |

## RID Format

`req-dcom-<feature>[-<n>]`
