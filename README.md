# TNTF: JSON structure and concept maps

This folder holds `tntf-reference-guide/`, an 8-page LaTeX/TikZ quick reference for TNTF 0.1. It uses the poster
layout of the TGTF 0.3 guide in `../tgtf/tgtf-reference-guide/`, with its own text, colours and figures.

This note explains what TNTF is and how its JSON is structured. It maps each TNTF concept onto its counterparts in
glTF 2.0, in TGTF and in Houdini, and it records how far the prototype implements the spec. The guide was planned from
these maps. The source of truth is the [TNTF master design
document](../DesignDoc/TNTF%20%E2%80%94%20Tensor%20Nodes%20Transmission%20Format%20Master%20Design%20Document.md)
(version 0.1, draft). Section numbers below (§) refer to it. Unless a section says otherwise, its schema, formulas and
algorithms are EXPERIMENTAL IDEA (§1.1).

## What TNTF is

TNTF (Tensor Nodes Transmission Format) is the file format of TensorNodes, Tensormorph's node editor. It is a JSON
manifest that stores two kinds of network:
- a model's whole computation graph, as an editable node network;
- the Morph networks that change the model's tensors (§1).

Its sibling TGTF (TensorGraph Transmission Format) describes the same model as an asset for the 3D viewport. Five
decisions shape the format:

- **The file is the recipe (D1, H1).** It stores nodes, fields, wires and layout, and never a computed value. Weights,
  captures and caches stay in safetensors. A stored result is tracked by a `derived` record with a recipe hash. The
  only values inside the file are inline constants of at most 64 elements.
- **Four layers, and references point one way between them (D2).** Data never refers to the network layer, and the
  network layer never refers to presentation or evaluation. A file is therefore valid with the first two layers alone.
- **One owner per fact (D4).** A wire is an entry of the consumer's `inputs`. A def's interface is read from its body.
  Several facts are derived, never stored:
  - the types of computed tensors;
  - paths and flat names;
  - costs, equations and fold groups;
  - the symbol table Σ.
- **Stored once, used many times (D9).** A def body is stored once and used by instance and repeat nodes. Facts that
  differ per occurrence follow rules, with sparse overrides. The file grows with unique structure, not with layer
  count or parameter count (R11).
- **Every edit has an exact inverse, and the saved bytes are a function of state (D13).** Save, Open, Save is
  byte-identical, and a canonical form decides when two files mean the same graph (R7).

| Layer | Collections | Refers to |
|---|---|---|
| Data | `axes`, `bindings`, `sources`, `stores` | itself (`sources[].binding`) |
| Network | `types`, `defs`, `networks`, `nodes` | data and network, plus `libraries` |
| Presentation | `layouts` | network |
| Evaluation | `derived`, `comps` | data and network |
| (none) | `asset`, `libraries`, `parts`, `extensionsUsed`, `extensionsRequired`, `extras` | |

## JSON structure

```json
{
  "asset": {"format": "tntf", "version": "0.1", "generator": "tntf-torch 0.1.0",
            "kind": "document", "model": {"name": "distilgpt2", "rev": "2290a62"},
            "nextId": 1},
  "axes": [{"name": "B"}, {"name": "T", "max": 1024}, {"name": "D", "extent": 768}],
  "bindings": [{"id": 0, "name": "example", "values": {"B": 2, "T": 8}}],
  "sources": [], "stores": [], "types": [], "defs": [], "networks": [], "nodes": [],
  "layouts": [], "derived": [], "comps": []
}
```

This is the skeleton of §3.7. The top-level keys (§3.2) fall into three groups:
- **Required:** `asset`, `axes`, `types`, `networks` (at least one) and `nodes`.
- **Conditional:**
  - `bindings`, if any axis is symbolic;
  - `sources`, if any node has stored data;
  - `stores`, if a tensor reference names one.
- **Optional:** `defs`, `layouts`, `derived`, `comps`, `libraries`, `parts`, and the extension keys.

`tensormorph/ui/activity_bar/viewport/graphs/demo.tntf` is the complete manifest of §17.6 in canonical bytes (§10.6):
one record per line, keys sorted as RFC 8785 specifies.

**File set (§3.1).**

| File | Role |
|---|---|
| `model.tntf` | The root manifest: UTF-8 JSON in canonical serialization. Required |
| `parts/*.tntf.json` | Slices of the large collections, loaded on demand |
| `*.lib.tntf` | A library: defs and types only, `asset.kind` set to `library` |
| `*.safetensors` | Weights, captures and derived results, listed in `sources` |
| `model.tgtf` | The asset this file was raised from, or lowers to |
| `model.tntf.journal` | The optional edit journal of the `TNTF_journal` extension |

**Ids and references (§3.3).**
- **Ids.** Every object in `bindings`, `sources`, `stores`, `types`, `defs`, `networks`, `nodes`, `layouts`, `derived`,
  `comps` and `libraries` has an integer `id` in [0, 2^53), unique inside its collection. Axes are keyed by `name`,
  as TGTF keys its symbols.
- **New ids** come from `asset.nextId`, which only grows. An id is never reused, and an inverse edit restores the
  counter.
- **References.** A reference is a field that holds an id, and its field name fixes the target collection:

| Field | Target |
|---|---|
| `nodes[].network`, `defs[].body`, `defs[].alternatives[].body`, `layouts[].network`, `comps[].network` | `networks` |
| `nodes[].type` | `types` |
| `nodes[].inputs[].node`, `nodes[].bind.*.node`, `networks[].owner.node`, `ref.node` in field values, `layouts[].pins[].node`, `derived[].of.node`, every step of an `at` path | `nodes` |
| `nodes[].def`, `networks[].owner.def` | `defs` |
| `nodes[].data.source`, `derived[].source` | `sources` |
| `ref.store` inside a tensor reference | `stores` |
| `types[].library`, `defs[].library` | `libraries` |
| `derived[].binding`, `sources[].binding` | `bindings` |

**Occurrences.** A def body is stored once, so one body node stands for many tensors. An occurrence `{"at": [...],
"node": id}` selects one of them. `at` lists steps from the root inward: an instance node id, or `[repeat node id,
index]` for one member of a repeat. `{"at": [5, [6, 0], 9], "node": 31}` reads "inside instance 5, in member 0 of
repeat 6, inside instance 9, body node 31". The index `"*"` stands for every member, in layout pins and Morph network
owners only. **Paths** are derived from names and are never an identity inside the file (§7.5):
`/blocks/1/ln_1/normalized`, a field after `:`, an owned network after `@morph`, and `def:<type id>/<name>` outside
any occurrence.

**Records and their key fields.**

| Record | Fields |
|---|---|
| asset | `format`, `version`, `generator`, `kind` (document or library), `model` {name, rev}, `nextId`, `base` {kind, uri, sha256, canon, source, verification, elided} |
| axis | `name`; `extent`, `alias` or neither (symbolic); `min`, `max`, `role` (token, feature, vocab, lane), `lane` |
| binding | `name`, `values` (one in-range extent per symbolic axis) |
| source | `kind` ("safetensors"), `uri`, `byteLength`, `sha256`, `role` (weights, capture, derived), `binding`, `group` |
| store | `key` (`local`, `hf:<org>`, `ssh:<host>`, `file:<name>`), `kind`, `label`, `host`, `path`. Never a credential |
| type | `name` (`namespace::Name::version`), `library`, and for non-core types an interface snapshot: `inputs`, `outputs`, `category` |
| def | `name` (a type id), `display`, `context`, `origin` (module, region, user, library), `recognizer`, `axisVars`, `params`, `body`, `alternatives`, `lowersTo`, `library`, `locked` |
| network | `context` (graph, morph; tensor and quantize reserved), `name`, `owner` (null, {def}, {node, at} or {turi}), `select` |
| node | `network`, `name`, `type`, `fn`, `inputs`, `fields`, `flags` {bypass, freeze}, `order`, `out`, `data`, `origin` |
| instance node | `def`, `axes`, `tensor`, `scope`, `bind`, `names`, `overrides`, `alias` |
| repeat node | the instance fields, plus `count`, `var`, `carry`, `mode` (chain or map), `lane`, `members` |
| layout | `network`, `direction` (RIGHT or DOWN), `pins`, `frames`, `reroutes`, `notes`, `collapsedNodes`, `hiddenSockets`, `display`, `templates`, `opening` |
| derived | `kind` (frozen, materialized, capture), `of`, `source`, `key`, `recipe`, `evaluator`, `label`, `window`, `synthetic`, `binding`, `sample` |
| comp (reserved) | `name`, `network`, `parent`, `overrides` [{at, node, field, value}] |
| library | `name`, `version`, `uri`, `sha256` |

A node's data binding (§4.3) takes exactly one of five forms:
- **stored:** `{"source": 0, "key": "head.weight"}`;
- **scoped:** `{"group": "weights", "key": "weight", "scoped": true}`, where the key follows the instance path;
- **inline:** at most 64 elements;
- **synthetic:** `{"init": {"terms": [...]}}`;
- **reference:** `{"ref": {"k": "match", ...}}`, on a Source Tensor of a Morph network.

A field value (§6.5) is a literal, a reference `{"ref": {"node", "field"}}`, a promoted parameter `{"param": "..."}`,
or a TEL scalar expression `{"tel": "1 - a", "args": {...}}` whose arguments are bound by id.

**Parts (§3.5).** A part is a JSON file with the arrays `networks`, `nodes`, `defs`, `layouts` and `derived`. The root
declares each part's inclusive id ranges and its `sha256`.
- A part is a unit of entry: one def body, one Morph network, or one top-level module.
- The tables, the def records, and the IO and bound source nodes of every body stay in the root, so a reader draws an
  instance and its sockets without fetching the body.
- An edit rewrites only the parts it touches.
- The root and every part stay under 8 MB.

**Versions and extensions (§3.6).**
- `asset.version` is `"MAJOR.MINOR"`. A reader rejects a higher MAJOR and accepts a higher MINOR. An editor opens a
  higher MINOR read-only, with `TN-READONLY`.
- Extensions are named `PREFIX_name`, for example `TNTF_journal`, and keep their data in an `extensions` object on the
  object they extend. A file that cannot be read without one lists it in `extensionsRequired`.
- Tools that rewrite a manifest preserve unknown keys, `extensions` and `extras`. Without that, Save, Open, Save would
  not be byte-identical.

## TNTF and glTF 2.0

Every row below is tied to the section that supports it. Analogies that no section supports were dropped.

| glTF 2.0 | TNTF 0.1 | What is the same | What differs | § |
|---|---|---|---|---|
| `asset` | `asset` | A version gate and the generator | MAJOR.MINOR, and an editor opens a higher MINOR read-only. Adds `kind`, `model`, `nextId` and the base pin | 3.6, 3.8 |
| `scenes`, `scene` | The root network: context `graph`, owner `null` | The entry point that is drawn | glTF may hold several scenes and names a default. A document has at most one root Graph network (E-NET-01). A document may also hold only Morph networks, owned by address | 7.1, 7.3 |
| `nodes` with `children` | Networks nested through `owner` | A tree of things that contain things | The child names its parent: a network names its owner, a def body is owned by its def | 7.3 |
| A mesh shared by several nodes (`node.mesh`) | A def stored once (`defs[].body`) and its instances (`nodes[].def`) | One stored body, many uses, each in its own context | A def is a subnetwork with data slots, bound slots and axis variables. Each instance binds its axes, key scope and flat names. A structural edit in a shared def is refused until Make single user | 8.1, 8.2, 8.5 |
| `EXT_mesh_gpu_instancing` | A repeat in map mode (`"mode": "map"`, `lane`) | One record for N parallel copies | Per-member facts follow rules (`scope`, `{i}` templates) with sparse `members` exceptions, not per-copy attribute arrays. Results stack along a lane axis. A chain repeat, the default, has no glTF counterpart: member i reads member i - 1 | 8.3 |
| `buffers` | `sources` | External binary data, by URI | safetensors only, with `sha256`, `role` and `group` for shards. Pickle files are rejected, and there are no base64 data URIs | 4.1 |
| `bufferViews` | None | - | The safetensors header owns offsets and lengths, so TNTF stores no offsets | 4.1 |
| `accessors` | Types τ(t) = (dtype, axes), over the axis table | A typed view: element type and shape | Axes are named, and symbolic extents come from `bindings`. A type is declared only on sources, IO, Morph and opaque nodes, and inferred elsewhere (12 rules). No min or max: statistics belong to TGTF | 5.1, 5.4, 5.6 |
| Data URIs | `data.inline` (at most 64 elements), `data.init` recipes | Small data inside the JSON | No base64. Synthetic values come from a recipe of terms | 4.3, 4.7 |
| `animations` | None. TGTF owns animations | - | What changes a TNTF file over time is its edit history. That is session state (200 steps), never in the core file. The optional `TNTF_journal` sidecar records it for Tob | 3.8, 10.1, 10.8 |
| `KHR_materials_variants` | `comps` (reserved) | Named alternatives in one file, the active one chosen outside it | A comp overrides field values and flags over one network, may inherit from a parent comp, and never rewires. The active comp is an address (`comp=<name>`). A 0.1 reader keeps comps and ignores them | 11.7 |
| `extensionsUsed`, `extensionsRequired`, `extensions`, `extras` | The same four keys, with names such as `TNTF_journal` | The same mechanism | Unknown keys, `extensions` and `extras` must survive a rewrite, for byte-identical saves | 3.6 |
| Indices into arrays | Integer ids | References are integers | An id is not a position, so parts load in any order and a rename writes one field (glTF's positional references are rejected, §19.1) | 3.3 |

**False friends.**

| Term | In glTF | In TNTF |
|---|---|---|
| morph | Morph targets: vertex displacements blended by animated weights | A Morph network edits one tensor, from its base A through composites C1, C2, ... to `W_eff` (§9) |
| node | A transform node in the scene tree | One operation and the one tensor it produces (§6.1) |
| target | A morph target, or the node and path an animation channel drives | The Target Tensor node: the base tensor A of a Morph network (§9.2) |
| primitive | Mesh geometry with its material | The Graph operator types that a region is spelled in (§8.7) |
| buffer | Binary data (TNTF's `sources`) | `tm::Buffer::1`, a source node for a framework buffer such as a mask (§6.4) |
| instance | A transformed copy drawn by instancing | A node of type `tm::Instance::1`: one use of a def, with its own axis binding, key scope and names (§8.2) |

**No counterpart in TNTF.**
- Cameras, lights and the selection: view state, never stored (§13.6).
- Materials, textures, images and samplers: a node's colour means its category (§6.2), and TGTF's encodings say how
  values look.
- Skins and morph targets: TNTF stores no deformation.

**Only in TNTF.**
- **Structure:**
  - defs, instances and repeats, with occurrence paths;
  - flat-name rules and scoped keys (§8, §4.4);
  - network contexts and owners (§7).
- **Types:** typed sockets by named axes, and 12 inference rules (§5.6).
- **Flags:** bypass and freeze (§6.6).
- **History:** a closed vocabulary of twelve edits, each with an exact inverse, and canonical bytes (§10).
- **Evaluation:** `derived` records, recipe hashes and value labels (§11).
- **Document data:** the canvas layout (§13), and 66 validation rules (§15).

## TNTF and TGTF

The two formats describe one graph and own no fact twice (R3a, D3). TNTF owns the editable network. TGTF owns the asset.

**Vocabulary (§1.3).** TNTF fixes one word per record and never uses "layer", "block" or "stack" as a record name.

| TNTF | Meaning | TGTF | Today's files | Editor label |
|---|---|---|---|---|
| network | One editable graph with one context | graph | graph, Morph stack | tab |
| node | One operation and the one tensor it produces | operator + tensor | op + tensor | node |
| def | A reusable body, stored once | none (composites are derived) | def | group type |
| instance | One use of a def | `group` or `block` node | module, region | group |
| repeat | N identical consecutive instances, stored once | N `layer` nodes | a stack | `Def × N` |
| member | One element of a repeat | `layer` | block | unstacked group |
| region | An instance whose def spells a composite in primitives | `normalize`, or its primitives | region | group |
| occurrence | One body node seen through one instance path | one operator | one op | node |
| Morph network | A network of context `morph` | none | Morph stack (superseded) | Morph network |
| source | A safetensors file | source | - | - |
| store | A place that serves model revisions | none | Morph "source" | source |
| tensor reference | A field value that names a tensor to read | none | Morph "source reference" | Source Tensor |

**File set and the base pin (§3.1, §3.8).** `asset.base` records what a network was raised from:
- `kind`: `tgtf`, `tensornodes-v1` or `export`;
- `uri` and `sha256` of that file;
- `canon`: the canonical hash at raise time;
- the export's `source`, `verification` and `elided` module paths.

While canon(F) equals `base.canon`, the file is an unedited raise and the base's verification still applies. Once
they differ, the TNTF is authoritative for the graph. A TGTF reader never needs the TNTF: it reads the last lowered
TGTF, which is complete on its own.

| Fact | Owner | The other format |
|---|---|---|
| Weight bytes, offsets, dtypes of stored tensors | The safetensors header | Neither repeats them |
| Source files and their hashes | `sources`, the same record in both | Copied verbatim on raise and lower |
| Nodes, defs, wires, fields, flags | TNTF, once raised | A lowered TGTF is a build product, marked `TNTF_lowered` |
| Shapes of computed tensors, statistics | TGTF | TNTF derives shapes and stores no statistics |
| Lattice layouts, animations, encodings | TGTF | TNTF never stores them |
| Canvas layout, frames, marks | TNTF `layouts` | TGTF `extras` stays empty |

**Raise and lower (A7, A8, §6.7, §18.2, §18.3).**
- **Raising a TGTF** (A7) does the following:
  - It copies `sources` and `bindings`, and turns symbols into symbolic axes.
  - Tensors of kind parameter, buffer, constant and input become source and Model Input nodes.
  - Operators become nodes by the table of §6.7. An operator with no exact row (`expand`, `concat`, `stack`,
    `split`, `diagonal`, `scatter`) becomes a foreign `tgtf::<op>::1` node that keeps `sig` and `attrs` verbatim.
  - Hierarchy nodes become instances and repeats, through `TNTF_origin` or recognition (A10, A11). A `normalize`
    becomes an instance of its region def.
  - TGTF's `expressions`, `layouts`, `animations`, `encodings` and `stats` are not raised: TGTF stays their owner.
- **Lowering to TGTF** (A8) writes every occurrence as TGTF records:
  - Each record carries `TNTF_origin` {type, at, node}, and the asset carries `TNTF_lowered` {canon, uri}.
  - A repeat member becomes a `layer`, an instance inside it a `block`, any other instance a `group`.
  - A region def with `lowersTo` becomes one `normalize`.
  - Rename becomes a `reshape` to the same shape.
  - A bypassed node becomes nothing: its consumers are wired to its input 0.
  - Morph nodes are not lowered by default.
- **The round trips (§18.3)** are argued, not run, in the spec:
  - TNTF to TGTF to TNTF keeps the canonical form of the Graph network. It loses layout and alternatives. Field
    references and promoted parameters arrive as literals, and freeze flags as stored tensors.
  - TGTF to TNTF to TGTF keeps every source, tensor, operator and hierarchy record with its id, through an id map.

**Today's TensorNodes files (A6, A9, §18.4).** A6 imports today's graph records with their `tensornodes` key, and A9
writes them back. The acceptance counts of the demo model survive the trip:
- 385 operations and 475 tensors;
- 13 defs and 85 instances, of which 19 are regions;
- one stack, which becomes a repeat with `count` 6;
- 82 weight bindings.

A9 refuses what version 1 cannot say: a Morph network, a map repeat, a field reference, a node with several outputs,
or a freeze.

**Shared sources (§4.1).** TNTF takes TGTF's source record unchanged:
- **Added:** the role `derived` and the optional `group`.
- **Unchanged:**
  - safetensors only, with pickle rejected;
  - no offsets;
  - the dtype names, which are also TEL's;
  - the three data forms (stored, inline, synthetic);
  - the URI rules of TGTF 17.3, which TNTF extends to stores.
- **New forms:** scoped keys and tensor references. Remote and quantized copies are named by a tensor reference and
  resolved outside the file through `stores`, so the core adds no container (D17).

**A contraction lowered with its roles (§17.3).** Node 6 `logits` contracts `Xf[B, T, D]` with `W[D, V]` over `D`.
- Rule C infers [B, T, V], f32. With the example binding B = 2, T = 8 it has 96 elements.
- A8 writes a `contract` whose `sig` reads `B T D , D V -> B T V`.
- TGTF's A1 derives the roles from it: shared none (extent 1), I {B, T} 16, J {V} 6, K {D} 4. The cost is
  1 × 16 × 6 × 4 = 384 multiply-accumulates.
- The axis named `B` has role I here: axis names and role letters are separate vocabularies.
- Had `W` been stored as [V, D], the signature would read `B T D , V D -> B T V`, with the same roles and no transpose.

**False friends between TNTF and TGTF.**

| Term | In TNTF | In TGTF |
|---|---|---|
| `layouts` | One canvas arrangement per network: pins, frames, reroutes, marks | Placements of tensors on the integer lattice |
| `nodes` | Operations, each with its tensor | Hierarchy scopes (model, group, layer, block). TNTF's instances and repeats play that role |
| graph | A network context (`"context": "graph"`) | `graphs`: entry points that list input and output tensors |
| layer, block, group | Never record names. "group" is the editor's label for an instance | Node kinds of the hierarchy |
| `origin` | A node's provenance, and a def's origin (module, region, user, library) | An operator's framework provenance |
| derived | `derived` records: stored results with a recipe hash | Any computed fact, such as roles and child lists |
| B, I, J, K | `B` is an axis name, usually the batch | Role letters of a contraction |
| expressions | TEL is printed from the network. It is stored only in three places (§12.2) | `expressions` store TEL text |

## TNTF and Houdini

R2 asks for Houdini's non-destructive, procedural, node-based workflow. §2.3 makes it concrete in fourteen rules.
Firm rules are obligations of version 0.1.

| # | Houdini | TNTF | Status |
|---|---|---|---|
| H1 | The scene file stores nodes and parameters; data is cooked on request | The file is the recipe; values stay in safetensors (D1) | Firm |
| H2 | Edits are nodes downstream; LOPs never modify layers from disk | Sources are read-only; a materialized result is a new `derived` tensor | Firm |
| H3 | Every node has its parameter interface | Every editable value is a `fields` entry of its node, with no side tables | Firm |
| H4 | Undo, and the network as the standing result of the edits | Twelve edit kinds, each with an exact inverse, and canonical bytes | Firm |
| H5 | The bypass flag passes the input through | `flags.bypass`: the output is input 0. A morph's input 0 is its backdrop | Firm |
| H6 | Subnets and digital assets, `namespace::name::version`, locked instances | Defs, instances and repeats; Make single user | Firm for defs, instances, repeats; Experimental for versions, locking, upgrade |
| H7 | Network types, each with its own Tab menu | `networks[].context` | Firm for Graph and Morph; Reserved for Tensor and Quantize |
| H8 | Nodes are never cooked unless asked for their data | Nothing cooks to open; dirty sets and cook plans come from the file | Firm that nothing cooks to open; Experimental for the cook model |
| H9 | Display, template, lock flags | `flags.freeze` with a tracked cache; display and template marks in the layout | Experimental |
| H10 | Paths, `ch()` references, promotion, spare parameters | Derived paths, references by id, def `params`, a TEL subset | Experimental |
| H11 | Manager nodes hold a subnetwork of another category | `networks[].owner` | Experimental |
| H12 | Network boxes, sticky notes, wire dots, node colours | `layouts` records, outside the canonical form | Firm for frames, reroutes, direction; Experimental for notes, colours |
| H13 | Scene files as text, assets expanded for diffing | Canonical JSON, one record per line, stable ids, content hashes | Firm |
| H14 | Takes: overlaid sets of parameter changes | `comps` | Experimental, later |

Where TNTF departs from Houdini on purpose:
- **Not copied:**
  - time dependence, frames and solvers;
  - HScript and Python per parameter;
  - the keymap, and a second node editor per context;
  - untracked intermediate files. TOPs does not check result files, but TNTF tracks every stored result by hash, so
    a deleted result dirties its dependents.
- **Renamed:** Houdini's lock flag is TNTF's freeze, because Morphs already use lock for edit protection. The cached
  copy is a tracked safetensors entry, not data inside the file.
- **Rejected:**
  - unlocked instances, because a changed body always gets a name, which keeps one canonical body per def;
  - upgrade handler scripts, because they are code (R14).

## Implementation and spec

The prototype implements TNTF 0.1 in eight modules under `tensormorph/ui/activity_bar/nodes/`. They were built on
2026-12-01 from the plan in `.plan/tntf/` (SUMMARY.md, DECISIONS.md).

| File | Implements |
|---|---|
| `tntf.js` | Canonical bytes (§10.6), the index, occurrences, flat names (§8.4), scoped keys (§4.4), paths (§7.5, A15), inference per def and binding (§5.6, A1 to A3), field values (§6.5), the canonical form and its hashes (§10.5, A5), recipe hashes (A14) |
| `tntf-validate.js` | The 66 rules of §15, 14 of them at level P; the warnings W-01 to W-07; the `TN-` code of each diagnostic (§15.3) |
| `tntf-edit.js` | The twelve edit kinds (§10.2) with inverses, a 200-step history, shared-def protection (§8.5), dirty sets (A13), Make single user, Make Group, Ungroup, Link repair, Freeze |
| `tntf-morph.js` | Morph networks (§9): today's stacks to networks and back, A16, AddMorphNode, materialize, value labels |
| `tntf-tgtf.js` | A7 raise and A8 lower, with `TNTF_origin`, `TNTF_lowered` and an id map |
| `tntf-legacy.js` | A6 import and A9 export of today's files, A17 name templates, Export Group and Import Group (`.lib.tntf`) |
| `tntf-parts.js` | Parts (§3.5): a lazy open that fetches one part per entered network, and the parts an edit rewrites |
| `tntf-bridge.js` | The canvas projection, and today's ops translated into TNTF edits |

`sh .plan/tntf/checks/selfchecks.sh` runs 14 self-checks:
- the eight modules above;
- today's `core`, `registry`, `doc`, `tel` and `header`;
- `viewport/morphs`.

All 14 printed `ok` on 2026-12-04. The checks of `tntf.js`, `tntf-edit.js`, `tntf-morph.js` and `tntf-tgtf.js`
reproduce every value of §17 on `demo.tntf`:
- §17.1: 3 users, nine inferred rows;
- §17.2: 30 operations, 39 tensors, 26 Graph node records, 7 keys;
- §17.3: 96 elements, cost 384;
- §17.4: dirty set {logits, Model Output}, and redo takes id 45;
- §17.5: `W_eff` = [0.75, 0, 0.4375, 1.75].

**Measured against §14.**
- **distilgpt2.** It raises to 187 records and 23.7 KB (39.6 KB with the legacy provenance in `extras.legacy`). §14.2
  estimates about 150 to 200 records and 30 to 40 KB, so the record count falls inside the estimate and the size
  below it.
- **DeepSeek-V3.** The library's DeepSeek-V3 graph raises to 995 records and 155 KB, above the estimate of §14.4
  (about 300 records, 60 KB). A6 builds a repeat only from today's stacks, so the 61 layers (3 dense, 58
  mixture-of-experts) stay 61 instance nodes. Neither repeats over runs of one class nor map-repeat recognition (A10)
  is built (B-10). Split into a 179 KB root and 14 parts, it opens and validates in about 11 to 13 ms and reads no
  weight byte.
- **Inference.** Whole-graph inference on distilgpt2 takes under 1 ms, against the 50 ms budget.

**Where the prototype goes beyond the spec or departs from it.** These are prototype choices, not spec:
- **Rules the spec leaves open:**
  - A body slot that every user binds satisfies E-NOD-07 (D-07).
  - A foreign node with several outputs declares `out` as an array (D-11).
  - The canonical frame puts one top-level key per line (D-09).
  - One id counter serves all collections (D-14).
  - Parts declare exact runs of ids (D-30).
- **Placement:** the id map of a raised TGTF lives in `extras.TNTF_idmap`, not in a part (D-17).
- **Not built:**
  - Replace Body, and Expose and Bind inside (B-07);
  - Make single user on a repeat member (B-06);
  - map-repeat recognition (B-10);
  - the journal writer;
  - a canvas UI for the display and template marks.

**Waiting for Thanh's sign-off.** These are prototype choices, not spec:
- **D-22:** a field edit inside a shared def edits every user. A wire never crosses a group boundary, so linking
  across one is refused with E-NET-04.
- **D-25:** the Graph Canvas's Save writes canonical `.tntf` bytes. Today's `.tensornodes.json` writer stays only for
  documents opened through today's op log.
- **D-26:** a model opened on the canvas is raised by A6 into a TNTF entry. When A6 refuses it, the canvas falls back
  to today's document.
- **D-32:** a reroute may carry `at`, like a pin, when its consumer lives in a shared body. This extends §13.1.
- **D-33:** Import Group reuses a document def only when name and body agree. Otherwise the def comes in as
  `<Name>2`.
- **B-09:** stacks stay the live store of the Morphs UI. F mirrors every stack commit into its one history.
- **B-10:** DeepSeek-V3 keeps 61 layer instances, because repeats over runs of layers are not built.
- **B-11:** some of today's pins have no TNTF key: a repeat member, or a root source drawn beside a consumer inside a
  group. They are kept verbatim in `extras.legacy`, and the canvas refuses new ones.
