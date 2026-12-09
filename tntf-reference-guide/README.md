# TNTF 0.1 Reference Guide in LaTeX

An 8-page poster quick reference for the TNTF 0.1 draft (Tensor Nodes Transmission Format). It follows the layout
of the TGTF 0.3 Reference Guide in `../../tgtf/tgtf-reference-guide`. The guide is non-normative. The source of truth
is the TNTF master design document, version 0.1 (draft), in `DesignDoc/`. The built PDF is
`tntf01-reference-guide.pdf`.

## Build

```sh
latexmk tntf01-reference-guide.tex        # uses XeLaTeX (see latexmkrc)
latexmk -c                                # remove the auxiliary files, keep the PDF
# or, by hand (two runs are needed because of TikZ "remember picture"):
xelatex tntf01-reference-guide.tex
xelatex tntf01-reference-guide.tex
```

You need XeLaTeX with these packages:
- `fontspec`
- `tikz`, with the `arrows.meta`, `calc`, `fadings`, `patterns` and `svg.path` libraries
- `xcolor`, `graphicx`, `geometry`, `hyperref` and `xparse`

### Fonts

| Role                       | Used if installed | Fallback (metric-compatible) |
|----------------------------|-------------------|------------------------------|
| Text                       | DejaVu Sans       | (required)                   |
| Code listings              | Courier New Bold  | Liberation Mono Bold         |
| Page header and footer     | Calibri           | Carlito                      |

The fallback fonts have the same character widths, so lines keep their length. DejaVu Sans also supplies the
symbols the text uses: subscripts such as `Cₙ₋₁`, `α`, `ε`, `∘`, `≠`, `Σ`, `β` and `♭`.

## Layout of the sources

```
tntf01-reference-guide.tex   main file: loads the package, inputs the 8 pages
tntfref.sty                  layout machinery: fonts, colours, environments, canvas helpers
pages/page1.tex ... page8.tex   one file per page, organized by panel and section
figures/*.tex                TikZ figures, one per file (index below)
```

| Page | Content |
|------|---------|
| 1 | TNTF at a glance: the collections by layer, ids and occurrences, the concepts graph, TNTF, TGTF and safetensors |
| 2 | nodes (the record, types and categories, field values, flags, lowering) and axes, types and sockets (dtypes, inference rules, diagnostics, a contraction lowered) |
| 3 | networks and paths (contexts, owners, paths, occurrences) and sources and data binding (data forms, scoped keys, references, stores, init) |
| 4 | defs, instances and repeats (flat names, overrides) and shared defs and libraries (users, Make single user, recognition); the LayerNorm body; what a repeat saves |
| 5 | Morph networks: the network and its nodes, the evaluation rule on the window of spec 17.5 and its TEL, kinds and modes |
| 6 | edits and history (the twelve kinds, invariants, canonical form) and cooking (dirty sets, evaluators, derived records, labels); one edit and its exact inverse |
| 7 | TEL projections (T♭ and T as the prototype prints them, stored TEL, drafts, Σ, Verify) and layout and presentation (the layout record, keys, marks, view state) |
| 8 | scale (record counts, budgets), pipeline (export, the raise table, lowering, import, Open and Save, versions), validation and security |

## How a page is written

Each page is a fixed poster layout. A page is a `refpage` environment. Everything inside it is placed in
**points measured from the top-left corner of the page**, with y going down. These are the numbers a PDF viewer
shows.

```latex
\begin{refpage}{6}

\panel{cNetwork}(15.2,23)(297.2,562)       % rounded coloured panel

\begin{txt}[size=14.42,font=\bfseries](20.8,37.7)
edits and history
\end{txt}

\begin{txt}(20.8,53.6)                     % (x,y) = start of the first baseline
An edit ε takes a file F to F ∘ ε. Its inverse is
computed when it is applied: (F ∘ ε) ∘ ε⁻¹ = F,
\end{txt}

\panel{codegray}(18.9,658)(293.5,716)
\begin{json}(22,668)                       % code listing, printed as typed
{|"kind"|: "add",                           % |...| = blue property name
 ...
\end{json}

\input{figures/edit-inverse}               % figures use the same coordinates
\end{refpage}
```

* **`txt`**: every source line is one printed line. Spaces are kept as typed, and there is no hyphenation or
  justification. Options: `size` (default 10.3), `skip` (baseline distance, default 1.25 x size), `color`, `font`
  and `align`. A blank line inside a block collapses: start a new block for a new paragraph, or write `\mbox{}` for
  an empty table cell. Escape `\_ \% \& \# \{ \}`, also in `\ttfamily` blocks, and use no math mode.
* **`json`**: the same, in Courier at 8.24 bp. Braces and brackets are literal. `|...|` marks blue property names,
  so write `abs(v)`, not `|v|`, in a listing. `«` and `»` act as braces if a command is needed. Keep listings ASCII.
  Plain-ASCII TEL is set with `json` too; TEL with `·` goes in a `txt` block with `\ttfamily`.
* **Drawing**: plain TikZ in the same coordinate system, plus these helpers:
  - `\panel`, `\pill`, `\conceptnode`, `\nodebox` and `\bytefield`;
  - the styles `graph arrow`, `short arrow`, `ref arrow`, `ref arrow small` and `fig arrow`, and the labels
    `lbl`, `mlbl` and `glbl`;
  - `\axchip[fill][w](x,y){axis}`, an axis name on a chip.
* **Canvas drawings**: `\cnode[options](x,y){name}` draws a TensorNodes editor node with its top-left corner at
  (x, y): `id`, `w`, `h`, `cat` (a category colour), `type` (a second, gray line), `tau` (under the box), `ins` (one
  socket shape per input: `c` a circle for static extents, `d` a diamond for a symbolic axis, `o` and `od` hollow
  for an open input) and `out` (`n` for none). It names the coordinates `(id-in1)`, ..., `(id-out)`, `(id-n)`,
  `(id-s)` and `(id-c)`. `\wire[keys](a)(b)` joins two of them; the style `backdrop` draws a Morph network's
  backdrop wire.
* **Lattice drawings**: the scope style `lattice={x}{y}{cell}` and `\latticecube[edge](x,y,z){colour}` are kept
  from the TGTF guide. No page of this guide uses them yet. Draw cubes back to front.
* Brace every `\foreach` body that calls a macro. Without braces, pgffor ends the body at the next `;`.

To edit text, change the lines inside a `txt` block. Line breaks are explicit, so a longer line just becomes
longer. Check that it still fits its panel with the TGTF guide's checker:
`python3 -I ../../tgtf/tgtf-reference-guide/widthcheck.py pages/page*.tex` measures every `txt` and `json` line with
the real font metrics and lists each line that leaves its panel (it needs `fonttools`). It does not see two columns
of one table running into each other, so look at the page as well. To move a block, change its `(x,y)`.

## Figure index

The numbers in the figures come from the worked examples of spec section 17, from section 14, or from prototype
runs on `tensormorph/ui/activity_bar/viewport/graphs/demo.tntf`, whose manifest is that of spec 17.6. Each figure's
header comment says what it shows and where each number comes from.

| Figure | Page | Shows | Numbers from |
|--------|------|-------|--------------|
| `tntf-icon` | 1 | three editor nodes and two wires, the title icon | none |
| `tensormorph-logo` | 1 | the Tensormorph logo, redrawn with `svg.path` | `tensormorph-icons/Tensormorph-Logo.svg` |
| `file-relations` | 1 | model.tntf, model.tgtf and model.safetensors: raise (A7), lower (A8), the shared keys | 3.1, 3.2, 3.8 |
| `node-anatomy` | 2 | node 6 `logits` as the editor draws it, each field arrowed to its place | 5.5, 6.1, 17.3, 17.6 |
| `inference-rules` | 2 | rules E, R and C on named axes: `centered`, `mean_` and `logits` | 5.6, 17.1, 17.3 |
| `contraction-signature` | 2 | node 6 lowered to a TGTF contract: I {B,T} 16, J {V} 6, K {D} 4; 96 elements, cost 384 | 17.3, 17.6 |
| `network-tree` | 3 | the four networks of the demo and their owners | 7.1 to 7.3, 17.6 |
| `occurrence-path` | 3 | `{"at": [[3, 1], 32], "node": 20}` as nested scopes: `N1_1.normalized` | 3.3, 17.2 |
| `scoped-key` | 3 | the path `/blocks/0/ln_1/g` against the key `h.0.ln_1.weight` | 4.4, 17.2 |
| `layernorm-def` | 4 | the 14-node body of def 0 with its axes under A1 = D | 17.1, 17.6 |
| `repeat-expansion` | 4 | 26 node records against 30 operations and 39 tensors; 200 blocks: 2,010 operations, the same 26 records | 17.2 |
| `morph-chain` | 5 | Morph network 3, nodes 40 to 44, and its backdrop chain | 17.5, 17.6 |
| `morph-window` | 5 | row 0, columns 0 to 3: C1, L2, R2, M, Md, weight and C2 = [0.75, 0, 0.4375, 1.75] | 17.5 |
| `edit-inverse` | 6 | the edit of 17.4 and its inverse: nextId 45, 46, 45; the dirty set {logits, Model Output} | 17.4 |
| `canvas-layout` | 7 | the root network under its layout: RIGHT, node 3 pinned at (240, 0), display on node 6 | 13, 17.6 |
| `record-counts` | 8 | distilgpt2 (the "demo model" of spec 14.2): 560 records (about 112 KB) against about 150 to 200 (about 30 to 40 KB); a repeat is one record | 14.1, 14.2 |

The TEL text of page 7 is printed by the prototype (`nodes/tel.js`, `printFlat` and `printStructured`) from
`demo.tntf` and copied verbatim; gray lines mark what is left out. Its 74 lines of T♭ are 4 axis lines, 40
declarations (39 tensors) and 30 statements, which matches the 30 operations and 39 tensors of spec 17.2.

Choices made only for the figures:
- The page 1 concept graph is laid out to avoid crossings, not in strict layer rows; the library pill is white,
  because a library belongs to no layer.
- The page 1 asset listing with `base` is a sketch with `...`: the demo has no base.
- `node-anatomy` draws node 6 by hand. Listings follow the spec's reading order; they are not canonical bytes.
- The axis chip colours (`axB`, `axT`, `axD`, `axV`) are kept apart from the role colours.
- `contraction-signature` draws the operands at 3.2 bp per unit; `repeat-expansion` draws bars at 2.6 bp per unit
  and cuts the 2,010 bar; `record-counts` draws 0.42 bp per record, solid to 150 and hatched to 200.
- `network-tree` sums up the LayerNorm body as "9 ops" and writes owners short ("def 1" for `{"def": 1}`).
- `scoped-key` is an extra figure, not in the spec.
- `layernorm-def`, `morph-chain`, `edit-inverse` and `canvas-layout` place their nodes by hand. Socket shapes
  follow 5.5. `canvas-layout` claims no coordinate except the pin.
- `morph-window` tints value cells with 40 % of `heatPos` or `heatNeg` per unit, and weight cells gray at 30 % per
  unit. Its half-open region mask is the example's own assumption (spec 20.1, question 5).
- `edit-inverse` outlines the dirty set in `cActive`; `canvas-layout` marks the display node in blue.
- `canvas-layout` draws a frame and a reroute as illustrations, marked with `*`: the demo has none. The reroute
  sits on the W to logits wire, an `inputs` wire that a reroute's `to` and `port` can name.
- `canvas-layout` draws a bound slot like an input socket: c_eps is wired to the eps slot of `blocks` and `ln_f`,
  which the file states as `bind`, not as `inputs`.

## Credit

The page layout follows the glTF 2.0 API Reference Guide by Marco Hutter. glTF is a trademark of the Khronos Group
Inc. The guide copies no glTF text, figures, logos or colours.
