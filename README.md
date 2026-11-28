# Coloring Graph Visualizer

<<<<<<< HEAD
An interactive, in-browser tool for exploring **coloring graphs** C_k(G). Start from a base graph G (default: the complete bipartite graph K₃,₃ with k = 3 colors), click edges to delete them, and watch the 3D coloring graph recompute and re-render live. Multiple panels let you try different edge deletions side by side and compare them.

Everything lives in a single file, [index.html](index.html). There is no build step and no install.
=======
An interactive browser-based tool for exploring how the structure of a **coloring graph C_k(G)** changes when edges are removed from a base graph G. Built as an aid to research on graph coloring reconfiguration, specifically Sara Krehbiel's research.
>>>>>>> 88eeafbfedefd752c26f7d2a0f4f3c5c7d8f9992

---

## Quick start

<<<<<<< HEAD
1. Open `index.html` in a modern browser (Chrome recommended).
2. You need an internet connection the first time, because the two libraries load from CDNs (see [Dependencies](#dependencies)).
3. Use the page:

| Control | What it does |
|---|---|
| **Click an edge** in an "Original graph" pane (left) | Deletes that edge from G for that panel. The "Coloring graph" pane (right) recomputes immediately. Deletion is permanent for that panel; there is no undo. |
| **Add Panel** button | Adds a new row that starts again from the full original graph, so you can try a different set of deletions and compare. |
| **Show Analysis** button | Toggles a glass overlay (bottom-right) with per-panel statistics. It updates live as you delete edges. |
| **Drag** in a coloring-graph pane | Rotates the 3D view. Scroll to zoom. |
| **Hover** a node | Shows its coloring as `vertex:color` pairs, e.g. `A:0 B:0 C:0 D:1 E:2 F:1`. |
| **Legend** (top-right) | Explains the node colors. |
=======
Given a fixed graph G and a number of colors k=3, the **coloring graph C_k(G)** is a graph where:
- Every **node** is a proper k-coloring of G
- Every **edge** connects two colorings that differ by exactly one vertex recolor

This tool lets you modify G by removing edges and immediately see how C_k(G) responds — specifically, where high-degree nodes appear or shift, and how the overall connectivity structure changes depending on *which* edges you remove.
>>>>>>> 88eeafbfedefd752c26f7d2a0f4f3c5c7d8f9992

To reset a panel, reload the page or add a fresh panel.

### Reading the picture

Each node in the right-hand pane is one proper coloring of G. Two nodes are joined when the colorings differ at exactly one vertex.

| Node color | Meaning |
|---|---|
| 🟢 Green | Degree at or above the average, so this coloring has many recoloring options (a hub) |
| 🟡 Yellow | Degree above 0 but below average |
| 🔴 Red | Degree 0, an isolated coloring with no legal single-vertex recolor |
| 🟣 Magenta (larger) | **Cut coloring** (articulation point). Removing it would disconnect the coloring graph |

### The analysis panel

For every panel it reports:

- **Removed edges**: how many edges you have deleted from G.
- **Colorings**: the number of proper k-colorings (the node count of C_k(G)).
- **Degree distribution**: a map of `degree → how many colorings have that degree`.
- **Average degree** of C_k(G).
- **Node degree breakdown**: the percentage of nodes that are green, yellow or red.
- **Bottlenecks**: the number of cut colorings, or "none" if there are none.

---

## Changing the graph or the number of colors

Edit the "Graph sample data" block in the `<script>` of `index.html`.

The default is K₃,₃, built from two vertex sets:

<<<<<<< HEAD
=======
---

## Features

- **Multi-panel comparison** — press `+` to add panels, each starting from the original graph G with edges you can click to remove
- **Live coloring graph** — C_k(G) recomputes and re-renders in 3D after every edge removal
- **Degree-based color coding** — nodes in C_k(G) are colored green (high degree / bottleneck), yellow (below average degree), or red (isolated)
- **Analysis panel** — glass overlay showing colorings gained/lost and edges removed per panel, for direct comparison across modifications
- **3D force-directed layout** — coloring graphs render in interactive 3D (drag to rotate) so cube structure is visible rather than a tangle of intersecting lines

---
FILE STRUCTURE
project/
├── index.html # Main application — open this in Chrome
│     K3,4 graph with multi-panel comparison,
│     3D coloring graph visualization, articulation
│     point detection, and analysis overlay
├── myProj.html # Earlier prototype — K3,3 with Cytoscape 2D
│     coloring graph (kept for reference/comparison)
└── README.md
---

## How to Run

### Browser tool (`myProj.html`)
No installation needed. Open `myProj.html` directly in Chrome or click the link `https://shrimayi1408.github.io/bipartiteColorings/`

- The first panel loads automatically with the default graph
- Click any edge in the left (base graph) panel to remove it — the coloring graph on the right updates immediately
- Press `Add Panel` to add a new modification starting fresh from the original graph
- Press `Show Analysis` to open the comparison overlay

To change the graph, edit these lines near the top of the `<script>` block in `myProj.html`:
>>>>>>> 88eeafbfedefd752c26f7d2a0f4f3c5c7d8f9992
```javascript
const m = ['A', 'B', 'C'];          // left side
const n = ['D', 'E', 'F'];          // right side
const vertices = [...m, ...n];
// every left vertex is joined to every right vertex
const k = 3;                        // number of colors
```

- **Different complete bipartite graph:** change the lengths of `m` and `n`. For example, K₂,₃ uses `m = ['A','B']` and `n = ['C','D','E']`.
- **A different k:** change `k`.
- **An arbitrary graph:** replace the `edges` array with your own list of pairs, such as `[['A','B'], ['B','C']]`, and make sure `vertices` lists every vertex. The adjacency list is derived from `edges` automatically.

**Size limit.** Colorings are enumerated by trying all k^|V| assignments and keeping the proper ones. That is fine for graphs of about 8–10 vertices at k = 3, but it grows exponentially. The coloring graph also gets visually dense very quickly, so start small.

---

## The graph theory

### Proper colorings and the coloring graph

A **proper k-coloring** of a graph G assigns each vertex one of k colors so that no edge joins two vertices of the same color.

The **coloring graph** C_k(G) is a graph built from those colorings:

- **Nodes:** every proper k-coloring of G.
- **Edges:** two colorings are adjacent if they differ at **exactly one vertex** (a single legal recoloring).

C_k(G) is the "space of moves" for recoloring G one vertex at a time. This is the setting of *graph coloring reconfiguration*.

### Concepts explored in this project

| Concept | Where it shows up in the tool |
|---|---|
| **Complete bipartite graphs K_{m,n}** | The default base graph. Its chromatic number is 2, so k = 3 gives one **surplus color** (k > χ(G)). |
| **Flippable vertices** | A vertex is flippable at a coloring if some other color is not used by any of its neighbors. These flips are exactly the edges of C_k(G). |
| **Connectivity / k-mixing** | G is *k-mixing* when C_k(G) is connected, meaning any coloring can be reached from any other by single-vertex recolors. |
| **Cut colorings** | A coloring whose removal disconnects C_k(G). These are the magenta nodes, found as articulation points. |
| **Biconnectivity** | If C_k(G) has no articulation points, it is biconnected. The Analysis panel reports "none" in that case. |
| **Degree and bottlenecks** | A node's degree is its number of recoloring options. High-degree nodes are hubs; zero-degree nodes are frozen colorings. |
| **Edge deletion** | Deleting edges from G loosens constraints, so there are more colorings and the shape of C_k(G) changes. The tool lets you compare *which* edges you remove. |

### How cut colorings are detected

The tool runs **Tarjan's articulation-point algorithm** (a single DFS, O(V + E)) on C_k(G). During the DFS it tracks, for each node u:

- `disc[u]`: the DFS discovery time.
- `low[u]`: the lowest discovery time reachable from u's subtree using at most one back edge.

A node u is an articulation point if either:

1. u is the DFS root and has two or more DFS children, or
2. u is not the root and has a child v with `low[v] >= disc[u]`, meaning v's subtree cannot get around u.

### The research question

> Does it matter whether you remove edges at the busiest vertex of G or at a less-connected one?

Using multiple panels, you can delete a different edge in each, then compare the average degree, the degree distribution, and the hub/bottleneck structure in the analysis overlay. Removing edges at high-degree vertices tends to produce hub-dominated coloring graphs, while removing edges at lower-degree vertices spreads connectivity more evenly.

### Background reading

- **Krehbiel et al., "Cut-Colorings in Coloring Graphs" (2019).** Defines cut colorings. For k = 3, a 3-mixing graph has no cut coloring, so with k = 3 the structural changes you see are in *shape* (degree distribution, hubs), not in the coloring graph fragmenting.
- **"Coloring Graphs as Complete Invariants" (2025).** With surplus colors (k > χ(G)), C_k(G) determines G uniquely.
- **Ardila, Owen, Sullivant, "Geodesics in CAT(0) Cubical Complexes" (2011).** C_k(G) can be given the structure of a cube complex. A set of independent, simultaneously flippable vertices spans a cube. This is the motivation for studying cube structure, though the visualizer itself shows only the underlying graph.

---

## How the code is organized

All logic is in the `<script>` block of [index.html](index.html).

| Function | What it does |
|---|---|
| `enumerateColorings(vertices, edges, k)` | Generates every k^|V| assignment recursively and keeps the proper ones |
| `flippableVertices(coloring, vertices, adjacencyList, k)` | For each vertex, lists the alternative colors it could legally take |
| `ckey(coloring)` | Turns a coloring into a canonical string key for set lookups |
| `buildColoringGraphAdj(...)` | Builds C_k(G) as an adjacency map (`Map<key, key[]>`) |
| `outDegree(ckAdj)` / `degreeDistribution(ckAdj)` | Per-node degree, and a histogram of degrees |
| `findArticulationPoints(ckAdj)` | Tarjan's algorithm, which returns the set of cut colorings |
| `degreeColorCode(...)` | Assigns the green / yellow / red / magenta color and size to each node |
| `recomputePanel(panelIndex)` | Rebuilds the panel's C_k(G) after an edge deletion and updates the 3D view |
| `createOriginalGraph` / `createColoringGraph` / `addPanel` | Create the Cytoscape (base graph) and 3D force-graph (coloring graph) views for a panel |
| `buildAnalysisHTML()` / `degreeBreakdown(...)` | Build the content of the analysis overlay |

The code uses adjacency lists and a hash set of valid colorings. Checking whether a recoloring is legal is therefore an O(1) lookup rather than a scan.

---

## Dependencies

Loaded from CDNs by script tags in `index.html`:

- [Cytoscape.js 3.28.1](https://js.cytoscape.org/): interactive 2D base graph, with clickable edges.
- [3d-force-graph](https://github.com/vasturiano/3d-force-graph): 3D force-directed rendering of C_k(G).

No Python, Node or other tooling is required.

---

## Limitations and ideas

- Edge deletion only; there is no edge addition or undo.
- Brute-force enumeration limits it to small graphs.
- The 3D layout is force-directed, so it needs a moment to settle. The view zooms to fit when the layout stops.
- Possible extensions: edge addition, a vertex or k picker in the UI, cube counting and a CAT(0) flag-condition check shown in the analysis panel, and exporting results.
