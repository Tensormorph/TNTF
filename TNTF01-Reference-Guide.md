# TNTF 0.1 Reference Guide

<!--
A non-normative overview of the TNTF 0.1 draft (Tensor Nodes Transmission
Format), set as an 8-page poster in the layout of the TGTF 0.3 Reference
Guide (../../tgtf/tgtf-reference-guide). Source of truth: the TNTF master
design document, version 0.1 (draft), in DesignDoc/.
-->

Rev. **1226** · **non-normative overview of the TNTF 0.1 draft**

---

## Page 1 — TNTF at a glance

### TNTF at a glance

*The Tensor Nodes Transmission Format on eight pages*

> ★ **Draft 0.1**

**TNTF** is a JSON manifest that stores the networks of TensorNodes: a model's whole computation graph as an editable node network, and the Morph networks that change its tensors. The file is the recipe: nodes, fields, wires and layout, never a computed value.

The collections form four layers. A reference never points from data to the network, nor from the network to presentation or evaluation:

| | | |
|---|---|---|
| **axes, bindings** | Named axes, and extents for the symbolic ones | data |
| **sources** | The safetensors files that hold the bytes | data |
| **stores** | Places that serve other model revisions | data |
| **types, defs** | Node types, and bodies stored once for reuse | network |
| **networks** | Editable graphs, each with a context, an owner | network |
| **nodes** | Operations with their fields, wires and flags | network |
| **layouts** | The canvas: pins, frames, reroutes, marks | presentation |
| **derived, comps** | Results tracked by recipe hash; comps reserved | evaluation |

Records carry integer **ids** from one counter, **asset.nextId**. A reference holds an id, never an array position. One body node seen through instances and repeats is an **occurrence**:

```json
{"at": [5, [6, 0], 9], "node": 31}
```

| | |
|---|---|
| `5` | instance 5 |
| `[6, 0]` | member 0 of repeat 6 |
| `9` | instance 9 |
| `31` | body node 31 |

*an at path, read from the root inward*

### Concepts

The arrows show which collection a reference field of each record points to:

| from | → to | label |
|---|---|---|
| comp | network | |
| layout | node | pins |
| layout | network | |
| derived | node | of |
| derived | source | |
| derived | binding | |
| network | node | |
| network | def | |
| node | network | |
| node | node | inputs, at |
| node | def | |
| node | type | |
| node | source | |
| node | store | |
| def | network | |
| def | library | |
| type | library | |
| source | binding | |

Layer colours of the graph: comp, derived — evaluation; layout — presentation; network, def, node, type — network; source, store, binding — data; library — white (none).

Colours give the layer; white is none. Between layers, arrows point toward data only. Inside the network layer, references go both ways.

### TNTF, TGTF and safetensors

A network is raised into TNTF and lowered into TGTF. Both bind the same safetensors keys, and neither holds a weight byte:

*[figure: figures/file-relations]*

```json
"asset": {"format": "tntf", "version": "0.1",
  "kind": "document", "model": {...}, "nextId": ...,
  "base": {"kind": "tgtf", "uri": "model.tgtf",
           "sha256": "...", "canon": "..."}}
```

Proposed (open question 2): while the canonical hash equals **base.canon**, the file is an unedited raise. Once they differ, TNTF owns the graph, and a TGTF lowered from it is a build product.

### Further resources

- Specification: TNTF master design document, version 0.1 (draft), in DesignDoc
- Companion: the TGTF 0.3 Reference Guide, in tgtf/tgtf-reference-guide
- Houdini pages that the spec cites (section 2.3), at [https://www.sidefx.com/docs/](https://www.sidefx.com/docs/):
  [networks](https://www.sidefx.com/docs/houdini/network/index.html),
  [flags](https://www.sidefx.com/docs/houdini/network/flags.html),
  [organizing](https://www.sidefx.com/docs/houdini/network/organize.html),
  [cooking](https://www.sidefx.com/docs/hdk/_h_d_k__op_basics__overview__cooking.html),
  [asset namespaces](https://www.sidefx.com/docs/houdini/assets/namespaces.html),
  [editing assets](https://www.sidefx.com/docs/houdini/assets/edit.html),
  [LOPs](https://www.sidefx.com/docs/houdini/solaris/about_lops.html),
  [takes](https://www.sidefx.com/docs/houdini/basics/takes.html)

**Tensormorph**

The page layout follows the glTF 2.0 API Reference Guide by Marco Hutter. glTF is a trademark of the Khronos Group Inc.

**Version 0.1a**
for the TNTF 0.1 draft
name: open question 1
This overview is non-normative!
© 2026 Tensormorph

---

## Page 2 — nodes | axes, types and sockets

### nodes

A node is one operation and the one tensor it produces. Every editable value is one of its fields.

```json
{"id": 6,
 "network": 0,
 "name": "logits",
 "type": 8,
 "inputs": [{"node": 4},
            {"node": 5}],
 "order": 5,
 "fields": {"over": ["D"]}}
```

*[figure: figures/node-anatomy]*

**name** is the output tensor. Type 8 is tm::Contraction::1. **inputs** holds one wire per port, and with no **out** the type is inferred.

Type ids read **namespace::Name::version** (open question 7). A file lists only the types it uses; an unknown type is kept, read-only. Categories:

| type | inputs | fn and fields | rule |
|---|---|---|---|
| `Elementwise` | a, b | `add sub mul div` | E |
| `Elementwise` | x | `exp log tanh rsqrt sigmoid` | E |
| `Reduce` | x | `mean sum max, axis` | R |
| `Contraction` | a, b | `over` | C |
| `Gather` | table, index | `axis` | G |
| `Slice` | x | `axis start stop to_axis` | S |
| `Reshape` | x | `to` | Rs |
| `Permute` | x | `perm` | P |
| `Rename` | x | `from to` | Rn |

Each id reads **tm::\<type>::1**. Reserved: **fn** sqrt, relu, gelu, erf; Transpose and Concat. Utility types: ModelInput, ModelOutput, the sources Parameter, Buffer, Constant, GroupInput and GroupOutput. Structure: Instance, Repeat (page 4), Opaque, and **tgtf::\<op>::1** for TGTF operators.

A field value has one of four forms:

| | |
|---|---|
| literal | `4, "D", ["D", "H"], 0.5, true` |
| reference | `{"ref": {"node": 12, "field": "opacity"}}` |
| parameter | `{"param": "lambda"}` |
| expression | `{"tel": "1 - a", "args": {"a": {...}}}` |

Literals are firm, the other three EXPERIMENTAL. References store ids, so a rename edits no expression. An expression has only numbers, names, + - \* /, min, max and parentheses.

**flags.bypass** passes input 0 through unchanged. **flags.freeze** (EXPERIMENTAL) keeps the output as a stored tensor tracked by a **derived** record. Display and template are layout marks (page 7).

Lowered to TGTF (A8), Elementwise becomes **map**, Reduce **reduce**, Contraction **contract**, Rename a **reshape** to the same shape, an instance a **group**, **block** or **layer**, a region with **lowersTo** one **normalize**, and a bypassed node nothing. Morph nodes are not lowered by default (page 8).

### axes, types and sockets

```json
"axes": [
 {"name": "B"},
 {"name": "T", "max": 1024},
 {"name": "D", "extent": 4},
 {"name": "V", "extent": 6}
],
"bindings": [
 {"id": 0, "name": "example",
  "values": {"B": 2, "T": 8}}
],
```

An axis has an **extent**, an **alias**, or neither: then it is symbolic, and a **binding** gives its extent. **example** holds the export's.

**min** and **max** bound a symbolic axis; **role** and **lane** say what it means. An alias, such as **q** for **T**, shares its target's extent.

**dtypes** are TGTF's: bool, u8, i8, i16, f16, bf16, i32, f32, i64, f64. A type is τ = (dtype, axes). Only declared nodes store it, in **out**:

```json
"out": {"dtype": "f32", "axes": ["D", "V"]}
"out": {"like": 0}    "out": {"like": "owner"}
```

Morph nodes take input 0's type or the target's. Others are inferred; an **out** on one is E-TYP-06.

No socket or wire record is stored. A wire is an entry of the consumer's **inputs**: `{"node": 4}`, or `null` when open. `"out": 1` reads a further output, foreign or opaque only (open question 20).

| | |
|---|---|
| ● | static extents |
| ◆ | a symbolic axis |
| ○ | open input |

| rule | node | output type |
|---|---|---|
| E | Elementwise | the operand with more axes |
| R | Reduce | axes(x) − [axis] |
| C | Contraction | (axes(a) − over) ++ (axes(b) − over − axes(a)) |
| G | Gather | axes(index) ++ axes(table)[1:] |
| S | Slice | axis replaced by to_axis |
| Rs | Reshape | to |
| P | Permute | axes(x) permuted by perm |
| Rn | Rename | from replaced by to |
| D | declared | out |
| B | bypassed | the type of input 0 |
| I | Instance | the def's result under the axis binding |
| Rp | Repeat | the member's; map mode is EXPERIMENTAL |

*[figure: figures/inference-rules]*

Diagnostics are never stored. The codes are stable:

| | | | |
|---|---|---|---|
| `TN-E01` | axis mismatch | `TN-E06` | unbound source |
| `TN-E02` | unknown axis | `TN-E07` | a cycle |
| `TN-E03` | extent mismatch | `TN-E08` | invalid name |
| `TN-E04` | dtype mismatch | `TN-E09` | TEL compile error |
| `TN-E05` | missing input | `TN-E10` | near match to a def |

Lowered, node 6 becomes a TGTF **contract**:

*[figure: figures/contraction-signature]*

```text
B T D , D V -> B T V
```

| | | |
|---|---|---|
| I | B, T | 2 × 8 = 16 |
| J | V | 6 |
| K | D | 4 |

shared: none, extent 1
cost 1 × 16 × 6 × 4 = 384
96 elements; axis B has role I

---

## Page 3 — networks and paths | sources and data binding

### networks and paths

Every edit lives in a network, and a network has one context, which decides its node catalogue.

```json
"networks": [
 {"id": 0, "context": "graph", "name": "demo",
  "owner": null},
 {"id": 1, "context": "graph", "owner": {"def": 0}},
 {"id": 2, "context": "graph", "owner": {"def": 1}},
 {"id": 3, "context": "morph", "name": "W morphs",
  "owner": {"node": 5}}
],
```

*[figure: figures/network-tree]*

A document has at most one root Graph network. A wire never crosses a network boundary: data enters and leaves through IO nodes.

| network | enters through | leaves through |
|---|---|---|
| root | Model Input, sources | Model Output |
| def body | Group Input, bound sources | one Group Output |
| Morph | Target and Source Tensors | one Output, W_eff |

| context | Houdini | what it edits | status |
|---|---|---|---|
| `graph` | SOP | the computation graph | complete |
| `morph` | COP | one target's morphs | complete |
| `tensor` | VOP | a tensor's values | reserved |
| `quantize` | TOP, ROP | the quantization recipe | reserved |

Extensions add contexts **TNTF_context_\<name>**: Merge, Intervene, Adapt and Pipeline.

| owner | the network is |
|---|---|
| `null` | the root Graph network |
| `{"def": id}` | the body of a def |
| `{"node": id, "at": [...]}` | owned by one occurrence |
| `{"turi": "model://..."}` | owned by a tensor elsewhere |

Owners, nesting and **paths** are proposed (open question 12). A node owns one network per context at most. Paths derive from names, never stored: a field follows **:**, an owned network **@**context:

```text
/blocks/1/ln_1/normalized
/blocks/0/ln_1/mean_:axis
/W@morph/C2:opacity
def:local::LayerNorm::1/normalized
```

`{"at": [[3, 1], 32], "node": 20}` reads:

*[figure: figures/occurrence-path]*

### sources and data binding

Values live in safetensors files, and the manifest stores only where to find them. A source is TGTF's record with the role **derived** and **group** added:

```json
"sources": [
 {"id": 0, "kind": "safetensors",
  "uri": "demo.safetensors",
  "role": "weights",
  "group": "weights"}
],
```

**role**: weights, capture or derived. **group** names a set of shards.

safetensors only: pickle files are rejected, since loading them can run code. No offsets are stored: the header owns them. Sources are read-only, and Tensormorph writes only new **derived** files.

A source node's **data** takes one of five forms:

| | |
|---|---|
| stored | `{"source": 0, "key": "head.weight"}` |
| scoped | `{"group": "weights", "key": "weight", "scoped": true}` |
| inline | `{"inline": [0.00001]}` |
| synthetic | `{"init": {"terms": [{"fn": "gaussian", "std": 0.02, "seed": 7}]}}` |
| reference | `{"ref": {"k": "match", "model": "demo", "rev": "9f1c0d3"}}` |

Inline data holds at most 64 elements. Without data a source opens unbound (TN-E06), and two nodes never bind one key (E-SRC-03).

A def body is stored once, yet each occurrence reads its own weights. The key joins the scopes along its path; the path joins the names:

*[figure: figures/scoped-key]*

**blocks** is the graph's word, **h** the checkpoint's.

A Morph network's Source Tensor names a tensor outside it by a reference of one of five kinds:

| k | fields | resolves to |
|---|---|---|
| `current` | - | the target, this revision |
| `match` | model, rev, store?, as? | same path, other revision |
| `tensor` | turi | one fixed tensor |
| `network` | network or turi | another network's W_eff |
| `init` | recipe | synthetic, target's shape |

**as: dequant** reads a packed copy. Network references nest at most 6 deep (E-MOR-05).

A **store** says where a revision may be found: key local, hf:\<org>, ssh:\<host> or file:\<name>, with kind, label, host, path, and never a credential. Proposed (open question 19): remote and quantized copies resolve outside the file, no new container.

**init** terms, one catalogue shared with TGTF (open question 6): rows, cols, rowMajor, colMajor, uniform, gaussian, torchLinear, kaiming, xavier, eye, trilMask, triuMask, diff, sin, cos, lowrank, tel. Defaults: scale 0.02, seed 7, freq 0.5, rank 4.

---

## Page 4 — subnetworks and digital assets

### defs, instances, repeats

A repeated module is a **def**: a body stored once, used by instances and repeats. TNTF stores the composite and derives the flat graph.

```json
"defs": [{"id": 0, "name": "local::LayerNorm::1",
  "display": "LayerNorm", "context": "graph",
  "origin": "module", "axisVars": ["A1"],
  "recognizer": {"moduleType": "LayerNorm"},
  "body": 1}, ...],
```

The interface is read from the body: its Group Input nodes are the data slots, its Parameter, Buffer and Constant nodes the bound slots, and what feeds its one Group Output the result.

```json
{"id": 32, "network": 2, "name": "ln_1", "type": 9,
 "def": 0, "order": 2, "tensor": "N1_{i}",
 "inputs": [{"node": 30}], "axes": {"A1": "D"},
 "bind": [{"slot": 11, "node": 31}],
 "names": [{"node": 12, "name": "g1_{i}"},
           {"node": 13, "name": "b1_{i}"}]}
```

**name** is the path segment, **tensor** the output's TEL name. **axes** binds axis variables, **bind** wires a bound slot to a source of this network.

```json
{"id": 3, "name": "blocks", "type": 10, "def": 1,
 "count": 2, "var": "i", "carry": 30,
 "tensor": "X_{i+1}", "scope": "h", ...}
```

Member 0 reads the repeat's input 0 on its carried slot 30, and each later member the previous one's output. In map mode (EXPERIMENTAL) members share inputs and stack on a lane axis.

A body node's flat name is the first that applies:

1. a **names** entry: g1_{i}, so g1_0
2. a slot wired by **bind**: the source, c_eps
3. the body's result: the **tensor**, Xf
4. else **tensor**.name: Xf.normalized

Overrides set flags for one occurrence of a shared body, as in the spec's example:

```json
{"overrides": [{"at": [[6, 2], 14], "node": 27,
                "flags": {"bypass": true}}]}
```

### shared defs and libraries

A def's users are its occurrences, repeats counted by **count**: def 0 has 2 × 1 + 1 = 3. A structural edit in a shared body is refused:

```text
mean_ is inside LayerNorm (3 users): changing a
shared def's structure needs Make single user or
Ungroup
```

A **set** of fn or type writes the body once, so it changes every user (edit all \<N>). **Make single user** copies the def as \<name>\<n>, version 1, for one instance. **Replace Body** raises the version and keeps the old body in **alternatives**.

Proposed (open question 7): nothing upgrades on load, and unlike Houdini no instance is unlocked and no upgrade handler runs: a handler is code.

**Promoted parameters** (EXPERIMENTAL): **params** lists name, kind and default; a body field reads `{"param": "lambda"}`, an instance sets lambda in its fields, and one value can drive several fields.

Raising recognizes structure once and stores it: face, signature, repeat, regions. Opening never runs it. An operation's signature reads

```text
<type>.<fn>(<input tokens>)<fields>
  -><dtype>[<axis tokens>]
```

with axis names renamed a0, a1, ... The shipped templates are TokenEmbedding, PositionEmbedding, GPT2Embeddings, LayerNorm, CausalSelfAttention, TransformerBlock, Linear, LinearTied, GPT2GELU, MLP, Transformer, LayerNormCore and Softmax.

A region def with **lowersTo** lowers to one TGTF **normalize**. A near match is TN-E10. A local name that is a TEL word gets an underscore: mean_.

A library (asset.kind library) holds types and defs with their bodies, and no root network. Export Group writes \<Def>.lib.tntf; Import Group adds its defs in one **library** edit. Documents copy the defs they use and open without libraries.

---

**Def 0's body** under A1 = D, all f32

*[figure: figures/layernorm-def]*

3 users bind A1 to D: rule I infers it once

*[figure: figures/repeat-expansion]*

| occurrence | flat name | key |
|---|---|---|
| `/blocks/0/out` | `X_1` | `-` |
| `/blocks/1/out` | `X_2` | `-` |
| `/blocks/0/ln_1/y` | `N1_0` | `-` |
| `/blocks/1/ln_1/normalized` | `N1_1.normalized` | `-` |
| `/blocks/0/ln_1/g` | `g1_0` | `h.0.ln_1.weight` |
| `/blocks/1/ln_1/b` | `b1_1` | `h.1.ln_1.bias` |
| `/blocks/0/ln_1/eps` | `c_eps` | `inline` |

---

## Page 5 — Morph networks

### Morph networks

A Morph network holds the morphs of one target: each morph is one node with all of its fields, its order is a wire, and its eye is the bypass flag. Proposed: one network per target, one part each, one undo history per document (open question 4).

*[figure: figures/morph-chain]*

Network 3 morphs W, node 5. Thick wires are the backdrops, one chain from A to W_eff (E-MOR-02). The Blend, node 43, writes every field:

```json
{"id": 43, "network": 3, "name": "C2", "type": 15,
 "inputs": [{"node": 42}, {"node": 41}], "order": 3,
 "out": {"like": 0}, "fields": {"label": "Blend 1",
  "mode": "normal", "opacity": 0.5, "fill": 1,
  "clip": false, "lock": false,
  "mask": {"from": "region", "on": true,
   "region": [[0, 1], [0, 2]], "density": 0.5,
   "feather": 0, "invert": false},
  "fx": [{"id": 1, "type": "noise", "on": false,
   "params": {"sigma": 0.01, "seed": 1}}],
  "params": {}}}
```

Today's morph record maps onto this node: kind is the type, name is fields.label (the node's own name, C2, is its tensor), the eye is flags.bypass inverted, and sources are wires into inputs 1 to k. closed, fxOpen, band and sel are view state.

Every field is written, so no library default can change the recipe. Defaults: mode normal, opacity 1 in [0, 1], fill 1 (−1 subtracts), clip and lock false. Lock blocks edits; it freezes nothing.

A Source Tensor holds one reference in data.ref (page 3); a packed copy adds a Dequantize node, and letters A, B, ... are derived for printing.

### the evaluation rule

```text
C₀ = A
Rₙ = Mₙ(Cₙ₋₁, fₙ · Lₙ)
Cₙ = Cₙ₋₁ + αₙ · Mdₙ · Kₙ · (Rₙ − Cₙ₋₁)
Mdₙ = 1 − dₙ · (1 − maskₙ)
Kₙ = [Cₙ₋₁ ≠ Cₙ₋₂] if clip is on, else 1
W_eff = the last Cₙ
```

Mₙ is the morph, Lₙ its source, α the opacity, f the fill and d the mask density; the mask comes from A. Morphs cook along the backdrop chain, so order is wiring; a bypassed morph gives Cₙ = Cₙ₋₁. Proposed (open question 5): K₁ = 1, and effects apply to Rₙ in list order, before the composite.

The example on row 0, columns 0 to 3 (17.5):

*[figure: figures/morph-window]*

\* Region rows 0 to 1, columns 0 to 2, read as half-open: an assumption of the example (open question 5). The noise entry is off: no effect. K2 = 1: clip is off.

The printed TEL is derived (R6), and print, parse, print is the identity. A block per visible morph is headed by its kind's label and fields.label:

```text
A = tm.ref("model://demo@1f0e2d3/head.weight")
B = tm.ref("model://demo@9f1c0d3/head.weight")
C0 = A
# 1 Range & Gamma · Range & Gamma 1
L1 = levels(C0, qlo=0.001, qhi=0.999, gamma=1)
C1 = lerp(C0, L1, 1 * M1 * K1)
# 2 Blend · Blend 1
L2 = B
C2 = lerp(C1, L2, 0.5 * M2 * K2)
W_eff = C2
```

The spelling is illustrative (17.5).

### kinds

| type | label | type | label |
|---|---|---|---|
| `Levels` | Range & Gamma | `GradientMap` | Colour Map |
| `Curves` | Value Curve | `Blend` | Blend |
| `Bc` | Shift & Spread | `Interp` | Interpolate |
| `HueSat` | Rotate & Norm | `Fill` | Fill |
| `ColorBalance` | Band Balance | `Versions` | Versions |
| `Invert` | Negate | `Linked` | Linked Tensor |
| `Posterize` | Bin to 2ᵇ Levels | `Expr` | TEL Expression |
| `Threshold` | Magnitude Prune | `(a def)` | Group |

Blend, Interp and Linked read one source, Versions several; GradientMap is view only. Each kind is a locked def of tm.morph, and a group an instance. AddMorphNode: net if new, then add and link. The eye emits mute; Merge Down keeps the network.

### modes

| mode | label | M(a, b) |
|---|---|---|
| `normal` | Replace | b |
| `darken` | Min Magnitude | smaller-magnitude operand |
| `multiply` | Multiply | a · b |
| `lighten` | Max Magnitude | larger-magnitude operand |
| `screen` | Soft OR | a + b − a b |
| `add` | Add | a + b |
| `difference` | Difference | \|a − b\| |
| `subtract` | Subtract | b − a |

a is the backdrop and b the filled source f · L. Subtract over a base checkpoint is a task vector. fields.mask builds a mask from A (region, threshold or range; density d), and fields.fx holds noise, mosaic and outline, each with its own on flag.

---

## Page 6 — edits and history | cooking

### edits and history

An edit ε takes a file F to F ∘ ε. Its inverse is computed when it is applied: (F ∘ ε) ∘ ε⁻¹ = F, byte for byte. A refused edit changes nothing; the history keeps 200 steps per document.

| kind | writes | inverse |
|---|---|---|
| `add` | a node, id from nextId | remove, with restore |
| `remove` | a node; inputs go null | add, with relink |
| `link` | one input wire | link, the previous wire |
| `set` | one field of one record | set, the previous value |
| `rename` | name, or tensor | rename back |
| `group` | def, body, instance | ungroup |
| `ungroup` | body nodes, flat names | group, the saved ids |
| `mute` | flags.bypass, override | mute, the old state |
| `layout` | one layouts value | layout, the old value |
| `library` | defs in or out | the opposite |
| `net` | a network in or out | the opposite |
| `batch` | all in order, or none | the inverses, reversed |

A **set** target is a collection and a key, such as `{"nodes": 12}`. Every inverse restores nextId.

Commands emit edits: Make Group one **group** (convex, one escaping output), Make single user a **library** add and a **set**, Link repair an **add** and a **link**, and a TEL draft one **batch**, "TEL edit".

Broken I-1 (unique flat names), I-2 (unique TEL ids) or I-6 (known axes) refuse the edit. I-3 to I-5 (glyphs, TEL words) raise a problem; I-7, a source without binding, is TN-E06. The file still opens.

The **canonical form** decides if two files mean the same graph: bypassed nodes are read through, ids become positions, operators sort topologically. Layouts, stores, ids and derived records are out.

Proposed: one record per line, keys sorted as RFC 8785, collections by id, UTF-8 and LF. Save, Open, Save then gives the same bytes, and a text diff is a record diff.

The canonical hash pins asset.base.canon, recipe hashes track derived records. History stays out of the file; a TNTF_journal sidecar is EXPERIMENTAL.

### cooking

Nothing cooks to open, draw, validate or edit a file. The cook model is EXPERIMENTAL: a request (the display mark, W_eff, a materialize command, a Tensor Job) pulls values from an output back; a node is a pure function of inputs, fields, bytes.

The file declares what a planner needs: wires, field and tensor references, types, cost classes, evaluators, derived records and data bindings. It stores no timing, no dirty bit and no value.

| edit | dirty set |
|---|---|
| layout, rename, (un)group | empty: no value changes |
| set on node N | N and downstream, in every occurrence of a shared body |
| link into node T | T and downstream |
| add, remove, mute | the consumers and downstream |
| a binding or source file | that source and downstream |
| a stale derived file | its node and dependents |
| a morph edit | downstream in its network; with morphs applied, the owner's users |

Each type's library declares an evaluator class: engine, tel-0.2, reference (often on a window) or view; the file never chooses. Today tel-0.2 runs Negate and five Blend modes, the rest reference.

A **derived** record tracks one stored result: of, source and key, the recipe hash, the evaluator and a label. Kinds: frozen (the freeze flag), materialized (Merge Down, Flatten), capture (a recorded run). A missing file or a changed sha256 makes it stale.

The recipe hash covers type, fn, resolved fields, input recipes and source keys with file hashes: grouping and renames leave it, upstream edits not.

Every shown number carries one label: exact, sampled (at most 64 × 64 today), summary, pending or stale, plus · synthetic when its cone is synthetic.

Comps, named field overrides like Houdini takes, are reserved; a 0.1 reader keeps and ignores them.

### one edit and its exact inverse

*[figure: figures/edit-inverse]*

```json
{"kind": "add",
 "node": {"network": 0, "name": "act", "type": 6,
          "fn": "tanh", "inputs": [{"node": 4}],
          "order": 4},
 "relink": [{"node": 6, "port": 0}]}
```

Applied, it takes id 45 from nextId, which becomes 46, and points input 0 of logits at act. act infers f32 [B,T,D] by rule E; logits keeps [B,T,V]. The file is no longer an unedited raise (page 1).

```json
{"kind": "remove", "node": 45,
 "restore": [{"node": 6, "port": 0,
               "from": {"node": 4}}]}
```

Computed when the edit is applied. Undo deletes node 45, points logits back at ln_f, and resets nextId to 45: the bytes equal the bytes before, so redo takes id 45 again.

---

## Page 7 — TEL projections | layout and presentation

<!--
The TEL text is printed by the prototype (nodes/tel.js, printFlat and
printStructured) from viewport/graphs/demo.tntf; lines are copied verbatim,
and the gray lines (here: the lines starting with "...") mark what is left out.
-->

### TEL projections

The network is the source of truth: TEL and LaTeX are printed from it. A file stores TEL only where a user typed it into a field.

| | form | printed from |
|---|---|---|
| **T♭** | flat: a statement per op | the expanded network |
| **T** | grouped: a text per def | defs, instances, repeats |
| **L** | LaTeX | T♭ |

T♭ and T are edit sources, L never. T♭ prints axis lines, declarations and statements; a bypassed node or one with an open input is left out. For the demo, the prototype prints 74 lines:

```text
axis B
axis T                                   4 axis lines
axis D = 4
axis V = 6
X_0 : f32[B,T,D]
... 40 declarations in all, 39 tensors
c_eps : f32
c_eps := 0.00001
... 30 statements, one per operation
Xf_normalized = Xf_centered * Xf_rstd
Xf_scaled = Xf_normalized * Xf_g
Xf = Xf_scaled + Xf_b
logits = Xf @ W
```

T prints one text per def, then the calls. Expanding every call MUST give T♭ again, character for character:

```text
LayerNorm(X_0, eps, g, b) := scaled + b where
  mean_ := mean(X_0, axis=D)
  centered := X_0 - mean_
  sq := centered * centered
  var := mean(sq, axis=D)
  shifted := var + eps
  rstd := rsqrt(shifted)
  normalized := centered * rstd
  scaled := normalized * g
... Block, Blocks, the axis lines, the declarations
X_2 = Blocks(X_0, c_eps, g1_0, b1_0, g1_1, b1_1)
Xf = LayerNorm(X_2, c_eps, Xf_g, Xf_b)
logits = Xf @ W
```

Stored TEL has three places: an Expression morph's text, an init term with fn tel, and a tel field value. It is parsed, never run (E-TEL-01).

An applied draft is one batch, "TEL edit", diffed by output symbol: a changed right side is a **set** and a **link**, a new left side an **add**, a gone one a **remove**, and a new name a **remove** and an **add**.

Σ, the symbol table, is an index queried per module: TEL id, glyph, type, producer, module and β (the binding) all derive from the file.

Verify reports, never repairs: D1 and D2 round trip T♭ and T, D3 compiles, D4 decodes L, D5 checks stored equations, and D6 is numeric: unedited, it passes when base.verification passed; after an edit it reports "not re-verified". f32 tolerance: 1.3e-6 relative, 1e-5 absolute.

### layout and presentation

Layout is document data in its own layer and never changes what a network means. View state never enters the file. The demo's layout:

```json
{"id": 0, "network": 0, "direction": "RIGHT",
 "pins": [{"node": 3, "x": 240, "y": 0}],
 "frames": [], "reroutes": [],
 "display": {"node": 6}, "templates": []}
```

*[figure: figures/canvas-layout]*

Only node 3 is pinned; the other positions are computed, a layered layout in model order. The display mark (EXPERIMENTAL) names node 6.
\* Illustrations: the demo has no frame or reroute.

| field | holds |
|---|---|
| `direction` | RIGHT, the default, or DOWN (proposed) |
| `pins` | {node, at?, by?, x, y} |
| `frames` | {id, label, members, color?} |
| `reroutes` | {id, to, at?, port or slot, seq, x, y} |
| `notes` | sticky notes (EXPERIMENTAL) |
| `collapsedNodes` | nodes drawn collapsed |
| `hiddenSockets` | {node, at?, port} |
| `display` | and templates: marks (EXPERIMENTAL) |
| `opening` | {collapsed, weights} |

A network has at most one layout (E-LAY-01), and item ids come from asset.nextId.

A layout key is `{"node": id}`, with **at** for one occurrence of a shared body: every drawn thing is a node record. A pin without **at** applies to every occurrence, and a repeat index may be "\*".

| canvas key today | TNTF node |
|---|---|
| `n:<out>` | the operator node |
| `src:<tensor>@<op>` | the source, by its consumer |
| `in:<t>, out:<t>` | Model Input or Output |
| `g:<group>` | the instance or repeat |
| `gin, gout` | Group Input or Output |

Frames, reroutes and notes are layout records, never nodes: no canonical form, revision or cook sees them. Frames nest as a forest (E-LAY-04); colours on frames and notes are EXPERIMENTAL.

**display** names the node the viewport shows and **templates** the ghosts. Setting one is a **layout** edit, and it may start a cook.

**opening** holds the folds and the Weights overlay an importer wrote; without it, groups of depth 3 or more open folded. Layout is what a second person must see the same way. Folds after opening, the camera and the selection are view state.

---

## Page 8 — scale | pipeline | validation and security

<!--
The rule counts of 15.2 were recounted from the rule table: 66 rules,
14 at level P, per family as printed.
-->

### scale

The manifest grows with unique structure and with what a user changed, not with layers or parameters.

*[figure: figures/record-counts]*

distilgpt2 has 385 operations, 475 tensors, 13 defs, 85 instances and one repeat of 6. Sharing drops 5 of 6 block bodies, the second LayerNorm and 3 of 4 Linear bodies in a block.

Node records grow with each def's body, counted once; inference and the canonical hash with defs × axis bindings. Opening reads the root and the def records only, and a flat TGTF grows with occurrences.

A dense 8B model, 32 layers assumed: a flat TGTF of about 6,700 records (1.3 MB) against about 200 in TNTF (40 KB, an estimate). 64 layers change one integer.

DeepSeek-V3 has 58 × (256 + 1) = 14,906 expert occurrences: 234,082 flat records (about 47 MB) against about 300 in TNTF (60 KB, an estimate). Map repeats are EXPERIMENTAL; without them, the experts are 14,906 instances, about 3 MB in parts.

For the editor, a def is TGTF's stored layer and a repeat its count. Lazy lowering (EXPERIMENTAL) emits the TGTF part of one module.

| budget | target |
|---|---|
| root manifest, each part | 8 MB uncompressed |
| weights read to open, edit | 0 bytes |
| inference, distilgpt2 | under 50 ms |
| a menu, DeepSeek-V3 size | 16 ms, 95th percentile |
| bypass chain, nesting | 64 nodes, 6 references |
| inline constant, undo | 64 elements, 200 steps |

### pipeline

From PyTorch, export a TGTF and raise it (A7), or walk the exported graph directly: nodes by the table below, recognition, safetensors. Module stacks become instance paths; whatever cannot be lowered is an Opaque node.

| TGTF | TNTF node | when, else foreign |
|---|---|---|
| `contract` | Contraction | symbols map to axes |
| `reduce` | Reduce | one symbol; mean, sum, max |
| `map` | Elementwise | fn in the catalogue |
| `normalize` | region instance | softmax or layernorm |
| `permute` | Permute | always |
| `reshape` | Rename, Reshape | always |
| `slice` | Slice | one dimension, step 1 |
| `gather` | Gather | i64 index, axis 0 |
| `expand ...` | tgtf::\<op>::1 | foreign in 0.1 |
| `opaque` | Opaque | always; origin kept |

expand ... is expand, concat, stack, split, diagonal and scatter. Raise keeps origin and hash; the ids go to an id map (EXPERIMENTAL). Presentation and stats are not raised: the TGTF keeps them.

Lowering (A8) writes a build product, marked TNTF_lowered with the canonical hash. TNTF to TGTF to TNTF keeps the Graph's canonical form, unless the file uses field references, promoted parameters or freezes (a 0.1 limit). Layout and Morph networks are lost (argued, not run).

Importing today's files (A6, A9) must keep the counts of distilgpt2, the M1 gate: 385 operations, 475 tensors, 13 defs, 85 instances, 82 bindings, and the stack × 6 as one repeat.

Open checks the DOC rules, infers the network on screen and draws; no weight byte is read. Save writes changed parts canonically and atomically, and never writes weights, captures or a library.

Versions are MAJOR.MINOR: a higher MAJOR is rejected, a higher MINOR opens read-only with TN-READONLY. Unknown keys and extensions stay.

### validation

66 rules. A file failing one at level E breaks the format: it may be shown read-only, never edited. Level P, an unfinished network, opens, and lowering and cooking wait for it. Per family, (n) at P:

| | | | | |
|---|---|---|---|---|
| DOC 5 | SRC 5 (3) | AX 4 | TYP 6 (5) | REG 2 |
| NOD 7 (1) | NET 6 | DEF 10 | MOR 6 | REF 3 (1) |
| TEL 2 (1) | LAY 4 | DRV 3 (1) | LIB 2 (1) | JRN 1 (1) |

| | |
|---|---|
| `W-01` | the root or a part is above 8 MB |
| `W-02` | not in canonical serialization |
| `W-03` | a glyph not unique or joined, a TEL word |
| `W-04` | an opaque or foreign node |
| `W-05` | a derived recipe differs from the current |
| `W-06` | a def without users, an unchecked pin |
| `W-07` | a source without sha256 |

### security

TNTF keeps TGTF's policy and adds the threats a recipe format brings:

| | |
|---|---|
| code in weights | safetensors only, no pickle |
| code in the manifest | nothing runs; fixed grammars parse |
| a hostile library | pinned by hash; core names reserved |
| path traversal | no .. segment, no absolute path |
| network requests | allowed origins only; ssh per host |
| forged offsets | ranges checked against the header |
| expansion bombs | no eager expansion; depth capped |
| arithmetic overflow | checked 64-bit math (E-DOC-03) |
| unbounded walks | bypass 64, references 6, no cycles |
| tampering | sha256 on sources, parts, libraries |
| misattributed values | evaluator and recipe on each result |

No field is evaluated as code (R14).
