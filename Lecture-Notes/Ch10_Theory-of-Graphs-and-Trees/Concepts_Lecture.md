# Chapter 10 — Theory of Graphs and Trees

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16
>
> Discrete Mathematics with Applications, Epp, Ch 10

> **Learning Objectives:**
> 1. Distinguish walks, trails, paths, circuits, and simple circuits, and decide whether a graph is connected and what its connected components are
> 2. Prove and apply the conditions for the existence of Euler circuits and Euler trails, and show that a graph has no Hamiltonian circuit by means of the subgraph conditions
> 3. Represent a graph by an adjacency matrix and count walks of length n with powers of the matrix
> 4. Construct an isomorphism between two graphs or use an isomorphic invariant to show that two graphs are not isomorphic
> 5. Prove the relation between the numbers of vertices and edges of a tree and the properties of rooted and binary trees, and build binary search trees
> 6. Find minimum spanning trees with Kruskal's and Prim's algorithms and shortest paths with Dijkstra's algorithm, and explain why each algorithm is correct

---

## Table of Contents

- [1. Trails, Paths, and Circuits](#1-trails-paths-and-circuits)
  - [1.1 The Königsberg Bridges Problem](#11-the-königsberg-bridges-problem)
  - [1.2 Basic Terminology of Graphs](#12-basic-terminology-of-graphs)
  - [1.3 Walks, Trails, Paths, and Circuits](#13-walks-trails-paths-and-circuits)
  - [1.4 Subgraphs](#14-subgraphs)
  - [1.5 Connectedness and Connected Components](#15-connectedness-and-connected-components)
  - [1.6 Euler Circuits](#16-euler-circuits)
  - [1.7 Euler Trails](#17-euler-trails)
  - [1.8 Hamiltonian Circuits](#18-hamiltonian-circuits)
  - [1.9 The Traveling Salesman Problem](#19-the-traveling-salesman-problem)
- [2. Matrix Representations of Graphs](#2-matrix-representations-of-graphs)
  - [2.1 Matrices](#21-matrices)
  - [2.2 Adjacency Matrices of Directed Graphs](#22-adjacency-matrices-of-directed-graphs)
  - [2.3 Adjacency Matrices of Undirected Graphs and Symmetric Matrices](#23-adjacency-matrices-of-undirected-graphs-and-symmetric-matrices)
  - [2.4 Adjacency Matrices and Connected Components](#24-adjacency-matrices-and-connected-components)
  - [2.5 Matrix Multiplication](#25-matrix-multiplication)
  - [2.6 Identity Matrices and Powers of a Matrix](#26-identity-matrices-and-powers-of-a-matrix)
  - [2.7 Counting Walks of Length n](#27-counting-walks-of-length-n)
- [3. Isomorphisms of Graphs](#3-isomorphisms-of-graphs)
  - [3.1 Definition of Isomorphism](#31-definition-of-isomorphism)
  - [3.2 Showing That Two Graphs Are Isomorphic](#32-showing-that-two-graphs-are-isomorphic)
  - [3.3 Graph Isomorphism as an Equivalence Relation](#33-graph-isomorphism-as-an-equivalence-relation)
  - [3.4 Isomorphic Invariants](#34-isomorphic-invariants)
  - [3.5 Isomorphism of Simple Graphs](#35-isomorphism-of-simple-graphs)
- [4. Trees: Examples and Basic Properties](#4-trees-examples-and-basic-properties)
  - [4.1 Trees and Forests](#41-trees-and-forests)
  - [4.2 Examples of Trees](#42-examples-of-trees)
  - [4.3 Vertices of Degree 1 and Leaves](#43-vertices-of-degree-1-and-leaves)
  - [4.4 Numbers of Vertices and Edges of a Tree](#44-numbers-of-vertices-and-edges-of-a-tree)
  - [4.5 Removing an Edge of a Circuit](#45-removing-an-edge-of-a-circuit)
  - [4.6 When a Connected Graph Is a Tree](#46-when-a-connected-graph-is-a-tree)
- [5. Rooted Trees](#5-rooted-trees)
  - [5.1 Terminology of Rooted Trees](#51-terminology-of-rooted-trees)
  - [5.2 Binary Trees](#52-binary-trees)
  - [5.3 Numbers of Vertices of a Full Binary Tree](#53-numbers-of-vertices-of-a-full-binary-tree)
  - [5.4 Height and Number of Leaves of a Binary Tree](#54-height-and-number-of-leaves-of-a-binary-tree)
  - [5.5 Binary Search Trees](#55-binary-search-trees)
- [6. Spanning Trees and a Shortest Path Algorithm](#6-spanning-trees-and-a-shortest-path-algorithm)
  - [6.1 Spanning Trees](#61-spanning-trees)
  - [6.2 Minimum Spanning Trees](#62-minimum-spanning-trees)
  - [6.3 Kruskal's Algorithm](#63-kruskals-algorithm)
  - [6.4 Prim's Algorithm](#64-prims-algorithm)
  - [6.5 Dijkstra's Shortest Path Algorithm](#65-dijkstras-shortest-path-algorithm)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)

---

<br>

## 1. Trails, Paths, and Circuits

Graphs model structures made of objects and the connections between them, such as the layout of power lines and fiber optic cables, transportation systems, knowledge bases, and collections of computers ranging from a local area network to the World Wide Web. Earlier chapters used graphs and trees as visualization tools, for instance possibility trees, directed graphs of relations, and Hasse diagrams. This chapter studies graphs and trees as mathematical objects in their own right: connectedness, Euler and Hamiltonian circuits, matrix representations, isomorphisms, the relation between the numbers of vertices and edges of a tree, rooted trees, spanning trees, and shortest paths. This section begins by defining ways of moving through a graph along its vertices and edges.

### 1.1 The Königsberg Bridges Problem

Graph theory began in 1736, when Leonhard Euler published the solution of the following puzzle. The Prussian town of Königsberg (now Kaliningrad in Russia) was built where two branches of the Pregel River meet, and an island and the land along the river banks were connected by seven bridges. The question is this: is there a walk around town that starts at some location, crosses each of the seven bridges exactly once, and returns to the starting location?

![Figure 1. The seven bridges of Königsberg and the four land masses A, B, C, D](../../images/Ch10_Konigsberg-Map.png)

*Figure 1. The seven bridges of Königsberg and the four land masses A, B, C, D*

Euler observed that within a single land mass one can travel from any point to any other point without crossing a bridge, so all points of a land mass can be identified with each other. Turning the land masses A, B, C, D into vertices and the seven bridges into edges makes the puzzle a question about the following graph. There are two bridges between A and B and two between B and D, and one bridge each between A and C, B and C, and D and C.

![Figure 2. The graph of the Königsberg bridges problem](../../images/Ch10_Konigsberg-Graph.png)

*Figure 2. The graph of the Königsberg bridges problem*

In terms of this graph the question becomes: "Is there a route that starts at some vertex, traverses every edge exactly once, and returns to the same vertex?" Equivalently, it asks whether the whole figure can be traced, ending at the starting point, without lifting the pencil from the paper and without tracing any edge twice.

Searching for such a route by hand, one keeps getting stuck at a vertex with no unused edge to leave on while unused edges remain elsewhere. The reason is as follows. Suppose there is a route that starts and ends at A. Each time the route passes through B, C, or D, it arrives on one edge and departs on a different one, so it uses two edges. Hence, if the route uses all the edges, the number of edges at each of B, C, and D must be a multiple of 2; that is, the degrees of B, C, and D must be even. But $\deg(B) = 5$, $\deg(C) = 3$, and $\deg(D) = 3$. So there is no route starting at A. The same reasoning shows that there is no route starting at B, C, or D; for example, a route starting at B requires the degrees of A, C, and D to be even, but $\deg(A) = 3$. Consequently, a walk that crosses every bridge exactly once and returns to its starting point is impossible.

> **Key Point:** At a vertex that a route passes through, arriving edges and departing edges come in pairs, so the degree of such a vertex must be even. Theorem 10.1.2 in Section 1.6 generalizes this observation.

### 1.2 Basic Terminology of Graphs

The basic graph terminology used in this chapter is collected here from Chapter 1.

> **Definition:** A **graph** $G$ consists of a nonempty finite set $V(G)$ and a finite set $E(G)$. The elements of $V(G)$ are called vertices and the elements of $E(G)$ are called edges; each edge is associated with a set of one or two vertices called its endpoints. The correspondence that sends each edge to its set of endpoints is called the edge-endpoint function.

- An edge with just one endpoint is called a **loop**, and two or more distinct edges with the same set of endpoints are called **parallel edges**.
- Two vertices connected by an edge are **adjacent**. An edge is **incident on** each of its endpoints, and two edges incident on the same endpoint are also called adjacent. A vertex on which no edge is incident is an **isolated vertex**.
- The **degree** $\deg(v)$ of a vertex $v$ is the number of edges incident on $v$, with a loop counted twice.
- A graph in which each edge is associated with an ordered pair of endpoints, that is, a graph whose edges are arrows, is a **directed graph**. A graph that is not directed is called undirected when the distinction needs emphasis.

This chapter also uses the following two kinds of graphs frequently.

> **Definition:** A graph with no loops and no parallel edges is a **simple graph**. In a simple graph there is at most one edge with endpoints $u$ and $v$, so that edge is denoted $\lbrace u, v\rbrace$.

> **Definition:** The **complete graph** $K_n$ is the simple graph with $n$ vertices in which each pair of distinct vertices is joined by exactly one edge.

The edges of $K_n$ correspond to the ways of choosing two distinct vertices, so $K_n$ has $\binom{n}{2} = \frac{n(n-1)}{2}$ edges. The symbol $\binom{n}{2}$, read n choose 2, is the number of subsets of size 2 of a set with $n$ elements (Chapter 9, Section 5). If the sum of the degrees of all the vertices of a graph is called its **total degree** and $\lvert E(G)\rvert$ denotes the number of edges, then the following holds.

```math
\sum_{v \in V(G)} \deg(v) = 2 \lvert E(G)\rvert
```

The reason is that each edge adds 1 to the degree of each of its two endpoints, and a loop adds 2 to the degree of its single endpoint, so in either case every edge contributes exactly 2 to the total degree. This fact is called the **handshake theorem**. Consequently the total degree is always even, and the number of vertices of odd degree is also even.

### 1.3 Walks, Trails, Paths, and Circuits

Travel in a graph consists of repeatedly moving from a vertex to an adjacent vertex along an edge. Different names are given to a journey according to whether it reuses an edge, whether it revisits a vertex, and whether it returns to the starting vertex.

Let $G$ be a graph, and let $v$ and $w$ be vertices of $G$.

> **Definition:** A **walk** from $v$ to $w$ is a finite alternating sequence of vertices and edges of $G$, $v_0 e_1 v_1 e_2 \cdots v_{n-1} e_n v_n$, where $v_0 = v$, $v_n = w$, and for each $i = 1, 2, \ldots, n$, $v_{i-1}$ and $v_i$ are the endpoints of $e_i$. The sequence consisting of the single vertex $v$ is the trivial walk from $v$ to $v$.

> **Definition:** A **trail** from $v$ to $w$ is a walk from $v$ to $w$ that does not contain a repeated edge.

> **Definition:** A **path** from $v$ to $w$ is a trail that does not contain a repeated vertex.

> **Definition:** A **closed walk** is a walk that starts and ends at the same vertex.

> **Definition:** A **circuit** is a closed walk that contains at least one edge and does not contain a repeated edge.

> **Definition:** A **simple circuit** is a circuit that does not have any repeated vertex except the first and last.

The number of edges in a walk, with a repeated edge counted each time it occurs, is called the **length** of the walk. For example, $v_0 e_1 v_1 e_2 v_2$ has length 2 and the trivial walk has length 0. The differences among the six kinds of travel are summarized in the following table.

| Name | Repeated edge | Repeated vertex | Same start and end point | At least one edge required |
|:-----|:-----|:-----|:-----|:-----|
| Walk | allowed | allowed | allowed | no |
| Trail | no | allowed | allowed | no |
| Path | no | no | no | no |
| Closed walk | allowed | allowed | yes | no |
| Circuit | no | allowed | yes | yes |
| Simple circuit | no | first and last only | yes | yes |

*Table 1. Comparison of walks, trails, paths, closed walks, circuits, and simple circuits*

A walk is often written as a sequence of edges only or a sequence of vertices only instead of listing both. In a graph without parallel edges a sequence of vertices determines a single walk, but when parallel edges are present it does not tell which edge is used, so the edge names must be written as well.

![Figure 3. A graph for classifying walks](../../images/Ch10_Walk-Trail-Path-Example.png)

*Figure 3. A graph for classifying walks*

**Example 10.1.2 (Walks, Trails, Paths, and Circuits).** Six walks in the graph of Figure 3 are classified. In this graph, $e_1, e_2$ are parallel edges joining $v_1$ and $v_2$, and $e_4$ is a loop at $v_3$.

| Walk | Repeated edge | Repeated vertex | Classification |
|:-----|:-----|:-----|:-----|
| (a) $v_1 e_1 v_2 e_3 v_3 e_4 v_3 e_5 v_4$ | none | $v_3$ | a trail from $v_1$ to $v_4$ but not a path |
| (b) $e_1 e_3 e_5 e_5 e_6$ | $e_5$ | $v_3$ | just a walk from $v_1$ to $v_5$ |
| (c) $v_2 v_3 v_4 v_5 v_3 v_6 v_2$ | none | $v_3$ in the middle | a circuit but not a simple circuit |
| (d) $v_2 v_3 v_4 v_5 v_6 v_2$ | none | first and last only | a simple circuit |
| (e) $v_1 e_1 v_2 e_1 v_1$ | $e_1$ | first and last only | a closed walk but not a circuit |
| (f) $v_1$ | none | none | a closed walk that is not a circuit, since it has no edge |

*Table 2. Classification of six walks in the graph of Figure 3*

Walk (b) is given by its edges; filling in the vertices gives $v_1 e_1 v_2 e_3 v_3 e_5 v_4 e_5 v_3 e_6 v_5$. It traverses $e_5$ twice, so it is not a trail. Walks (c) and (d) use only parts of the graph without parallel edges, so their vertex sequences determine them uniquely.

### 1.4 Subgraphs

> **Definition:** A graph $H$ is a **subgraph** of a graph $G$ if, and only if, every vertex of $H$ is a vertex of $G$, every edge of $H$ is an edge of $G$, and every edge of $H$ has the same endpoints as it has in $G$.

Since a subgraph is itself a graph, it has at least one vertex, and every endpoint of an edge placed in a subgraph must be a vertex of the subgraph.

**Example 10.1.3 (Listing Subgraphs).** Consider the graph $G$ with vertex set $\lbrace v_1, v_2\rbrace$ and edge set $\lbrace e_1, e_2, e_3\rbrace$, where $e_1$ and $e_2$ both join $v_1$ and $v_2$ and $e_3$ is a loop at $v_1$. The subgraphs of $G$ are counted by their number of edges.

- Subgraphs with no edges: one for each nonempty vertex set $\lbrace v_1\rbrace$, $\lbrace v_2\rbrace$, $\lbrace v_1, v_2\rbrace$, so 3.
- Subgraphs with one edge: 4. Including $e_1$ or $e_2$ requires both endpoints $v_1, v_2$, giving one subgraph each; including $e_3$ allows the vertex set to be either $\lbrace v_1\rbrace$ or $\lbrace v_1, v_2\rbrace$.
- Subgraphs with two edges: the 3 subgraphs with edge sets $\lbrace e_1, e_2\rbrace$, $\lbrace e_1, e_3\rbrace$, $\lbrace e_2, e_3\rbrace$; each contains $e_1$ or $e_2$, so both vertices must be present.
- Subgraphs with three edges: $G$ itself.

Hence $G$ has $3 + 4 + 3 + 1 = 11$ subgraphs, all drawn in Figure 4.

![Figure 4. The graph G and its 11 subgraphs](../../images/Ch10_Subgraphs.png)

*Figure 4. The graph G and its 11 subgraphs*

### 1.5 Connectedness and Connected Components

Intuitively, a graph is connected if one can travel along edges from any vertex to any other vertex. The formal definition is stated in terms of walks.

> **Definition:** Let $G$ be a graph. Two vertices $v$ and $w$ of $G$ are connected if, and only if, there is a walk from $v$ to $w$. The graph $G$ is a **connected graph** if, and only if, for any two vertices $v, w$ of $G$ there is a walk from $v$ to $w$. That is, $G$ is connected exactly when, for all vertices $v, w \in V(G)$, there exists a walk from $v$ to $w$.

Negating this definition, $G$ is not connected if, and only if, there exist two vertices of $G$ that are not connected by any walk.

![Figure 5. Connected and disconnected graphs](../../images/Ch10_Connected-Graphs.png)

*Figure 5. Connected and disconnected graphs*

**Example 10.1.4 (Connected and Disconnected Graphs).** In Figure 5, graph (a) is connected and graphs (b) and (c) are not. In (b), for instance, there is no walk from $v_1$ to $v_4$. In (c), the points where two edges cross are not vertices, so one cannot switch to another edge there. In a drawing of a graph, edges may cross at points that are not vertices; redrawing (c) without crossings, as in (c'), shows three separate edges.

The following facts relate circuits and connectedness.

**Lemma 10.1.1.** Let $G$ be a graph.

- (a) If $G$ is connected, then any two distinct vertices of $G$ can be connected by a path.
- (b) If vertices $v$ and $w$ are part of a circuit in $G$ and one edge is removed from the circuit, then there still exists a trail from $v$ to $w$ in $G$.
- (c) If $G$ is connected and $G$ contains a circuit, then an edge of the circuit can be removed without disconnecting $G$.

Part (a) can be understood as follows. Since $G$ is connected, there is a walk from $v$ to $w$; choose one of minimum length. If some vertex $u$ appeared twice in it, cutting out the portion between the two occurrences of $u$ would give a shorter walk, a contradiction. So a shortest walk has no repeated vertex, and a walk without repeated vertices has no repeated edge either, so it is a path. Part (b) follows because going once around the circuit starting at $v$ passes through $w$, so the circuit splits into two portions between $v$ and $w$, and the portion that does not contain the removed edge is a trail from $v$ to $w$; it has no repeated edge because the circuit has none. Part (c) is proved in Section 4.5 as Lemma 10.4.3.

Graphs (b) and (c) of Figure 5 each consist of three pieces, each of which is connected. Such pieces are called connected components. A connected component is a connected subgraph of the largest possible size.

> **Definition:** A graph $H$ is a **connected component** of a graph $G$ if, and only if, the following three conditions hold. (1) $H$ is a subgraph of $G$. (2) $H$ is connected. (3) No connected subgraph of $G$ has $H$ as a subgraph and contains vertices or edges that are not in $H$.

Every graph is the union of its connected components, and distinct connected components share no vertices and no edges.

![Figure 6. A graph with three connected components](../../images/Ch10_Connected-Components.png)

*Figure 6. A graph with three connected components*

**Example 10.1.5 (Connected Components).** The graph $G$ of Figure 6 has connected components $H_1, H_2, H_3$, whose vertex sets and edge sets are as follows.

```math
V_1 = \lbrace v_1, v_2, v_3\rbrace,\ E_1 = \lbrace e_1, e_2\rbrace; \quad V_2 = \lbrace v_4\rbrace,\ E_2 = \emptyset; \quad V_3 = \lbrace v_5, v_6, v_7, v_8\rbrace,\ E_3 = \lbrace e_3, e_4, e_5\rbrace
```

The isolated vertex $v_4$ forms a connected component by itself.

### 1.6 Euler Circuits

Problems like the Königsberg bridges puzzle are now treated in general.

> **Definition:** Let $G$ be a graph. An **Euler circuit** for $G$ is a circuit that contains every vertex and every edge of $G$. That is, an Euler circuit is a sequence of adjacent vertices and edges that has at least one edge, starts and ends at the same vertex, uses every vertex of $G$ at least once, and uses every edge of $G$ exactly once.

Generalizing the reasoning used for the Königsberg puzzle gives the following theorem.

**Theorem 10.1.2.** If a graph has an Euler circuit, then every vertex of the graph has positive even degree.

**Proof.** Suppose $G$ has an Euler circuit, and let $v$ be any vertex of $G$. Since the Euler circuit contains every edge of $G$, it contains all edges incident on $v$. Now imagine a journey that begins in the middle of an edge at the starting vertex of the Euler circuit, goes once around the circuit, and ends in the middle of the same edge. Such a starting edge exists because an Euler circuit has at least one edge. Because the journey ends in the middle of an edge, each time it enters $v$ along one edge it immediately leaves $v$ along another edge. Because the Euler circuit uses every edge exactly once, each edge incident on $v$ is traversed exactly once during the journey. Hence the edges incident on $v$ split into entry/exit pairs, and the degree of $v$ is a multiple of 2. Moreover, the Euler circuit passes through every vertex, so at least one pair of edges is incident on $v$ and its degree is positive. Therefore the degree of $v$ is a positive even integer. ∎

![Figure 7. Pairs of entering and leaving edges at v2 in an Euler circuit](../../images/Ch10_Euler-Circuit-Entry-Exit.png)

*Figure 7. Pairs of entering and leaving edges at v2 in an Euler circuit*

Figure 7 shows the case $v = v_2$ for the Euler circuit $v_0 v_1 v_2 v_3 v_4 v_2 v_5 v_0$. The circuit passes through $v_2$ twice, once entering from $v_1$ and leaving to $v_3$, and once entering from $v_4$ and leaving to $v_5$. The four red edges form two pairs, so $\deg(v_2) = 4$. A loop is a pair that enters and leaves the same vertex and adds 2 to the degree, so it fits this argument as well.

A statement and its contrapositive are logically equivalent, so the contrapositive of Theorem 10.1.2 also holds.

> **Key Point:** **Contrapositive of Theorem 10.1.2.** If some vertex of a graph has odd degree, then the graph does not have an Euler circuit.

This form is useful for showing that a graph does not have an Euler circuit.

The converse of Theorem 10.1.2, "if every vertex has even degree, then the graph has an Euler circuit," is false. In the graph of Figure 8 every vertex has degree 2, but the graph is split into two pieces, so after traversing the edges of one piece there is no way to move to the other.

![Figure 8. A disconnected graph in which every degree is even](../../images/Ch10_Even-Degree-Disconnected.png)

*Figure 8. A disconnected graph in which every degree is even*

With the additional condition of connectedness, however, the converse holds. The proof of this theorem is constructive: it contains an algorithm that actually finds an Euler circuit.

**Theorem 10.1.3.** If a graph $G$ is connected and the degree of every vertex of $G$ is a positive even integer, then $G$ has an Euler circuit.

**Proof.** Suppose $G$ is connected and every vertex of $G$ has positive even degree. Construct a circuit $C$ by the following algorithm.

```text
Step 1: Pick any vertex v of G at which to start.
Step 2: Pick any sequence of adjacent vertices and edges that starts at v,
        never repeats an edge, and returns to v. Call this circuit C.
Step 3: If C contains every edge and vertex of G, then C is an Euler circuit; stop.
        Otherwise perform the following steps.
  3a: Remove all edges of C from G, and also any vertices that become isolated.
      Call the resulting subgraph G'.
  3b: Pick any vertex w common to both C and G'.
  3c: Pick any sequence of adjacent vertices and edges of G' that starts at w,
      never repeats an edge, and returns to w. Call this circuit C'.
  3d: Patch C and C' together into a new circuit C'': follow C from v to w,
      go once around C' back to w, then follow the rest of C back to v.
  3e: Let C := C'' and go back to Step 3.
```

Each step can always be carried out. Because every vertex has positive even degree, whenever the sequence enters a vertex along an edge it can leave along an unused edge, and since there are finitely many edges the sequence ends by returning to the vertex where it started (steps 2 and 3c). Removing the edges of $C$ lowers the degree of each vertex by an even number, so every vertex of $G'$ also has positive even degree (step 3a). Because $G$ is connected, $C$ and $G'$ have a vertex in common (step 3b), and because $C$ and $C'$ have no edge in common, the patched sequence $C''$ is again a circuit (step 3d).

Each pass through Step 3 increases the number of edges of $C$, and $G$ has finitely many edges, so the algorithm must terminate; when it does, $C$ is an Euler circuit for $G$. Because of the choices in Steps 1, 2, 3b, and 3c, the algorithm can produce a variety of different Euler circuits. ∎

![Figure 9. A constructed Euler circuit and the order in which it traverses the edges](../../images/Ch10_Euler-Circuit-Example.png)

*Figure 9. A constructed Euler circuit and the order in which it traverses the edges*

**Example 10.1.7 (Finding an Euler Circuit).** The graph of Figure 9 has the 13 edges $ab, bc, cd, da, de, di, ef, eg, eh, fh, gh, hj, ji$ (here $xy$ denotes the edge joining $x$ and $`y`$). First check the conditions of Theorem 10.1.3.

```math
\deg(a) = \deg(b) = \deg(c) = \deg(f) = \deg(g) = \deg(i) = \deg(j) = 2, \qquad \deg(d) = \deg(e) = \deg(h) = 4
```

Every vertex has positive even degree and the graph is connected, so by Theorem 10.1.3 the graph has an Euler circuit. Now follow the algorithm from the proof.

1. Let $v = a$ and choose the circuit $C: abcda$. It does not pass through $e, f, g, h, i, j$ and their edges, so it is not an Euler circuit.
2. The vertex common to $C$ and the remaining graph is $d$. Choose the circuit $C': deghjid$ starting at $d$, and patch it in by following $C$ to $d$, going around $C'$, and returning along the rest of $C$; this gives $C'': abcdeghjida$.
3. The new $C = abcdeghjida$ does not use the edges $ef, fh, eh$. The vertices common to $C$ and the remaining graph are $e$ and $h$; choosing the circuit $C': efhe$ starting at $e$ and patching it in gives $C'': abcdefheghjida$.
4. This circuit traverses all 13 edges exactly once, so it is an Euler circuit. The numbers in Figure 9 give the order in which it traverses the edges.

A graph with an Euler circuit is connected. The Euler circuit passes through every vertex, so for any two vertices $u, x$, the portion of the circuit from an occurrence of $u$ to an occurrence of $x$ is a walk from $u$ to $x$. Combining this fact with Theorems 10.1.2 and 10.1.3 characterizes the graphs that have Euler circuits completely.

**Theorem 10.1.4.** A graph $G$ has an Euler circuit if, and only if, $G$ is connected and every vertex of $G$ has positive even degree.

> **Caution:** The word "positive" in Theorem 10.1.4 cannot be dropped. A graph with a single vertex and no edges is connected and the degree 0 of its only vertex is even, but it has no Euler circuit because a circuit must contain at least one edge. If "connected" is dropped, Figure 8 is a counterexample.

### 1.7 Euler Trails

A corollary of Theorem 10.1.4 decides when there is a walk from one vertex of a graph to another that passes through every vertex at least once and every edge exactly once.

> **Definition:** Let $G$ be a graph, and let $v$ and $w$ be two distinct vertices of $G$. An **Euler trail** from $v$ to $w$ is a sequence of adjacent edges and vertices that starts at $v$, ends at $w$, passes through every vertex of $G$ at least once, and traverses every edge of $G$ exactly once.

**Corollary 10.1.5.** Let $G$ be a graph, and let $v$ and $w$ be two distinct vertices of $G$. There is an Euler trail from $v$ to $w$ if, and only if, $G$ is connected, $v$ and $w$ have odd degree, and all other vertices of $G$ have positive even degree.

The key to the proof is to add one new edge $e$ joining $v$ and $w$, which turns the question into one about Euler circuits. If $G$ has an Euler trail from $v$ to $w$, appending $e$ to return from $w$ to $v$ gives an Euler circuit of the graph obtained by adding $e$ to $G$. By Theorem 10.1.4 all degrees of that graph are positive and even; removing $e$ lowers only the degrees of $v$ and $w$ by 1, making them odd, while the other degrees stay positive and even. Moreover, the Euler trail passes through every vertex of $G$, so $G$ is connected. Conversely, if $G$ satisfies the conditions, the graph obtained by adding $e$ to $G$ is connected and all its degrees are positive and even, so it has an Euler circuit. Writing this circuit so that it starts at $v$ and $e$ is its last edge gives the form $`v \cdots w\ e\ v`$, and removing the final $`e\ v`$ leaves an Euler trail of $G$ from $v$ to $w$.

![Figure 10. The floor plan of a house with rooms A to K](../../images/Ch10_Floor-Plan.png)

*Figure 10. The floor plan of a house with rooms A to K*

**Example 10.1.8 (Finding an Euler Trail).** Figure 10 shows the floor plan of a house that is open to visitors. Can a visitor begin in room A, finish in room B, and go through each doorway inside the house exactly once? Taking the rooms as vertices and each doorway between two rooms as an edge gives the graph of Figure 11.

![Figure 11. The graph of the floor plan with rooms as vertices and doorways as edges](../../images/Ch10_Floor-Plan-Graph.png)

*Figure 11. The graph of the floor plan with rooms as vertices and doorways as edges*

The graph is connected, A and B have degree 1, which is odd, E and H have degree 4, and every other vertex has degree 2, all positive and even. Corollary 10.1.5 therefore guarantees an Euler trail from A to B; one example is $`A\ G\ H\ F\ E\ I\ H\ E\ K\ J\ D\ C\ B`$, which traverses each of the 12 edges once.

In the Königsberg graph all four vertices have odd degree, so it has neither an Euler circuit nor an Euler trail. The answer to Euler's original question, in which the starting and ending points may differ, is also "impossible."

### 1.8 Hamiltonian Circuits

Theorem 10.1.4 completely answers the question "Is there a circuit that traverses every edge exactly once?" A related question is "Is there a circuit in which every vertex appears exactly once, except for the first and the last?"

In 1859 the Irish mathematician William Rowan Hamilton devised a puzzle in which the 20 vertices of a dodecahedron carry the names of cities and the task is to plan a trip that leaves one city, visits each of the other cities exactly once, and comes back to the first city. Flattening the surface of the dodecahedron onto the plane gives the graph of Figure 12, and $ABCD \cdots STA$ along the red edges is one solution.

![Figure 12. The graph of a dodecahedron and a Hamiltonian circuit](../../images/Ch10_Dodecahedron-Hamiltonian.png)

*Figure 12. The graph of a dodecahedron and a Hamiltonian circuit*

> **Definition:** Given a graph $G$, a **Hamiltonian circuit** for $G$ is a simple circuit that includes every vertex of $G$. That is, a Hamiltonian circuit is a sequence of adjacent vertices and distinct edges in which every vertex of $G$ appears exactly once, except for the first and the last, which are the same.

An Euler circuit includes every vertex but may visit some vertices more than once, so it may not be a Hamiltonian circuit. Conversely, a Hamiltonian circuit need not include every edge, so it may not be an Euler circuit. Although the two definitions sound similar, their mathematics is very different. Theorem 10.1.4 gives a simple criterion for Euler circuits, but no comparably simple criterion is known for deciding whether a graph has a Hamiltonian circuit, nor is any efficient algorithm known for finding one.

A simple test can, however, show that certain graphs have no Hamiltonian circuit. Suppose that a graph $G$ with two or more vertices has a Hamiltonian circuit $`C: v_0 e_1 v_1 e_2 \cdots v_{n-1} e_n v_n\ (v_n = v_0)`$. Since $C$ is a simple circuit, all the $e_i$ are distinct, and all the $v_j$ are distinct except that $v_0 = v_n$. Let $H$ be the subgraph formed by the vertices and edges of $C$. Then $H$ contains every vertex of $G$ and is connected along the circuit. Also, $H$ has $n$ edges and $n$ vertices, and exactly two edges of the circuit are incident on each vertex.

**Proposition 10.1.6.** If a graph $G$ has a Hamiltonian circuit, then $G$ has a subgraph $H$ with all of the following properties.

1. $H$ contains every vertex of $G$.
2. $H$ is connected.
3. $H$ has the same number of edges as vertices.
4. Every vertex of $H$ has degree 2.

The contrapositive of this proposition, "if $G$ does not have a subgraph with properties 1-4, then $G$ does not have a Hamiltonian circuit," is used to show that a graph has no Hamiltonian circuit.

![Figure 13. A graph without a Hamiltonian circuit](../../images/Ch10_No-Hamiltonian-Circuit.png)

*Figure 13. A graph without a Hamiltonian circuit*

**Example 10.1.9 (A Graph Without a Hamiltonian Circuit).** The graph $G$ of Figure 13 has vertices $a, b, c, d, e$ and edges $\lbrace a, b\rbrace, \lbrace b, c\rbrace, \lbrace b, d\rbrace, \lbrace b, e\rbrace, \lbrace a, e\rbrace, \lbrace c, d\rbrace$. If $G$ had a Hamiltonian circuit, then by Proposition 10.1.6 it would have a connected subgraph $H$ with five vertices and five edges in which every vertex has degree 2. Since $b$ has degree 4 in $G$, two edges incident on $b$ would have to be removed to form $H$. But removing $\lbrace a, b\rbrace$ would leave $\lbrace a, e\rbrace$ as the only edge at $a$, giving $a$ degree less than 2 in $H$, so this edge cannot be removed. For the same reason, $\lbrace e, b\rbrace$, $\lbrace c, b\rbrace$, and $\lbrace d, b\rbrace$ cannot be removed either. Then $b$ would have degree 4 in $H$, contradicting the condition that every vertex of $H$ has degree 2. Hence no such $H$ exists, and $G$ does not have a Hamiltonian circuit.

### 1.9 The Traveling Salesman Problem

A variation of the Hamiltonian circuit problem is the **traveling salesman problem**.

![Figure 14. Four cities and the distances between them](../../images/Ch10_Traveling-Salesman.png)

*Figure 14. Four cities and the distances between them*

**Example 10.1.10 (A Traveling Salesman Problem).** Figure 14 is a map of four cities and the distances between them in kilometers. A salesman must start in city A, visit each city exactly once, and return to A. Which order of visits minimizes the total distance traveled? Write down every Hamiltonian circuit starting and ending at A and compute its total distance. There are $3! = 6$ orders in which to visit the other three cities.

| Hamiltonian circuit | Total distance (km) |
|:-----|:-----|
| $ABCDA$ | $30 + 30 + 25 + 40 = 125$ |
| $ABDCA$ | $30 + 35 + 25 + 50 = 140$ |
| $ACBDA$ | $50 + 30 + 35 + 40 = 155$ |
| $ACDBA$ | $140$ ($ABDCA$ traversed backward) |
| $ADBCA$ | $155$ ($ACBDA$ traversed backward) |
| $ADCBA$ | $125$ ($ABCDA$ traversed backward) |

*Table 3. The six Hamiltonian circuits starting at A and their total distances*

Hence $ABCDA$ or its reverse $ADCBA$ gives the minimum total distance of 125 km.

The general traveling salesman problem asks for a Hamiltonian circuit of minimum total distance in an arbitrary graph with $n$ vertices whose edges are labeled with distances. Listing all Hamiltonian circuits as in the example becomes unusable even for moderate $n$. In a complete graph with $n$ vertices, fixing the starting vertex leaves $(n-1)!$ orders for visiting the other $n - 1$ vertices, and each circuit is counted twice because it can be traversed in either direction, so there are $(n-1)!/2$ distinct Hamiltonian circuits. At present no algorithm is known that solves the general traveling salesman problem much more efficiently.

---

<br>

## 2. Matrix Representations of Graphs

How can a graph be represented inside a computer? Everything that determines a graph can be recorded in a rectangular array of numbers called a matrix, and a computer stores such arrays easily. This section covers basic definitions about matrices and matrix operations, the relation between graphs and matrices, and, as an application, a method for counting walks.

### 2.1 Matrices

Matrices are two-dimensional analogues of sequences and are also called two-dimensional arrays.

> **Definition:** An $m \times n$ **matrix** $\mathbf{A}$ over a set $S$ is a rectangular array of elements of $S$ arranged into $m$ rows and $n$ columns, written $\mathbf{A} = (a_{ij})$. The element $a_{ij}$ in row $i$ and column $j$ is called the $(i, j)$ entry of $\mathbf{A}$, and a matrix with $m$ rows and $n$ columns is said to have size $m \times n$.

```math
\mathbf{A} = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1j} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2j} & \cdots & a_{2n} \\ \vdots & \vdots & & \vdots & & \vdots \\ a_{i1} & a_{i2} & \cdots & a_{ij} & \cdots & a_{in} \\ \vdots & \vdots & & \vdots & & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mj} & \cdots & a_{mn} \end{bmatrix}
```

The $`i`$th row of $\mathbf{A}$ is $`\begin{bmatrix} a_{i1} & a_{i2} & \cdots & a_{in} \end{bmatrix}`$, and the $`j`$th column consists of $a_{1j}, a_{2j}, \ldots, a_{mj}$ stacked from top to bottom. Two matrices $\mathbf{A}$ and $\mathbf{B}$ are equal if, and only if, they have the same size and all corresponding entries are equal, that is, $a_{ij} = b_{ij}$ for every $i = 1, \ldots, m$ and $j = 1, \ldots, n$. A matrix with equal numbers of rows and columns is a **square matrix**, and the entries $a_{11}, a_{22}, \ldots, a_{nn}$ of an $n \times n$ square matrix form its **main diagonal**.

### 2.2 Adjacency Matrices of Directed Graphs

![Figure 15. A directed graph whose adjacency matrix is to be found](../../images/Ch10_Directed-Graph-Adjacency.png)

*Figure 15. A directed graph whose adjacency matrix is to be found*

The directed graph of Figure 15 can be represented by the matrix $\mathbf{A} = (a_{ij})$ in which $a_{ij}$ is the number of arrows from $v_i$ to $v_j$. There is one arrow from $v_1$ to $v_1$ (the loop $`e_1`$), so $a_{11} = 1$; there is no arrow from $v_1$ to $v_2$, so $a_{12} = 0$; and there are two arrows $e_4, e_5$ from $v_2$ to $v_3$, so $a_{23} = 2$. Filling in every entry this way gives the following matrix. Labeling the rows and columns with the vertices makes it easy to read.

```math
\mathbf{A} = \begin{array}{c|ccc} & v_1 & v_2 & v_3 \\ \hline v_1 & 1 & 0 & 0 \\ v_2 & 1 & 1 & 2 \\ v_3 & 1 & 0 & 0 \end{array}
```

> **Definition:** Let $G$ be a directed graph with ordered vertices $v_1, v_2, \ldots, v_n$. The **adjacency matrix** of $G$ is the $n \times n$ matrix $\mathbf{A} = (a_{ij})$ over the set of nonnegative integers such that $a_{ij}$ is the number of arrows from $v_i$ to $v_j$ for all $i, j = 1, 2, \ldots, n$.

Nonzero entries on the main diagonal indicate loops, and off-diagonal entries larger than 1 indicate parallel arrows. If the vertices are reordered, the rows and columns of the adjacency matrix are rearranged accordingly.

Conversely, every square matrix whose entries are nonnegative integers is the adjacency matrix of some directed graph, which one can draw. Since the matrix says nothing about the names of the edges, however, that directed graph is not unique.

**Example 10.2.3 (Obtaining a Directed Graph from a Matrix).** The task is to draw a directed graph whose adjacency matrix is the following.

```math
\mathbf{A} = \begin{array}{c|cccc} & v_1 & v_2 & v_3 & v_4 \\ \hline v_1 & 0 & 1 & 1 & 0 \\ v_2 & 1 & 1 & 0 & 2 \\ v_3 & 0 & 0 & 1 & 1 \\ v_4 & 2 & 1 & 0 & 0 \end{array}
```

Name the vertices $v_1, v_2, v_3, v_4$ and read the entries one by one. For instance, the entry 2 in row 4, column 1 calls for two arrows from $v_4$ to $v_1$, and the entry 0 in row 1, column 4 says that no arrow goes from $v_1$ to $v_4$. The 1s in row 2, column 2 and row 3, column 3 mean that $v_2$ and $v_3$ each have one loop. The resulting graph is Figure 16; its edges are left unnamed because the matrix does not fix their names.

![Figure 16. A directed graph with the given adjacency matrix](../../images/Ch10_Digraph-From-Matrix.png)

*Figure 16. A directed graph with the given adjacency matrix*

### 2.3 Adjacency Matrices of Undirected Graphs and Symmetric Matrices

The adjacency matrix of an undirected graph is defined in the same way: order the vertices and set the $(i, j)$ entry to the number of edges connecting the $`i`$th and $`j`$th vertices.

> **Definition:** Let $G$ be an undirected graph with ordered vertices $v_1, v_2, \ldots, v_n$. The **adjacency matrix** of $G$ is the $n \times n$ matrix $\mathbf{A} = (a_{ij})$ over the set of nonnegative integers such that $a_{ij}$ is the number of edges connecting $v_i$ and $v_j$ for all $i, j = 1, 2, \ldots, n$.

![Figure 17. An undirected graph whose adjacency matrix is to be found](../../images/Ch10_Undirected-Adjacency.png)

*Figure 17. An undirected graph whose adjacency matrix is to be found*

**Example 10.2.4 (The Adjacency Matrix of an Undirected Graph).** In the graph of Figure 17, $v_1$ is joined to $v_2$ and to $v_4$ by one edge each. $v_2$ has the loop $e_3$, is joined to $v_3$ by the parallel edges $e_4, e_5$, and to $v_4$ by the edge $e_6$. $v_4$ has the loop $e_7$. Hence the adjacency matrix is as follows.

```math
\mathbf{A} = \begin{array}{c|cccc} & v_1 & v_2 & v_3 & v_4 \\ \hline v_1 & 0 & 1 & 0 & 1 \\ v_2 & 1 & 1 & 2 & 1 \\ v_3 & 0 & 2 & 0 & 0 \\ v_4 & 1 & 1 & 0 & 1 \end{array}
```

The entries of this matrix satisfy $a_{ij} = a_{ji}$ for all $i, j$; that is, the matrix looks the same when flipped across its main diagonal.

> **Definition:** An $n \times n$ square matrix $\mathbf{A} = (a_{ij})$ is called **symmetric** if, and only if, $a_{ij} = a_{ji}$ for all $i, j = 1, 2, \ldots, n$.

The number of edges joining $v_i$ and $v_j$ equals the number of edges joining $v_j$ and $v_i$, so the adjacency matrix of any undirected graph is symmetric.

> **Caution:** Under the textbook's definition a loop contributes 1 to a main diagonal entry of the adjacency matrix, whereas the degree counts a loop twice, so the degree of a vertex with a loop differs from the sum of its row. For example, in Figure 17 the row of $v_2$ sums to $1 + 1 + 2 + 1 = 5$, but $\deg(v_2) = 6$. The degree equals the row sum plus the number of loops at the vertex.

> **[Data Structures]** An adjacency matrix is stored directly as a two-dimensional array, so the number of edges between two vertices can be read from a single entry. With $n$ vertices, however, it needs $n^2$ cells even when there are few edges, so graphs with few edges are often stored as adjacency lists, which keep a list of adjacent vertices for each vertex.

### 2.4 Adjacency Matrices and Connected Components

![Figure 18. A graph with three connected components, loops, and parallel edges](../../images/Ch10_Components-Adjacency.png)

*Figure 18. A graph with three connected components, loops, and parallel edges*

The graph of Figure 18 consists of three connected components. With the vertices in the order $v_1, \ldots, v_7$, its adjacency matrix is as follows.

```math
\mathbf{A} = \begin{bmatrix} 1 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 2 & 0 & 0 & 0 & 0 \\ 1 & 2 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 2 \\ 0 & 0 & 0 & 0 & 0 & 2 & 0 \end{bmatrix}
```

This matrix consists of square blocks of different sizes ($3 \times 3$, $2 \times 2$, $`2 \times 2`$) down its diagonal and 0s everywhere else. This happens because no edge joins a vertex of one connected component to a vertex of another. For instance, $v_1, v_2, v_3$ share no edges with $v_4, \ldots, v_7$, so all entries of the first three rows from the fourth column on, and of the first three columns from the fourth row on, are 0. Writing $\mathbf{O}$ for a matrix whose entries are all 0, the matrix is a block diagonal matrix of the following form.

```math
\mathbf{A} = \begin{bmatrix} \mathbf{A}_1 & \mathbf{O} & \mathbf{O} \\ \mathbf{O} & \mathbf{A}_2 & \mathbf{O} \\ \mathbf{O} & \mathbf{O} & \mathbf{A}_3 \end{bmatrix}
```

**Theorem 10.2.1.** Let $G$ be a graph with connected components $G_1, G_2, \ldots, G_k$, where $G_i$ has $n_i$ vertices. If the vertices of each connected component are numbered consecutively, then the adjacency matrix of $G$ has the following form, where each $`\mathbf{A}_i`$ is the $n_i \times n_i$ adjacency matrix of $G_i$ and each $\mathbf{O}$ is a matrix whose entries are all 0.

```math
\begin{bmatrix} \mathbf{A}_1 & \mathbf{O} & \mathbf{O} & \cdots & \mathbf{O} \\ \mathbf{O} & \mathbf{A}_2 & \mathbf{O} & \cdots & \mathbf{O} \\ \mathbf{O} & \mathbf{O} & \mathbf{A}_3 & \cdots & \mathbf{O} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ \mathbf{O} & \mathbf{O} & \mathbf{O} & \cdots & \mathbf{A}_k \end{bmatrix}
```

### 2.5 Matrix Multiplication

Matrix multiplication is an operation used in many contexts, including counting walks in graphs. Here only matrices with real entries are considered. The product of two matrices is built from scalar products of rows and columns.

> **Definition:** Suppose the entries of matrices $\mathbf{A}$ and $\mathbf{B}$ are real numbers and the number $n$ of elements in the $`i`$th row of $\mathbf{A}$ equals the number of elements in the $`j`$th column of $\mathbf{B}$. The **scalar product** or dot product of the $`i`$th row of $\mathbf{A}$ and the $`j`$th column of $\mathbf{B}$ is the following real number.

```math
\begin{bmatrix} a_{i1} & a_{i2} & \cdots & a_{in} \end{bmatrix} \begin{bmatrix} b_{1j} \\ b_{2j} \\ \vdots \\ b_{nj} \end{bmatrix} = a_{i1} b_{1j} + a_{i2} b_{2j} + \cdots + a_{in} b_{nj}
```

More generally, if the number of columns of $\mathbf{A}$ equals the number of rows of $\mathbf{B}$, the product $\mathbf{A}\mathbf{B}$ is defined. Its $(i, j)$ entry is the scalar product of the $`i`$th row of $\mathbf{A}$ and the $`j`$th column of $\mathbf{B}$.

> **Definition:** Let $\mathbf{A} = (a_{ij})$ be an $m \times k$ matrix and $\mathbf{B} = (b_{ij})$ a $k \times n$ matrix with real entries. The (matrix) **product** of $\mathbf{A}$ times $\mathbf{B}$, denoted $\mathbf{A}\mathbf{B}$, is the $m \times n$ matrix $(c_{ij})$ whose $(i, j)$ entry is as follows for each $i = 1, \ldots, m$ and $j = 1, \ldots, n$.

```math
c_{ij} = a_{i1} b_{1j} + a_{i2} b_{2j} + \cdots + a_{ik} b_{kj} = \sum_{r=1}^{k} a_{ir} b_{rj}
```

**Example 10.2.7 (Computing a Matrix Product).** The task is to compute the product of the following two matrices.

```math
\mathbf{A} = \begin{bmatrix} 2 & 0 & 3 \\ -1 & 1 & 0 \end{bmatrix}, \qquad \mathbf{B} = \begin{bmatrix} 4 & 3 \\ 2 & 2 \\ -2 & -1 \end{bmatrix}
```

$\mathbf{A}$ has size $2 \times 3$ and $\mathbf{B}$ has size $3 \times 2$, so the number of columns of $\mathbf{A}$ and the number of rows of $\mathbf{B}$ are both 3; the product can be computed, and it is a $2 \times 2$ matrix. Its entries are as follows.

```math
\begin{aligned} c_{11} &= 2 \cdot 4 + 0 \cdot 2 + 3 \cdot (-2) = 8 + 0 - 6 = 2 \\ c_{12} &= 2 \cdot 3 + 0 \cdot 2 + 3 \cdot (-1) = 6 + 0 - 3 = 3 \\ c_{21} &= (-1) \cdot 4 + 1 \cdot 2 + 0 \cdot (-2) = -4 + 2 + 0 = -2 \\ c_{22} &= (-1) \cdot 3 + 1 \cdot 2 + 0 \cdot (-1) = -3 + 2 + 0 = -1 \end{aligned}
```

Hence the product is as follows.

```math
\mathbf{A}\mathbf{B} = \begin{bmatrix} 2 & 3 \\ -2 & -1 \end{bmatrix}
```

Matrix multiplication resembles multiplication of real numbers in some ways and differs from it in others. First, any two real numbers can be multiplied, but matrices can be multiplied only when their sizes are compatible. If $\mathbf{A}$ is $3 \times 2$ and $\mathbf{B}$ is $2 \times 4$, then $\mathbf{A}\mathbf{B}$ is defined, but $\mathbf{B}\mathbf{A}$ is not, because $\mathbf{B}$ has 4 columns and $\mathbf{A}$ has 3 rows. Second, multiplication of real numbers is commutative, whereas matrix multiplication is not.

```math
\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 2 \\ 0 & 1 \end{bmatrix} \qquad \text{but} \qquad \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}
```

On the other hand, both are associative: $(\mathbf{A}\mathbf{B})\mathbf{C} = \mathbf{A}(\mathbf{B}\mathbf{C})$ whenever the products are defined.

### 2.6 Identity Matrices and Powers of a Matrix

Just as 1 is the identity element of multiplication for real numbers, there are matrices that play the role of an identity for matrix products.

> **Definition:** For each positive integer $n$, the $n \times n$ **identity matrix** $`\mathbf{I}_n = (\delta_{ij})`$ is the $n \times n$ matrix whose main diagonal entries are all 1 and whose other entries are all 0; it is written $\mathbf{I}$ when the size is clear from context. That is, for all $i, j = 1, 2, \ldots, n$, $\delta_{ij} = 1$ if $i = j$ and $\delta_{ij} = 0$ if $i \neq j$.

In general, if $\mathbf{A}$ is an $m \times n$ matrix, then $\mathbf{A}\mathbf{I}_n = \mathbf{A}$ and $\mathbf{I}_m\mathbf{A} = \mathbf{A}$. In the $(i, j)$ entry $\sum_{r=1}^{n} a_{ir} \delta_{rj}$ of $\mathbf{A}\mathbf{I}_n$, every term with $r \neq j$ is 0, and the remaining term is $a_{ij} \delta_{jj} = a_{ij}$.

A matrix can be multiplied by itself only when its numbers of rows and columns are equal. The zeroth power of a real number is defined as 1, and in the same spirit the zeroth power of a square matrix is defined as the identity matrix; the other powers are then defined recursively.

> **Definition:** For any $n \times n$ matrix $\mathbf{A}$, the **powers** of $\mathbf{A}$ are defined as follows: $\mathbf{A}^0 = \mathbf{I}$, where $\mathbf{I}$ is the $n \times n$ identity matrix, and $\mathbf{A}^n = \mathbf{A}\mathbf{A}^{n-1}$ for every integer $n \geq 1$.

**Example 10.2.10 (Powers of a Matrix).** The powers $\mathbf{A}^0, \mathbf{A}^1, \mathbf{A}^2, \mathbf{A}^3$ of the following matrix $\mathbf{A}$ are computed in turn from the definition.

```math
\begin{aligned} \mathbf{A} &= \begin{bmatrix} 1 & 2 \\ 2 & 0 \end{bmatrix} \\ \mathbf{A}^0 &= \mathbf{I} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \qquad \mathbf{A}^1 = \mathbf{A}\mathbf{A}^0 = \mathbf{A}\mathbf{I} = \mathbf{A} \\ \mathbf{A}^2 &= \mathbf{A}\mathbf{A}^1 = \begin{bmatrix} 1 & 2 \\ 2 & 0 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 2 & 0 \end{bmatrix} = \begin{bmatrix} 1 + 4 & 2 + 0 \\ 2 + 0 & 4 + 0 \end{bmatrix} = \begin{bmatrix} 5 & 2 \\ 2 & 4 \end{bmatrix} \\ \mathbf{A}^3 &= \mathbf{A}\mathbf{A}^2 = \begin{bmatrix} 1 & 2 \\ 2 & 0 \end{bmatrix} \begin{bmatrix} 5 & 2 \\ 2 & 4 \end{bmatrix} = \begin{bmatrix} 5 + 4 & 2 + 8 \\ 10 + 0 & 4 + 0 \end{bmatrix} = \begin{bmatrix} 9 & 10 \\ 10 & 4 \end{bmatrix} \end{aligned}
```

### 2.7 Counting Walks of Length n

As defined in Section 1.3, the length of a walk is its number of edges, with a repeated edge counted each time it occurs. For example, in the graph of Figure 19 the walk $v_2 e_3 v_3 e_4 v_2 e_2 v_2 e_3 v_3$ has length 4, counting $e_3$ twice.

![Figure 19. A graph for counting walks of length 2](../../images/Ch10_Walks-Length-Two.png)

*Figure 19. A graph for counting walks of length 2*

**Example (Counting Walks of Length 2).** How many walks of length 2 from $v_2$ to $v_2$ are there in the graph of Figure 19? Count them according to the vertex that the first edge leads to.

- Going to $v_1$ and back: one walk, $v_2 e_1 v_1 e_1 v_2$.
- Staying at $v_2$: one walk, $v_2 e_2 v_2 e_2 v_2$.
- Going to $v_3$ and back: four walks, $v_2 e_3 v_3 e_4 v_2$, $v_2 e_4 v_3 e_3 v_2$, $v_2 e_3 v_3 e_3 v_2$, $v_2 e_4 v_3 e_4 v_2$, obtained by the multiplication rule from 2 choices of the outgoing edge and 2 choices of the returning edge.

Hence the answer is $1 + 1 + 4 = 6$. This number can be obtained directly from a product of adjacency matrices. The adjacency matrix $\mathbf{A}$ of the graph and $\mathbf{A}^2$ are as follows.

```math
\mathbf{A} = \begin{array}{c|ccc} & v_1 & v_2 & v_3 \\ \hline v_1 & 0 & 1 & 0 \\ v_2 & 1 & 1 & 2 \\ v_3 & 0 & 2 & 0 \end{array}, \qquad \mathbf{A}^2 = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 1 & 2 \\ 0 & 2 & 0 \end{bmatrix} \begin{bmatrix} 0 & 1 & 0 \\ 1 & 1 & 2 \\ 0 & 2 & 0 \end{bmatrix} = \begin{bmatrix} 1 & 1 & 2 \\ 1 & 6 & 2 \\ 2 & 2 & 4 \end{bmatrix}
```

The entry of $\mathbf{A}^2$ in row 2, column 2 is 6, which equals the number of walks of length 2 from $v_2$ to $v_2$. This is no accident. The entry is the scalar product of row 2 and column 2 of $\mathbf{A}$, $1 \cdot 1 + 1 \cdot 1 + 2 \cdot 2$. By the multiplication rule the $`i`$th term is the number of walks of length 2 whose second vertex is $v_i$, and the sum $1 + 1 + 4 = 6$ is the total number of walks. Generalizing this reasoning gives the following theorem.

**Theorem 10.2.2.** If $G$ is a graph with vertices $v_1, v_2, \ldots, v_m$ and $\mathbf{A}$ is the adjacency matrix of $G$, then for each positive integer $n$ and all integers $i, j = 1, 2, \ldots, m$, the $(i, j)$ entry of $\mathbf{A}^n$ equals the number of walks of length $n$ from $v_i$ to $v_j$.

**Proof sketch.** The proof is by mathematical induction on $n$. For $n = 1$, a walk of length 1 is a single edge, so the statement is the definition of the adjacency matrix. Suppose the entries of $\mathbf{A}^k = (b_{ij})$ count the walks of length $k$. A walk of length $k + 1$ from $v_i$ to $v_j$ goes along a first edge to some vertex $v_r$ (in $a_{ir}$ ways) and then follows a walk of length $k$ to $v_j$ (in $b_{rj}$ ways). By the multiplication and addition rules the number of such walks is $\sum_{r=1}^{m} a_{ir} b_{rj}$, which is the $(i, j)$ entry of $\mathbf{A}^{k+1} = \mathbf{A}\mathbf{A}^k$. ∎

> **Key Point:** Raising the adjacency matrix to the $`n`$th power gives the numbers of walks of length $n$ for all pairs of vertices at once. For example, in the same graph the entry of $\mathbf{A}^3 = \mathbf{A}\mathbf{A}^2$ in row 2, column 3 is $1 \cdot 2 + 1 \cdot 2 + 2 \cdot 4 = 12$, so there are 12 walks of length 3 from $v_2$ to $v_3$.

---

<br>

## 3. Isomorphisms of Graphs

The two drawings on the left of Figure 20 show one and the same graph $G$: they have the same vertex set, the same edge set, and the same edge-endpoint function. In other words, a graph is determined not by the shape of a drawing but by which edges join which vertices.

### 3.1 Definition of Isomorphism

![Figure 20. Two drawings of the same graph G and a graph G' that differs only in labels](../../images/Ch10_Same-Graph-Relabeled.png)

*Figure 20. Two drawings of the same graph G and a graph G' that differs only in labels*

The graph $G'$ on the right of Figure 20 is a different graph from $G$. For instance, in $G$ the endpoints of $e_1$ are $v_1$ and $v_2$, whereas in $G'$ the endpoints of $e_1$ are $v_1$ and $v_3$. Yet $G'$ has the same shape as $G$. If the vertices and edges are relabeled by the functions in the following table, the endpoints of each edge of $G$ become the endpoints of the corresponding edge of $G'$.

| Vertex of $G$ | $v_1$ | $v_2$ | $v_3$ | $v_4$ | $v_5$ |
|:-----|:-----|:-----|:-----|:-----|:-----|
| Corresponding vertex of $G'$ | $v_1$ | $v_3$ | $v_5$ | $v_4$ | $v_2$ |
| **Edge of $G$** | $e_1$ | $e_2$ | $e_3$ | $e_4$ | $e_5$ |
| Corresponding edge of $G'$ | $e_1$ | $e_3$ | $e_5$ | $e_2$ | $e_4$ |

*Table 4. Correspondences sending the vertices and edges of G to those of G'*

For example, in $G$ the endpoints of $e_2$ are $v_2, v_3$, which correspond to $v_3, v_5$, and the edge $e_3$ of $G'$ corresponding to $e_2$ has exactly the endpoints $v_3, v_5$. Both correspondences are one-to-one and onto, that is, one-to-one correspondences. Graphs that differ only in the names of their vertices and edges are said to be isomorphic.

> **Definition:** Let $G$ and $G'$ be graphs with vertex sets $V(G), V(G')$ and edge sets $E(G), E(G')$, respectively. $G$ is **isomorphic** to $G'$ if, and only if, there exist one-to-one correspondences $g: V(G) \to V(G')$ and $h: E(G) \to E(G')$ such that the following holds for every $v \in V(G)$ and $e \in E(G)$. In this case $g$ and $h$ are said to preserve the edge-endpoint functions, and the pair of correspondences is called an isomorphism.

```math
v \text{ is an endpoint of } e \iff g(v) \text{ is an endpoint of } h(e) \qquad (10.3.1)
```

Formula (10.3.1) says that "$`v`$ is an endpoint of $e$" and "$`g(v)`$ is an endpoint of $h(e)$" are equivalent. In words, $G$ and $G'$ are isomorphic when their vertices and their edges can be paired off by one-to-one correspondences so that paired edges always join paired vertices.

### 3.2 Showing That Two Graphs Are Isomorphic

![Figure 21. Two isomorphic graphs G and G'](../../images/Ch10_Isomorphic-Graphs.png)

*Figure 21. Two isomorphic graphs G and G'*

**Example 10.3.1 (Showing That Two Graphs Are Isomorphic).** The task is to show that the two graphs of Figure 21 are isomorphic. This requires one-to-one correspondences $g: V(G) \to V(G')$ and $h: E(G) \to E(G')$ such that for all $v \in V(G)$ and $e \in E(G)$, "$`v`$ is an endpoint of $e$ $\iff$ $g(v)$ is an endpoint of $h(e)$." Finding such functions is partly trial and error and partly deduction.

- $e_2$ and $e_3$ are parallel edges with the same endpoints, so $h(e_2)$ and $h(e_3)$ must also be parallel. The only parallel edges of $G'$ are $f_1, f_2$, so $\lbrace h(e_2), h(e_3)\rbrace = \lbrace f_1, f_2\rbrace$. Moreover, the endpoints $v_3, v_4$ of $e_2, e_3$ must go to the endpoints $w_1, w_5$ of $f_1, f_2$.
- Four distinct edges ($`e_1, e_4, e_5, e_7`$) are incident on $v_1$, so four distinct edges must be incident on $g(v_1)$, because every edge incident on $g(v_1)$ is the image under $h$ of an edge incident on $v_1$ and $h$ is a one-to-one correspondence. The only vertex of $G'$ with four incident edges is $w_2$, so $g(v_1) = w_2$.
- If $g(v_3) = w_1$ is chosen, then since $v_1$ and $v_3$ are the endpoints of $e_1$, $g(v_1) = w_2$ and $g(v_3) = w_1$ must be the endpoints of $h(e_1)$, so $h(e_1) = f_3$.

Continuing in this way, making arbitrary choices where necessary, one obtains an isomorphism. One such pair is $g(v_1) = w_2$, $g(v_2) = w_3$, $g(v_3) = w_1$, $g(v_4) = w_5$, $g(v_5) = w_4$ together with the $h$ in the following table. The table also verifies (10.3.1) for each edge of $G$.

| Edge $e$ of $G$ | Endpoints in $G$ | Images of the endpoints under $g$ | $h(e)$ | Endpoints of $h(e)$ in $G'$ |
|:-----|:-----|:-----|:-----|:-----|
| $e_1$ | $v_1, v_3$ | $w_2, w_1$ | $f_3$ | $w_1, w_2$ |
| $e_2$ | $v_3, v_4$ | $w_1, w_5$ | $f_1$ | $w_1, w_5$ |
| $e_3$ | $v_3, v_4$ | $w_1, w_5$ | $f_2$ | $w_1, w_5$ |
| $e_4$ | $v_1, v_4$ | $w_2, w_5$ | $f_7$ | $w_5, w_2$ |
| $e_5$ | $v_1, v_5$ | $w_2, w_4$ | $f_6$ | $w_2, w_4$ |
| $e_6$ | $v_2, v_5$ | $w_3, w_4$ | $f_5$ | $w_3, w_4$ |
| $e_7$ | $v_1, v_2$ | $w_2, w_3$ | $f_4$ | $w_2, w_3$ |

*Table 5. An isomorphism from G to G' and a check that endpoints are preserved*

In every row the vertex sets in the third and fifth columns agree, so $g$ and $h$ preserve the edge-endpoint functions. This choice of $h$ is not the only one; for example, $h(e_2) = f_2$ and $h(e_3) = f_1$ also work.

### 3.3 Graph Isomorphism as an Equivalence Relation

Graph isomorphism is a reflexive, symmetric, and transitive relation on a set of graphs, that is, an equivalence relation.

**Theorem 10.3.1 (Graph Isomorphism Is an Equivalence Relation).** Let $S$ be a set of graphs and let $R$ be the relation of graph isomorphism on $S$. Then $R$ is an equivalence relation on $S$.

**Proof sketch.** The identity functions on the vertex set and the edge set form an isomorphism from $G$ to $G$ (reflexive). The inverses of the two one-to-one correspondences of an isomorphism also preserve endpoints, so they form an isomorphism (symmetric). Composing an isomorphism from $G$ to $G'$ with an isomorphism from $G'$ to $G''$ gives an isomorphism from $G$ to $G''$ (transitive). ∎

Because of the symmetry property, one can simply say "$`G`$ and $G'$ are isomorphic" instead of "$`G`$ is isomorphic to $G'$" or "$`G'`$ is isomorphic to $G$." An equivalence relation partitions a set into equivalence classes, so a collection of graphs splits into **isomorphism classes**, each consisting of mutually isomorphic graphs.

### 3.4 Isomorphic Invariants

There is a general algorithm for deciding whether two graphs are isomorphic: generate every one-to-one correspondence from the vertex set of $G$ to that of $G'$ and every one-to-one correspondence between the edge sets, and check whether each pair preserves the edge-endpoint functions. This algorithm, however, takes an unreasonably long time even on a fast computer. If $G$ and $G'$ each have $n$ vertices and $m$ edges, $n! \cdot m!$ pairs must be checked.

No general method faster than this is known. Some simple checks, however, can rule out isomorphism. For example, isomorphic graphs have equally many vertices, since their vertex sets are in one-to-one correspondence. A graph with 16 vertices and a graph with 17 vertices can therefore be declared nonisomorphic at once. In general, a property that graph isomorphism always carries from one graph to the other is called an isomorphic invariant.

> **Definition:** A property $P$ is called an **isomorphic invariant** for graph isomorphism if, and only if, for any graphs $G$ and $G'$, "if $G$ has property $P$ and $G'$ is isomorphic to $G$, then $G'$ has property $P$."

**Theorem 10.3.2.** Each of the following properties is an invariant for graph isomorphism, where $n$, $m$, and $k$ are nonnegative integers.

1. has $n$ vertices
2. has $m$ edges
3. has a vertex of degree $k$
4. has $m$ vertices of degree $k$
5. has a circuit of length $k$
6. has a simple circuit of length $k$
7. has $m$ simple circuits of length $k$
8. is connected
9. has an Euler circuit
10. has a Hamiltonian circuit

![Figure 22. Two pairs of nonisomorphic graphs](../../images/Ch10_Non-Isomorphic-Pairs.png)

*Figure 22. Two pairs of nonisomorphic graphs*

**Example 10.3.3 (Showing That Two Graphs Are Not Isomorphic).** The two pairs in Figure 22 are shown to be nonisomorphic by finding isomorphic invariants they do not share. (1) $G$ has nine edges and $G'$ has only eight, so they are not isomorphic by invariant 2 of Theorem 10.3.2. (2) $H$ and $H'$ both have five vertices and seven edges, but $H$ has a vertex of degree 4 (the left one of its two top vertices), while the degrees of $H'$ are only $3, 3, 3, 3, 2$, so they are not isomorphic by invariant 3.

> **Caution:** Isomorphic invariants can only show that two graphs are not isomorphic. Two graphs that share all the invariants of Theorem 10.3.2 are not guaranteed to be isomorphic; to show that graphs are isomorphic, one must actually find an isomorphism.

### 3.5 Isomorphism of Simple Graphs

When $G$ and $G'$ are both simple, each edge is determined by its pair of endpoints, so the definition of isomorphism can be written without a correspondence between edges.

> **Definition:** If $G$ and $G'$ are simple graphs, then $G$ is **isomorphic** to $G'$ if, and only if, there exists a one-to-one correspondence $g: V(G) \to V(G')$ between their vertex sets such that the following holds for all vertices $u, v$ of $G$.

```math
\lbrace u, v\rbrace \text{ is an edge in } G \iff \lbrace g(u), g(v)\rbrace \text{ is an edge in } G' \qquad (10.3.2)
```

That is, two vertices of $G$ are joined by an edge exactly when the corresponding two vertices of $G'$ are joined by an edge.

![Figure 23. Two simple graphs to be tested for isomorphism](../../images/Ch10_Simple-Graph-Isomorphism.png)

*Figure 23. Two simple graphs to be tested for isomorphism*

**Example 10.3.5 (Isomorphism of Simple Graphs).** Are the two graphs of Figure 23 isomorphic? Yes. The only vertex of degree 3 in $G$ is $a$ and the only one in $G'$ is $y$, so set $g(a) = y$. Match $b$ and $w$, which have degree 1, and send the remaining $c, d$ to $x, z$, defining $g(a) = y$, $g(b) = w$, $g(c) = x$, $g(d) = z$. Then $g$ is a one-to-one correspondence, and the following table shows that $g$ sends edges to edges. Both graphs have four edges, so the edges of $G$ are sent onto all the edges of $G'$, and hence both directions of (10.3.2) hold.

| Edge of $G$ | Edge of $G'$ |
|:-----|:-----|
| $\lbrace a, b\rbrace$ | $\lbrace y, w\rbrace = \lbrace g(a), g(b)\rbrace$ |
| $\lbrace a, c\rbrace$ | $\lbrace y, x\rbrace = \lbrace g(a), g(c)\rbrace$ |
| $\lbrace a, d\rbrace$ | $\lbrace y, z\rbrace = \lbrace g(a), g(d)\rbrace$ |
| $\lbrace c, d\rbrace$ | $\lbrace x, z\rbrace = \lbrace g(c), g(d)\rbrace$ |

*Table 6. The vertex correspondence g sending the edges of G to the edges of G'*

---

<br>

## 4. Trees: Examples and Basic Properties

In mathematics a tree is a connected graph that contains no circuits. Like a botanical tree it branches out, but its branches never meet again to form a loop. This section presents examples of trees and the relation between the numbers of vertices and edges of a tree.

### 4.1 Trees and Forests

> **Definition:** A graph is **circuit-free** if, and only if, it has no circuits.

> **Definition:** A graph is a **tree** if, and only if, it is circuit-free and connected, and a graph that consists of a single vertex is a trivial tree.

> **Definition:** A graph is a **forest** if, and only if, it is circuit-free and not connected.

![Figure 24. Graphs that are trees (top row) and graphs that are not (bottom row)](../../images/Ch10_Trees-and-Non-Trees.png)

*Figure 24. Graphs that are trees (top row) and graphs that are not (bottom row)*

**Example 10.4.1 (Trees and Non-Trees).** The graphs (a)-(d) in the top row of Figure 24 are all connected and circuit-free, so they are trees; (b) is the trivial tree. The graphs in the bottom row are not trees. Graph (a) has a circuit through three vertices, in (b) two parallel edges form a circuit of length 2, and in (c) a single loop is a circuit of length 1. Graph (d) has no circuit but is not connected, so it is a forest rather than a tree.

### 4.2 Examples of Trees

Trees arise naturally in many fields.

**Example 10.4.2 (A Decision Tree).** A college gives entering students a two-part mathematics placement test and recommends a course according to the tree in Figure 25, which is read from left to right. For example, a student with 9 points on part I falls into the 8, 9, or 10 branch, so part II is consulted next; a part II score of 7 exceeds 6, so the recommendation is Math 110. A tree whose branches split according to the answers to questions like this is called a **decision tree**.

```mermaid
graph LR
    P1["Score on part I"] -->|"above 10"| P2a["Score on part II"]
    P1 -->|"8, 9, or 10"| P2b["Score on part II"]
    P1 -->|"below 8"| M1["Math 100"]
    P2a -->|"above 10"| M3["Math 120"]
    P2a -->|"10 or below"| M2a["Math 110"]
    P2b -->|"above 6"| M2b["Math 110"]
    P2b -->|"6 or below"| M1b["Math 100"]
```

*Figure 25. A decision tree that recommends a course from placement test scores*

### 4.3 Vertices of Degree 1 and Leaves

There is a surprising relation between the numbers of vertices and edges of a tree: for any positive integer $n$, any tree with $n$ vertices, whatever its shape, has $n - 1$ edges. A partial converse also holds: any connected graph with $n$ vertices and $n - 1$ edges is a tree. A small fact needed to prove these two theorems is that a nontrivial tree has a vertex of degree 1.

**Lemma 10.4.1.** Any tree that has more than one vertex has at least one vertex of degree 1.

**Proof sketch.** Given a tree $T$ with more than one vertex, pick any vertex $v$ and search outward along a path. Because $T$ is connected and has more than one vertex, no vertex has degree 0, so there is an edge along which to leave $v$. At each new vertex, check whether its degree is 1; if it is, stop, and if not, leave along an edge different from the one used to enter. Because $T$ is circuit-free, the vertices visited never repeat, and because $T$ has finitely many vertices, the process must stop. The vertex where it stops has degree 1. ∎

In fact, any tree with more than one vertex has at least two vertices of degree 1. Let $u$ be the vertex of degree 1 found by the search above, move along the only edge incident on $u$ to its neighbor, and continue searching, always leaving along an edge different from the one used to enter; since the tree has no circuit, the search never returns to $u$ and stops at a vertex of degree 1 different from $u$.

> **Definition:** Let $T$ be a tree. If $T$ has at least two vertices, then a vertex of degree 1 in $T$ is called a **leaf** (or a terminal vertex). The unique vertex in a trivial tree is also called a leaf.

> **Definition:** Let $T$ be a tree with at least two vertices. A vertex of degree greater than 1 in $T$ is called an **internal vertex** (or a branch vertex).

![Figure 26. A tree whose leaves and internal vertices are to be found](../../images/Ch10_Leaves-Internal-Vertices.png)

*Figure 26. A tree whose leaves and internal vertices are to be found*

**Example 10.4.5 (Leaves and Internal Vertices).** In the tree of Figure 26, the vertices of degree 1, $v_0, v_2, v_4, v_5, v_7, v_8$, are leaves, and the vertices of degree greater than 1, $v_6$ (degree 4), $v_1$ (degree 3), and $v_3$ (degree 3), are internal vertices.

### 4.4 Numbers of Vertices and Edges of a Tree

**Theorem 10.4.2.** For any positive integer $n$, any tree with $n$ vertices has $n - 1$ edges.

**Proof sketch.** Use mathematical induction on $n$. A tree with one vertex has no loops, so it has 0 edges. In a tree $T$ with $k + 1$ vertices, pick a vertex $v$ of degree 1, which exists by Lemma 10.4.1, and let $T'$ be the graph obtained by removing $v$ and the edge incident on it. $T'$ has no circuits. Also, a path in $T$ joining two vertices of $T'$ cannot pass through $v$, which has degree 1, so $T'$ is connected. Hence $T'$ is a tree with $k$ vertices, and by the inductive hypothesis it has $k - 1$ edges, so $T$ has $(k - 1) + 1 = k$ edges. ∎

**Example 10.4.6 (Determining Whether a Graph Is a Tree).** Can a graph with ten vertices and twelve edges be a tree? No. Theorem 10.4.2 requires a tree with ten vertices to have exactly nine edges.

**Example 10.4.7 (Finding Trees Satisfying Given Conditions).** The task is to find all nonisomorphic trees with four vertices. By Theorem 10.4.2, a tree with four vertices has three edges, so by the handshake theorem its total degree is $2 \times 3 = 6$. Also, as seen in Section 4.3, a tree with more than one vertex has at least two vertices of degree 1, and since it is connected it has no vertex of degree 0. The only combinations of four positive integers that sum to 6 and include at least two 1s are $1, 1, 1, 3$ and $1, 1, 2, 2$. Each combination corresponds to exactly one tree: the star-shaped tree and the straight-line tree of Figure 27.

![Figure 27. The two nonisomorphic trees with four vertices](../../images/Ch10_Trees-Four-Vertices.png)

*Figure 27. The two nonisomorphic trees with four vertices*

For the degrees $1, 1, 1, 3$, the vertex of degree 3 must be adjacent to all three other vertices, which determines the tree. For $1, 1, 2, 2$, the two vertices of degree 2 must be adjacent to each other and each adjacent to one leaf, which again determines the tree.

### 4.5 Removing an Edge of a Circuit

The second main theorem requires the following lemma, which is the same as Lemma 10.1.1 (c) in Section 1.5.

**Lemma 10.4.3.** If $G$ is any connected graph, $C$ is any circuit in $G$, and any one of the edges of $C$ is removed from $G$, then the graph that remains is connected.

The essential reason is that any two vertices of a circuit are connected by two different routes. If the circuit is drawn in the plane, one route goes clockwise and the other counterclockwise. For example, in the circuit of Figure 28 the clockwise path from $v_2$ to $v_3$ is $v_2 e_3 v_3$ and the counterclockwise path is $v_2 e_2 v_1 e_1 v_0 e_6 v_5 e_5 v_4 e_4 v_3$ (where $`v_6 = v_0`$). If a walk joining two vertices of $G$ uses the removed edge $e$, replace that step by the route that goes the other way around the rest of the circuit. Repeating this until $e$ no longer appears gives a walk that does not use $e$, so the remaining graph is still connected. ∎

![Figure 28. The clockwise and counterclockwise paths joining two vertices of a circuit](../../images/Ch10_Circuit-Two-Paths.png)

*Figure 28. The clockwise and counterclockwise paths joining two vertices of a circuit*

### 4.6 When a Connected Graph Is a Tree

The second main theorem is a partial converse of Theorem 10.4.2.

**Theorem 10.4.4.** For any positive integer $n$, if $G$ is a connected graph with $n$ vertices and $n - 1$ edges, then $G$ is a tree.

**Proof.** Let $n$ be a positive integer and let $G$ be an arbitrary connected graph with $n$ vertices and $n - 1$ edges. A tree is a connected, circuit-free graph, and $G$ is already known to be connected, so it suffices to show that $G$ is circuit-free. Suppose $G$ has a circuit $C$ in order to derive a contradiction. By Lemma 10.4.3, removing an edge of $C$ leaves a connected graph $G'$. If $G'$ has a circuit, repeat the process, removing an edge of the circuit to obtain a connected graph. Since there are finitely many edges, repeating this eventually yields a connected, circuit-free graph $G''$, that is, a tree. No vertices were removed, so $G''$ has $n$ vertices just as $G$ does, and by Theorem 10.4.2 it has $n - 1$ edges. But the supposition that $G$ has a circuit means that at least one edge was removed in forming $G''$, so $G''$ has at most $(n - 1) - 1 = n - 2$ edges. This contradicts the fact that $G''$ has $n - 1$ edges. Hence the supposition is false, $G$ is circuit-free, and $G$ is a tree. ∎

Theorem 10.4.4 is not a full converse of Theorem 10.4.2. Every connected graph with $n$ vertices and $n - 1$ edges is a tree, but not every graph with $n$ vertices and $n - 1$ edges is a tree.

![Figure 29. A graph with five vertices and four edges that is not a tree](../../images/Ch10_Not-Tree-Five-Vertices.png)

*Figure 29. A graph with five vertices and four edges that is not a tree*

**Example 10.4.8 (A Graph with $n$ Vertices and $n - 1$ Edges That Is Not a Tree).** The goal is a graph that has five vertices and four edges but is not a tree. By Theorem 10.4.4 such a graph must be disconnected. Figure 29 is an example: the three vertices $v_1, v_2, v_3$ form a circuit, and $v_4, v_5$, joined by the edge $e_4$, are separate from that circuit.

**Corollary 10.4.5.** If $G$ is any graph with $n$ vertices and $m$ edges, where $m$ and $n$ are positive integers and $m \geq n$, then $G$ has a circuit.

**Proof (by contradiction).** Suppose there is a circuit-free graph $G$ with $n$ vertices and $m$ edges, where $m \geq n$. Let $G_1, G_2, \ldots, G_k$ be the connected components of $G$, with $n_1, n_2, \ldots, n_k$ vertices, respectively. The connected components divide up the vertices, so $\sum_{i=1}^{k} n_i = n$. Since $G$ has no circuit, none of the components has a circuit, and since each is connected, each is a tree. So by Theorem 10.4.2, $G_i$ has $n_i - 1$ edges, and since the edges of $G$ are those of its components, the following holds.

```math
(\text{number of edges of } G) = \sum_{i=1}^{k} (n_i - 1) = (n_1 + n_2 + \cdots + n_k) - \underbrace{(1 + 1 + \cdots + 1)}_{k \text{ ones}} = n - k < n
```

The last inequality holds because $k \geq 1$. This contradicts the hypothesis that the number of edges $m$ is at least $n$, so $G$ has a circuit. ∎

> **Key Point:** Removing edges of circuits from a connected graph with $n$ vertices eventually leaves a subgraph that is a tree (Lemma 10.4.3), so a connected graph has at least $n - 1$ edges. Hence a graph with fewer than $n - 1$ edges is not connected.

---

<br>

## 5. Rooted Trees

A tree growing outdoors has a root, and a family tree listing all the descendants of one person also starts from a single person at its root. The vocabulary of rooted trees mixes words from both sources. Mathematically, a rooted tree is a tree with one vertex singled out as the root. Every vertex $v$ other than the root is reached from the root by exactly one path, since two different paths would yield a circuit. Like family trees, rooted trees are conventionally drawn with the root at the top and the branches growing downward.

### 5.1 Terminology of Rooted Trees

> **Definition:** A **rooted tree** is a tree in which one vertex is distinguished from the others and is called the root.

Rooted trees use the following terms.

- The **level** of a vertex is the number of edges along the unique path between it and the root.
- The **height** of a rooted tree is the maximum level of any vertex of the tree.
- Given the root or any internal vertex $v$, the **children** of $v$ are all those vertices that are adjacent to $v$ and are one level farther away from the root than $v$. If $w$ is a child of $v$, then $v$ is the **parent** of $w$, and two distinct vertices that are both children of the same parent are **siblings**.
- Given two distinct vertices $v$ and $w$, if $v$ lies on the unique path between $w$ and the root, then $v$ is an **ancestor** of $w$ and $w$ is a **descendant** of $v$.

![Figure 30. A rooted tree with its levels marked by dashed lines](../../images/Ch10_Rooted-Tree-Terms.png)

*Figure 30. A rooted tree with its levels marked by dashed lines*

In Figure 30 the root $r$ has level 0, and the numbers on the right give the level of each dashed line. $v$ is a child of $u$ and $u$ is the parent of $v$, and $v$ and $w$ are siblings with the same parent. The vertices in the pink region are all descendants of $u$, and $u$ is an ancestor of each of them. The deepest vertices have level 4, so the height of this tree is 4.

**Example 10.5.1 (Rooted Trees).** Figure 31 shows a tree with root $v_0$. The following questions are answered for this tree.

```mermaid
graph TD
    v0((v0)) --- v1((v1))
    v0 --- v2((v2))
    v0 --- v3((v3))
    v1 --- v4((v4))
    v4 --- v7((v7))
    v4 --- v8((v8))
    v4 --- v9((v9))
    v3 --- v5((v5))
    v3 --- v6((v6))
    v5 --- v10((v10))
```

*Figure 31. A tree with root v0*

| Question | Answer | Reason |
|:-----|:-----|:-----|
| Level of $v_5$ | 2 | the path $v_0 v_3 v_5$ has 2 edges |
| Level of $v_0$ | 0 | the path from the root to itself has no edges |
| Height of the tree | 3 | the vertices of greatest level, $v_7, v_8, v_9, v_{10}$, have level 3 |
| Children of $v_3$ | $v_5, v_6$ | they are adjacent to $v_3$ and one level below it |
| Parent of $v_2$ | $v_0$ | $v_2$ is a child of $v_0$ |
| Siblings of $v_8$ | $v_7, v_9$ | they have the same parent $v_4$ |
| Descendants of $v_3$ | $v_5, v_6, v_{10}$ | $v_3$ lies on their paths to the root |
| Number of leaves | 6 | $v_2, v_6, v_7, v_8, v_9, v_{10}$ have degree 1 |

*Table 7. Questions and answers about the tree with root v0*

> **Caution:** In the textbook a leaf is a vertex of degree 1 in a tree, so in a rooted tree the root is a leaf if its degree is 1. For example, if the tree consisting of vertices $v_0, v_1$ and one edge between them is given root $v_0$, then $v_1$ has level 1 and is the child of $v_0$, and both $v_0$ and $v_1$ are leaves. Many data structures books define a leaf of a rooted tree as "a vertex with no children," and under that definition the root is not a leaf in this case.

### 5.2 Binary Trees

A rooted tree in which no vertex has more than two children, and in which each child is marked as either a left or a right child, is a binary tree.

> **Definition:** A **binary tree** is a rooted tree in which every parent has at most two children, each child is designated either a left child or a right child (but not both), and every parent has at most one left child and at most one right child.

> **Definition:** A **full binary tree** is a binary tree in which each parent has exactly two children.

> **Definition:** The **left subtree** of a parent $v$ in a binary tree $T$ that has a left child is the binary tree whose root is the left child of $v$, whose vertices are the left child of $v$ and all its descendants, and whose edges are all those edges of $T$ that connect these vertices. The right subtree is defined analogously.

![Figure 32. A binary tree showing left children, right children, and subtrees](../../images/Ch10_Binary-Tree-Terms.png)

*Figure 32. A binary tree showing left children, right children, and subtrees*

In Figure 32, $r$ is the root, $v$ is the left child of $u$, and $x$ is the right child of $w$. The blue region is the left subtree of $w$ and the pink region is the right subtree of $w$. In a binary tree, even an only child is designated left or right, so drawings distinguish it by placing it to the lower left or lower right.

### 5.3 Numbers of Vertices of a Full Binary Tree

**Theorem 10.5.1.** If $k$ is a positive integer and $T$ is a full binary tree with $k$ internal vertices, then (1) $T$ has a total of $2k + 1$ vertices, and (2) $T$ has $k + 1$ leaves.

**Proof.** Let $k$ be a positive integer and $T$ a full binary tree with $k$ internal vertices.

(1) Split the vertices of $T$ into two disjoint groups: those with a parent and those without. The root is the only vertex without a parent. In a full binary tree each parent has exactly two children, and the parents are precisely the internal vertices, so the vertices having a parent are twice as many as the parents, namely $2k$. Hence:

```math
(\text{number of vertices of } T) = (\text{vertices with a parent}) + (\text{vertices without a parent}) = 2k + 1
```

(2) The number of vertices of $T$ is also the number of internal vertices plus the number of leaves, so $(\text{number of vertices of } T) = k + (\text{number of leaves})$. Equating the two expressions gives $2k + 1 = k + (\text{number of leaves})$, and solving gives $(2k + 1) - k = k + 1$ leaves. ∎

**Example 10.5.3 (Determining Whether a Certain Full Binary Tree Exists).** Can a full binary tree have 10 internal vertices and 13 terminal vertices? No. Theorem 10.5.1 forces a full binary tree with 10 internal vertices to have exactly $10 + 1 = 11$ leaves.

### 5.4 Height and Number of Leaves of a Binary Tree

A second theorem bounds the number of leaves that a binary tree of given height can have: a binary tree of height $h$ has at most $2^h$ leaves. Equivalently, a binary tree with $t$ leaves has height at least $\log_2 t$.

**Theorem 10.5.2.** For every integer $h \geq 0$, if $T$ is any binary tree with height $h$ and $t$ leaves, then $t \leq 2^h$. Equivalently, $\log_2 t \leq h$.

**Proof sketch.** Use strong mathematical induction on the height. A binary tree of height 0 has only the root, and this vertex is a leaf, so $t = 1 = 2^0$. In a binary tree $T$ of height $k + 1$ with root $v$, each subtree rooted at a child of $v$ is a binary tree of height at most $k$, so by the inductive hypothesis each has at most $2^k$ leaves. If $v$ has two children, the leaves of $T$ come from the leaves of the two subtrees, so $t \leq 2^k + 2^k = 2^{k+1}$. If $v$ has one child, $v$ itself has degree 1 and is also a leaf, so $t \leq 2^k + 1 \leq 2^{k+1}$.

Taking $\log_2$, which is an increasing function, of both sides of $t \leq 2^h$ gives the equivalent inequality $\log_2 t \leq h$. ∎

**Example 10.5.4 (Determining Whether a Certain Binary Tree Exists).** Can a binary tree of height 5 have 38 leaves? No. By Theorem 10.5.2 a binary tree of height 5 has no more than $2^5 = 32$ leaves, so 38 is impossible.

### 5.5 Binary Search Trees

A **binary search tree** is a binary tree designed so that data records, for example customer information, can be stored, looked up, and processed efficiently. Placing records in such a tree requires that they can be arranged in a total order. When the records lack a natural total order, each one is tagged with a **key**, an element of a totally ordered set such as a number or a word. The keys are stored at the vertices of the tree, and each key gives access to the record tagged with it.

A finished binary search tree satisfies the following ordering condition: for every vertex $v$, each key in the left subtree of $v$ is smaller than the key of $v$, and each key in the right subtree of $v$ is larger than the key of $v$. For example, for the keys 15, 10, 19, 25, 12, 4, the tree of Figure 33 (6) is a binary search tree. The left subtree of the root 15 contains 10, 4, 12, which are less than 15, the right subtree contains 19, 25, which are greater than 15, and the same property holds at 10 and at 19.

To insert a new key, start at the root, move left if the new key is smaller than the key at the vertex and right if it is larger, and when there is no child in that direction, create a new vertex in that position to hold the new key. Stated precisely, this is the following algorithm.

```text
Algorithm 10.5.1 (Building a Binary Search Tree)
Input: a totally ordered, nonempty set K of keys

Initialize T to have one vertex, the root, and no edges; choose a key from K for the root.
while (there are still keys to be added)
    Choose a key newkey from K to add. Let v := the root and success := 0.
    while (success = 0)
        if (newkey < key(v))
            then if (v has a left child) then v := the left child of v
                 else add a left child vL to T and an edge {v, vL},
                      insert newkey as the key of vL, and let success := 1
        if (newkey > key(v))
            then if (v has a right child) then v := the right child of v
                 else add a right child vR to T and an edge {v, vR},
                      insert newkey as the key of vR, and let success := 1
    end while
end while
Output: a binary search tree T for the set K of keys
```

**Example 10.5.5 (Steps for Building a Binary Search Tree).** A binary search tree is built by inserting the keys 15, 10, 19, 25, 12, 4 in that order, naming each vertex by the key it holds.

1. Insert 15: make 15 the root.
2. Insert 10: $10 < 15$ and 15 has no left child, so make 10 the left child of 15 and join them by an edge.
3. Insert 19: $19 > 15$ and 15 has no right child, so make 19 the right child of 15.
4. Insert 25: $25 > 15$ and 15 has the right child 19, so compare with 19. $25 > 19$ and 19 has no right child, so make 25 the right child of 19.
5. Insert 12: $12 < 15$, so compare with the left child 10 of 15. $12 > 10$ and 10 has no right child, so make 12 the right child of 10.
6. Insert 4: $4 < 15$, so compare with 10. $4 < 10$ and 10 has no left child, so make 4 the left child of 10.

![Figure 33. A binary search tree built by inserting the keys 15, 10, 19, 25, 12, 4 in turn](../../images/Ch10_Binary-Search-Tree-Steps.png)

*Figure 33. A binary search tree built by inserting the keys 15, 10, 19, 25, 12, 4 in turn*

At each step of Figure 33 the pink vertex is the newly inserted key.

The algorithm does not fix the order in which the keys are inserted, and a different order usually produces a different binary search tree. For example, inserting the same keys in the order 19, 10, 25, 4, 15, 12 makes 19 the root with left child 10 and right child 25; 10 receives the left child 4 and the right child 15; and 12 becomes the left child of 15. This tree has height 3, greater than the height 2 of the tree in Figure 33 (6).

> **[Data Structures]** Searching a binary search tree for a key starts at the root and moves left or right according to each comparison, just as inserting a key does, so the number of comparisons is at most the height of the tree plus 1. Inserting the keys in sorted order produces a straight line, which has the greatest height.

---

<br>

## 6. Spanning Trees and a Shortest Path Algorithm

This section studies the problem of finding the most economical tree that connects all the vertices of a connected graph, and the problem of finding a shortest path between two vertices.

### 6.1 Spanning Trees

An airline plans to extend its service into the Midwest of the United States, and the Federal Aviation Authority has approved the routes shown in Figure 34. The eight cities are Minneapolis, Milwaukee, Chicago, Detroit, Cincinnati, Louisville, St. Louis, and Nashville. The numbers on the edges are distances between cities in kilometers and are used from Section 6.2 on.

![Figure 34. The permitted routes and the distances between cities](../../images/Ch10_Airline-Routes.png)

*Figure 34. The permitted routes and the distances between cities*

The airline wants to advertise that it serves all eight cities while operating as few routes as possible to keep costs down. Serving all the cities means that one can travel from any city to any other, possibly changing planes. Surprisingly, the number of routes in such a system is determined: the graph of any route system satisfying the company's wishes must be a tree. If the graph had a circuit, Lemma 10.4.3 would allow one route on the circuit to be dropped while the graph stays connected, so the number of routes could be reduced further. Since a tree with eight vertices always has seven edges, a minimal route system connecting all eight cities has exactly seven routes.

> **Definition:** A **spanning tree** for a graph $G$ is a subgraph of $G$ that contains every vertex of $G$ and is a tree.

The argument above is summarized in the following proposition.

**Proposition 10.6.1.** (1) Every connected graph has a spanning tree. (2) Any two spanning trees for a graph have the same number of edges.

**Proof of (1).** Let $G$ be a connected graph. If $G$ is circuit-free, then $G$ is its own spanning tree. Otherwise, remove an edge of a circuit $C_1$; by Lemma 10.4.3 the remaining subgraph is connected. If this subgraph is circuit-free, it is a spanning tree; if it has a circuit $C_2$, remove an edge of $C_2$ in turn. Continuing to remove edges of circuits in this way eventually yields a connected, circuit-free subgraph $T$, because $G$ has finitely many edges and no removal at any stage disconnects the subgraph. No vertices were removed, so $T$ contains every vertex of $G$ and is therefore a spanning tree for $G$. ∎

Part (2) follows immediately from Theorem 10.4.2: if $G$ has $n$ vertices, every spanning tree is a tree with $n$ vertices and therefore has $n - 1$ edges.

![Figure 35. A graph G and its three spanning trees](../../images/Ch10_Spanning-Trees-Example.png)

*Figure 35. A graph G and its three spanning trees*

**Example 10.6.1 (Finding All Spanning Trees).** The task is to find all spanning trees for the graph $G$ on the left of Figure 35. The only circuit of $G$ is $v_2 v_1 v_4 v_2$, and removing any one of its three edges gives a tree. The edges $\lbrace v_0, v_5\rbrace$, $\lbrace v_5, v_4\rbrace$, $\lbrace v_2, v_3\rbrace$ outside the circuit cannot be removed, because removing one of them would disconnect a vertex. Hence $G$ has the three spanning trees shown on the right of Figure 35.

### 6.2 Minimum Spanning Trees

Suppose the distance of each route is written on it, as in Figure 34, and the airline wants to serve all the cities with a route system of minimum total distance. For the same reason as before, such a system is again a tree.

> **Definition:** A **weighted graph** is a graph in which each edge has an associated positive real number weight. The sum of the weights of all the edges is the total weight of the graph. If $G$ is a weighted graph and $e$ is an edge of $G$, then $w(e)$ denotes the weight of $e$ and $w(G)$ denotes the total weight of $G$.

> **Definition:** A **minimum spanning tree** for a connected, weighted graph is a spanning tree that has the least possible total weight compared with all other spanning trees for the graph.

Listing every spanning tree and keeping one of least total weight is not practical, because the number of spanning trees is very large. For instance, a complete graph with $n$ vertices has $n^{n-2}$ spanning trees. Kruskal's algorithm and Prim's algorithm build minimum spanning trees far more efficiently.

### 6.3 Kruskal's Algorithm

Kruskal's algorithm goes through the edges of a connected, weighted graph from lightest to heaviest. Each edge it looks at is put into the growing minimum spanning tree unless doing so would close a circuit. Once $n - 1$ edges have been accepted, where $n$ is the number of vertices, those edges and all the vertices of the graph make up a minimum spanning tree.

```text
Algorithm 10.6.1 (Kruskal)
Input: G, a connected, weighted graph with n vertices (n a positive integer)

1. Initialize T to have all the vertices of G and no edges.
2. Let E be the set of all edges of G, and let m := 0.
3. while (m < n - 1)
   3a. Find an edge e in E of least weight.
   3b. Delete e from E.
   3c. if (adding e to the edge set of T does not produce a circuit)
           then add e to the edge set of T and let m := m + 1
   end while
Output: T (a minimum spanning tree for G)
```

**Example 10.6.2 (Action of Kruskal's Algorithm).** Kruskal's algorithm is applied to the graph of Figure 34 ($`n = 8`$). Examining the edges in order of weight gives the following.

| Iteration | Edge considered | Weight | Action | Reason |
|:-----|:-----|:-----|:-----|:-----|
| 1 | Chicago-Milwaukee | 119 | added | no circuit is created |
| 2 | Louisville-Cincinnati | 134 | added | no circuit is created |
| 3 | Louisville-Nashville | 243 | added | no circuit is created |
| 4 | Cincinnati-Detroit | 370 | added | no circuit is created |
| 5 | St. Louis-Louisville | 390 | added | no circuit is created |
| 6 | St. Louis-Chicago | 422 | added | no circuit is created |
| 7 | Chicago-Louisville | 433 | not added | Chicago, St. Louis, Louisville form a circuit |
| 8 | Louisville-Detroit | 493 | not added | Louisville, Cincinnati, Detroit form a circuit |
| 9 | Louisville-Milwaukee | 560 | not added | Louisville, St. Louis, Chicago, Milwaukee form a circuit |
| 10 | Minneapolis-Chicago | 571 | added | it is the seventh edge, so the algorithm stops |

*Table 8. Action of Kruskal's algorithm on the airline route graph*

The resulting minimum spanning tree consists of the red edges in Figure 36, and its total weight is $119 + 134 + 243 + 370 + 390 + 422 + 571 = 2{,}249$ km.

![Figure 36. A minimum spanning tree of the airline route graph](../../images/Ch10_Airline-MST.png)

*Figure 36. A minimum spanning tree of the airline route graph*

**Theorem 10.6.2 (Correctness of Kruskal's Algorithm).** When a connected, weighted graph is input to Kruskal's algorithm, the output is a minimum spanning tree.

**Proof.** Let $G$ be a connected, weighted graph with $n$ vertices, and let $T$ be the subgraph produced by Kruskal's algorithm.

First, $T$ is shown to be a spanning tree. The algorithm never adds an edge that would complete a circuit, so $T$ is circuit-free. Because $G$ is connected, as long as $T$ is not connected an edge joining two different connected components of $T$ remains in $E$ (such an edge creates no circuit, so it has never been rejected, and if it had been added its endpoints would lie in the same component), and adding such an edge creates no circuit, so the loop continues until $m = n - 1$. Each connected component of a circuit-free graph is a tree, so a circuit-free graph with $k$ components has $n - k$ edges. At the end $T$ has $n - 1$ edges, so it has one component, and $T$ is a spanning tree containing every vertex of $G$.

Next, $T$ is shown to have minimum total weight. Among the minimum spanning trees for $G$, let $T_1$ be one that has the maximum number of edges in common with $T$, and suppose $T \neq T_1$. The two trees have the same vertex set and the same number of edges, $n - 1$, so there is an edge in $T$ that is not in $T_1$. Among such edges, let $e$ be the one that Kruskal's algorithm added to $T$ first. Then every edge added to $T$ before $e$ is in $T_1$.

1. The graph obtained by adding $e$ to $T_1$ has $n$ vertices and $n$ edges, so by Corollary 10.4.5 it has a circuit. Since $T_1$ is circuit-free, this circuit contains $e$. Since $T$ is circuit-free, not all edges of this circuit can be in $T$, so the circuit has an edge $e'$ not in $T$. Since $e$ is in $T$, $e' \neq e$.
2. Let $T_2$ be the graph obtained from $T_1$ by removing $e'$ and adding $e$. It is obtained from the connected graph $T_1$ plus $e$ by removing an edge $e'$ of a circuit, so by Lemma 10.4.3 $T_2$ is connected. $T_2$ has $n$ vertices and $n - 1$ edges, so by Theorem 10.4.4 it is a tree and hence a spanning tree for $G$. Its total weight is $w(T_2) = w(T_1) - w(e') + w(e)$.
3. $w(e) \leq w(e')$. If $w(e') < w(e)$, the algorithm would have examined $e'$ before $e$, and since $e'$ is not in $T$, it was rejected then because it formed a circuit with edges already in $T$. Those edges were added before $e$, so they are all in $T_1$; since $e'$ is also in $T_1$, $T_1$ would contain a circuit, a contradiction.
4. Hence the following holds.

```math
w(T_2) = w(T_1) - \underbrace{\big(w(e') - w(e)\big)}_{\geq 0} \leq w(T_1)
```

Since $T_1$ is a minimum spanning tree, the spanning tree $T_2$ with $w(T_2) \leq w(T_1)$ is also a minimum spanning tree. But $T_2$ is obtained from $T_1$ by removing the edge $e'$, which is not in $T$, and adding the edge $e$ of $T$, so it has one more edge in common with $T$ than $T_1$ does. This contradicts the choice of $T_1$ as a minimum spanning tree with the maximum number of edges in common with $T$. Hence $T = T_1$, and $T$ is a minimum spanning tree. ∎

### 6.4 Prim's Algorithm

Prim's algorithm takes a different approach. Starting from one vertex, it grows a minimum spanning tree $T$ outward and keeps $T$ connected throughout. Each stage adds one edge and one vertex: the edge is a lightest edge joining a vertex of $T$ to a vertex outside $T$, and the vertex is the end of that edge that lies outside $T$.

```text
Algorithm 10.6.2 (Prim)
Input: G, a connected, weighted graph with n vertices (n a positive integer)

1. Pick a vertex v of G and let T be the graph with one vertex, v, and no edges.
2. Let V be the set of all vertices of G except v.
3. for i := 1 to n - 1
   3a. Find an edge e of G of least weight among the edges connecting a vertex of T
       to a vertex in V, and let w be the endpoint of e that is in V.
   3b. Add e and w to the edge and vertex sets of T, and delete w from V.
   next i
Output: T (a minimum spanning tree for G)
```

**Example 10.6.3 (Action of Prim's Algorithm).** Prim's algorithm is applied to the graph of Figure 34, starting at Minneapolis.

| Iteration | Vertex added | Edge added | Weight |
|:-----|:-----|:-----|:-----|
| 0 | Minneapolis | none | none |
| 1 | Chicago | Minneapolis-Chicago | 571 |
| 2 | Milwaukee | Chicago-Milwaukee | 119 |
| 3 | St. Louis | Chicago-St. Louis | 422 |
| 4 | Louisville | St. Louis-Louisville | 390 |
| 5 | Cincinnati | Louisville-Cincinnati | 134 |
| 6 | Nashville | Louisville-Nashville | 243 |
| 7 | Detroit | Cincinnati-Detroit | 370 |

*Table 9. Action of Prim's algorithm starting at Minneapolis*

For example, at iteration 3 the vertices of $T$ are Minneapolis, Chicago, and Milwaukee, and the edges joining them to vertices outside $T$ are Minneapolis-Nashville (1,118), Chicago-St. Louis (422), Chicago-Louisville (433), and Milwaukee-Louisville (560). The lightest of these, Chicago-St. Louis, is chosen. The resulting tree is the same as the one produced by Kruskal's algorithm (Figure 36), but the edges are added in a different order. When several candidates have the same weight, a rule for choosing among them must be fixed to make the output unique.

For a connected input graph it is fairly easy to see that Prim's algorithm outputs a spanning tree, but it is less obvious that this spanning tree has minimum total weight. The following theorem settles the question.

**Theorem 10.6.3 (Correctness of Prim's Algorithm).** When a connected, weighted graph $G$ is input to Prim's algorithm, the output is a minimum spanning tree for $G$.

**Proof sketch.** The edge added at each step joins a vertex of $T$ to a new vertex outside $T$, so $T$ stays connected and grows without circuits. Because $G$ is connected, such an edge exists as long as some vertex remains outside $T$, and hence the output $T$ is a spanning tree. That $T$ is minimum is shown in the same way as in the proof of Theorem 10.6.2. Among the minimum spanning trees, let $T_1$ be one that contains as many as possible of the edges added by the algorithm, in the order in which they were added; suppose $T_1 \neq T$, and let $e$ be the first edge added by the algorithm that is not in $T_1$. Adding $e$ to $T_1$ produces a circuit, and that circuit contains another edge $e'$ joining a vertex of $T$, as it was when $e$ was added, to a vertex outside it. Because $e'$ joins the inside of $T$ at that moment to the outside, it is not one of the edges added earlier, whose endpoints both lie in $T$. The algorithm chose $e$ as the lightest such edge, so $w(e) \leq w(e')$. The graph obtained from $T_1$ by deleting $e'$ and adding $e$ is a spanning tree whose total weight has not increased, so it is a minimum spanning tree, and it contains one more of the edges added by the algorithm than $T_1$ does, which contradicts the choice of $T_1$. Hence $T = T_1$. ∎

![Figure 37. A graph G and its two minimum spanning trees](../../images/Ch10_MST-Example.png)

*Figure 37. A graph G and its two minimum spanning trees*

**Example 10.6.4 (Finding All Minimum Spanning Trees).** The task is to find all minimum spanning trees for the graph $G$ on the left of Figure 37, using Kruskal's algorithm and Prim's algorithm starting at vertex $a$, and to record the order in which edges are added.

- Kruskal's algorithm: after adding $\lbrace d, f\rbrace$ (1) and $\lbrace a, c\rbrace$ (2), it meets the edges $\lbrace a, b\rbrace$ and $\lbrace b, c\rbrace$ of weight 3. Whichever is added first, the other would form a circuit through $a, b, c$ and is rejected. Then $\lbrace c, d\rbrace$ (4) and $\lbrace d, e\rbrace$ (5) are added, giving five edges, and the algorithm stops. If $\lbrace a, b\rbrace$ is chosen, for example, the edges are added in the order $\lbrace d, f\rbrace, \lbrace a, c\rbrace, \lbrace a, b\rbrace, \lbrace c, d\rbrace, \lbrace d, e\rbrace$.
- Prim's algorithm (starting at $`a`$): the lightest edge at $a$, $\lbrace a, c\rbrace$ (2), is added. Among the next candidates, $\lbrace a, b\rbrace$ and $\lbrace b, c\rbrace$ of weight 3 are lightest, so one of them is added. Then $\lbrace c, d\rbrace$ (4), $\lbrace d, f\rbrace$ (1), and $\lbrace d, e\rbrace$ (5) are added in turn. If $\lbrace a, b\rbrace$ is chosen, for example, the order is $\lbrace a, c\rbrace, \lbrace a, b\rbrace, \lbrace c, d\rbrace, \lbrace d, f\rbrace, \lbrace d, e\rbrace$.

Hence there are two minimum spanning trees, (a) and (b) in Figure 37, each with total weight $1 + 2 + 3 + 4 + 5 = 15$.

### 6.5 Dijkstra's Shortest Path Algorithm

Kruskal's and Prim's algorithms produce spanning trees of least total weight, but such a tree need not contain the shortest connection between two given vertices. With all the routes of Figure 34 available, for example, there is a direct flight of 1,118 km from Nashville to Minneapolis. With only the minimum spanning tree of Figure 36, however, the trip must go through Louisville, St. Louis, and Chicago, flying $243 + 390 + 422 + 571 = 1{,}626$ km and changing planes three times.

In 1959 the computer science pioneer Edsger Dijkstra devised an algorithm that finds a shortest path from a starting vertex to an ending vertex in a weighted graph whose weights are all positive. Like Prim's algorithm, it grows a tree $T$ outward from the starting vertex $a$, one vertex and one edge at a time. Its rule for choosing the next vertex is different, however, and guarantees that when a vertex $v$ joins $T$, the length of a shortest path from $a$ to $v$ is already known.

At the start every vertex $u$ of $G$ receives a **label** $L(u)$, which holds the best value found so far for the length of a shortest path from $a$ to $u$. The shortest path from $a$ to $a$ has length 0, so $L(a) = 0$. Since nothing is yet known about shortest paths to other vertices, every vertex $u$ other than $a$ gets the label $\infty$, a number larger than the total weight of all the edges of $G$.

Because $T$ grows outward from $a$, at each stage the only candidates to join $T$ are vertices adjacent to some vertex of $T$. So at each stage $G$ is divided into three parts: the tree $T$ being built, the **fringe**, which is the set of vertices that are adjacent to a vertex of $T$ but not in $T$, and the remaining vertices. The vertices in the fringe are the candidates to be added next, and the algorithm picks the one whose path from $a$ through $T$ is shortest.

The key observation is that after a vertex $v$ is added to $T$, the only fringe vertices to which a shorter path from $a$ may appear are those adjacent to $v$. So after $v$ is added, for each fringe vertex $u$ adjacent to $v$, the current $L(u)$ is compared with $L(v) + w(v, u)$, where $w(v, u)$ is the weight of the edge joining $v$ and $u$. If $L(v) + w(v, u) < L(u)$, then $L(u)$ is changed to $L(v) + w(v, u)$.

```text
Algorithm 10.6.3 (Dijkstra)
Input: G (a connected simple graph with a positive weight for every edge), ∞ (a number
       greater than the sum of the weights of all edges), w(u, v) (the weight of
       the edge {u, v}), a (the starting vertex), z (the ending vertex)

1. Initialize T to be the graph with vertex a and no edges.
   V(T) is the vertex set of T and E(T) is the edge set of T.
2. Let L(a) := 0, and let L(u) := ∞ for every vertex u of G other than a.
3. Let v := a and F := {a}.
4. while (z ∉ V(T))
   4a. F := (F - {v}) ∪ {vertices that are adjacent to v and not in V(T)}
   4b. For each vertex u that is adjacent to v and not in V(T),
           if L(v) + w(v, u) < L(u) then
               L(u) := L(v) + w(v, u)
               D(u) := v
   4c. Find a vertex x in F with the smallest label.
       Add x to V(T), and add the edge {D(x), x} to E(T).
       v := x
   end while
Output: L(z) (the length of a shortest path from a to z)
```

In Step 3, $v$ denotes the vertex most recently added to $T$, and $F$ is the fringe. Step 4a removes $v$ from the fringe and adds to the fringe the vertices adjacent to $v$ that are not in $T$. Whenever a label decreases in Step 4b, $D(u)$ records the vertex of $T$ that gave rise to the smaller value, and Step 4c adds to $T$ the fringe vertex $x$ with the smallest label together with the edge $\lbrace D(x), x\rbrace$. When the algorithm ends, the unique path in $T$ from $a$ to $z$ is a shortest path in $G$ from $a$ to $z$.

![Figure 38. A weighted graph for Dijkstra's algorithm](../../images/Ch10_Dijkstra-Graph.png)

*Figure 38. A weighted graph for Dijkstra's algorithm*

**Example 10.6.5 (Action of Dijkstra's Algorithm).** Dijkstra's algorithm is run on the graph of Figure 38 with starting vertex $a$ and ending vertex $z$.

1. Going into the loop: $V(T) = \lbrace a\rbrace$, $E(T) = \emptyset$, $F = \lbrace a\rbrace$. During the iteration, $F = \lbrace b, c\rbrace$, $L(b) = 0 + 3 = 3$, and $L(c) = 0 + 4 = 4$. Since $L(b) < L(c)$, $b$ is added to $V(T)$, and since $D(b) = a$, $\lbrace a, b\rbrace$ is added to $E(T)$.
2. $V(T) = \lbrace a, b\rbrace$. The neighbors $d, e$ of $b$ enter the fringe, so $F = \lbrace c, d, e\rbrace$, with $L(d) = 3 + 6 = 9$ and $L(e) = 3 + 5 = 8$. $L(c) = 4$ is the smallest, so $c$ is added, and since $D(c) = a$, $\lbrace a, c\rbrace$ is added.
3. $V(T) = \lbrace a, b, c\rbrace$. $F = \lbrace d, e\rbrace$, and $L(e)$ becomes 5 with $D(e) = c$, because $ace$, of length $4 + 1 = 5$, is shorter than $abe$, of length 8. Since $L(e) = 5 < L(d) = 9$, $e$ is added, together with $\lbrace c, e\rbrace$.
4. $V(T) = \lbrace a, b, c, e\rbrace$. The neighbor $z$ of $e$ enters, so $F = \lbrace d, z\rbrace$. $L(d)$ becomes 7 with $D(d) = e$, because $aced$, of length $5 + 2 = 7$, is shorter than $abd$, of length 9; also $L(z) = 5 + 12 = 17$ with $D(z) = e$. Since $L(d) < L(z)$, $d$ is added, together with $\lbrace e, d\rbrace$.
5. $V(T) = \lbrace a, b, c, e, d\rbrace$. $F = \lbrace z\rbrace$, and $L(z)$ becomes 14 with $D(z) = d$, because $acedz$, of length $7 + 7 = 14$, is shorter than $acez$, of length 17. Since $z$ is the only vertex in the fringe, $z$ is added, together with $\lbrace d, z\rbrace$.

Now $z \in V(T)$, so the algorithm terminates, and the shortest path from $a$ to $z$ has length $L(z) = 14$.

The shortest path itself is obtained by following $D$ backward. The values at the times the vertices are added are $D(b) = a$, $D(c) = a$, $D(e) = c$, $D(d) = e$, and $D(z) = d$. Since $D(z) = d$, $D(d) = e$, $D(e) = c$, and $D(c) = a$, the shortest path is $acedz$, of length $4 + 1 + 2 + 7 = 14$.

Dijkstra's algorithm adds vertices one after another until $z$ has been added. The next theorem proves that at that point the label $L(z)$ equals the length of a shortest path from $a$ to $z$.

**Theorem 10.6.4 (Correctness of Dijkstra's Algorithm).** When a connected, simple graph with a positive weight for every edge is input to Dijkstra's algorithm with starting vertex $a$ and ending vertex $z$, the output is the length of a shortest path from $a$ to $z$.

**Proof sketch.** Mathematical induction on the number of iterations of the while loop shows that after any number of iterations $T$ is a tree and, for every vertex $v$ in $T$, the label $L(v)$ is the length of a shortest path from $a$ to $v$. At the start the only vertex of $T$ is $a$ and $L(a) = 0$, so the statement holds. Each iteration adds one new vertex and one edge joining it to $T$, so $T$ remains a tree. Suppose that in some iteration the vertex $v$ and the edge $\lbrace x, v\rbrace$ are added to $T$, where $x = D(v)$. The value $L(v) = L(x) + w(x, v)$ is the length of a walk made of a shortest path from $a$ to $x$ followed by the edge $\lbrace x, v\rbrace$, so it cannot be less than the length of a shortest path. Conversely, a shortest path from $a$ to $v$ passes through a first edge $\lbrace s, t\rbrace$ that leaves $T$, with $s$ in $T$ and $t$ outside $T$. Because the weights are positive, the part of this path after $t$ has length at least 0, and by the inductive hypothesis the part from $a$ to $s$ has length at least $L(s)$, so the whole path has length at least $L(s) + w(s, t)$. Step 4b, executed with $v = s$, compared the label of $t$ with $L(s) + w(s, t)$, and labels never increase, so $L(t) \leq L(s) + w(s, t)$. Moreover, $t$ is in the fringe, and the algorithm chose $v$ as a vertex of the fringe with the smallest label, so $L(v) \leq L(t) \leq L(s) + w(s, t)$. Hence $L(v)$ equals the length of a shortest path. The algorithm stops as soon as $z$ enters $T$, so $L(z)$ is the length of a shortest path from $a$ to $z$. ∎

> **Caution:** The correctness of Dijkstra's algorithm depends on the weights being positive: the proof uses the fact that the part of the shortest path after $t$ has length at least 0.

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| Every path is a trail. | **T.** A path is defined as a trail with no repeated vertex. |
| An Euler circuit is also a Hamiltonian circuit. | **F.** An Euler circuit may pass through a vertex more than once. The circuit in Figure 7 passes through $v_2$ twice. |
| The adjacency matrix of an undirected graph is always symmetric. | **T.** The number of edges joining $v_i$ and $v_j$ equals the number joining $v_j$ and $v_i$. |
| Two graphs with the same numbers of vertices and edges and the same vertex degrees are isomorphic. | **F.** A graph whose six vertices form one circuit and a graph consisting of two triangles share all these values, but only the first is connected. |
| A binary tree of height 5 has at most 32 leaves. | **T.** By Theorem 10.5.2, $t \leq 2^5 = 32$. |
| When Dijkstra's algorithm ends, the label of every vertex of $T$ is its shortest distance from $a$. | **T.** This is the property proved by induction in the proof of Theorem 10.6.4. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Walks, trails, paths | A walk is an alternating sequence of vertices and edges, a trail is a walk without a repeated edge, and a path is a trail without a repeated vertex. |
| Circuits and simple circuits | A circuit is a closed walk with at least one edge and no repeated edge, and a simple circuit is a circuit with no repeated vertex other than the first and last. |
| Connected graphs and components | A graph is connected if there is a walk between every two vertices, and a connected component is a connected subgraph that cannot be enlarged. |
| Handshake theorem | The total degree is twice the number of edges, so the number of vertices of odd degree is even. |
| Euler circuit | Exists if, and only if, the graph is connected and every vertex has positive even degree (Theorem 10.1.4). |
| Euler trail | An Euler trail from $v$ to $w$ exists if, and only if, the graph is connected, only $v$ and $w$ have odd degree, and all other degrees are positive and even. |
| Hamiltonian circuit | A simple circuit containing every vertex; no simple criterion is known, but it cannot exist without a subgraph as in Proposition 10.1.6. |
| Traveling salesman problem | The problem of finding a Hamiltonian circuit of minimum total distance; $K_n$ has $(n-1)!/2$ Hamiltonian circuits, so checking them all is impractical. |
| Adjacency matrix | $a_{ij}$ is the number of arrows from $v_i$ to $v_j$ (directed) or of edges joining $v_i$ and $v_j$ (undirected), and the adjacency matrix of an undirected graph is symmetric. |
| Adjacency matrix and components | Numbering the vertices of each component consecutively makes the adjacency matrix block diagonal, with the components' adjacency matrices on the diagonal. |
| Matrix multiplication | $`(\mathbf{A}\mathbf{B})_{ij} = \sum_{r} a_{ir} b_{rj}`$; it is associative but not commutative. |
| Counting walks | The $(i, j)$ entry of $\mathbf{A}^n$ is the number of walks of length $n$ from $v_i$ to $v_j$ (Theorem 10.2.2). |
| Graph isomorphism | Two graphs are isomorphic if there is a pair of one-to-one correspondences of vertices and edges that preserves the edge-endpoint functions, and graph isomorphism is an equivalence relation. |
| Isomorphic invariants | Numbers of vertices and edges, degrees, circuits, connectedness, Euler and Hamiltonian circuits, and so on; they are used to show that two graphs are not isomorphic. |
| Trees and forests | A tree is a connected, circuit-free graph, and a forest is a circuit-free graph that is not connected. |
| Leaves and internal vertices | In a tree with at least two vertices, vertices of degree 1 are leaves and vertices of degree greater than 1 are internal vertices, and there are at least two leaves. |
| Number of edges of a tree | A tree with $n$ vertices has $n - 1$ edges, and a connected graph with $n$ vertices and $n - 1$ edges is a tree. A graph with $n$ vertices and $m \geq n$ edges has a circuit (Corollary 10.4.5). |
| Rooted tree | A tree with a chosen root; the level is the number of edges on the path to the root and the height is the maximum level, and parent, child, sibling, ancestor, and descendant are defined by the unique path to the root. |
| Binary tree | A rooted tree in which every parent has at most one left child and at most one right child; in a full binary tree every parent has exactly two children. |
| Vertices of a full binary tree | With $k$ internal vertices there are $2k + 1$ vertices and $k + 1$ leaves (Theorem 10.5.1). |
| Height of a binary tree | A binary tree of height $h$ with $t$ leaves satisfies $t \leq 2^h$, that is, $\log_2 t \leq h$ (Theorem 10.5.2). |
| Binary search tree | All keys in the left subtree of a vertex are less than its key and all keys in its right subtree are greater, and a new key is inserted by comparing downward from the root. |
| Spanning tree | A subgraph that is a tree containing every vertex; every connected graph has one, and all spanning trees of a graph have the same number of edges. |
| Kruskal's algorithm | Chooses $n - 1$ edges by adding edges in order of increasing weight, skipping any edge that would create a circuit. |
| Prim's algorithm | Starts from one vertex and repeatedly adds the lightest edge joining the tree to the outside, together with its endpoint. |
| Dijkstra's algorithm | Adds the fringe vertex with the smallest label to the tree and updates its neighbors' labels to $L(v) + w(v, u)$, finding shortest path lengths in a graph with positive weights. |

---

<br>

## Self-Check Questions

1. **Classifying walks:** In the graph of Figure 3, which of trail, path, circuit, and simple circuit describe (a) $v_1 e_1 v_2 e_2 v_1$, (b) $v_3 e_4 v_3$, and (c) $v_2 e_3 v_3 e_7 v_6 e_8 v_2 e_3 v_3$?

   <details>
   <summary>Answer</summary>

   (a) $e_1$ and $e_2$ are distinct parallel edges, so there is no repeated edge, and no vertex is repeated except the first and last $v_1$, so it is a simple circuit of length 2. Hence it is a circuit, a closed walk, and also a trail, but not a path, because it starts and ends at the same vertex. (b) It is a closed walk of length 1 consisting of one loop; it has an edge, no repeated edge, and no repeated vertex other than the first and last, so it is a simple circuit. Hence it is a circuit and a trail, but not a path, because its first and last vertices are the same. (c) It traverses $e_3$ twice, so it is not a trail; it is just a walk from $v_2$ to $v_3$.

   </details>

2. **Euler circuits and Euler trails:** Decide whether the complete graphs $K_4$ and $K_5$ have Euler circuits, and if not, whether they have Euler trails.

   <details>
   <summary>Answer</summary>

   Each vertex of $K_n$ is joined to the other $n - 1$ vertices, so it has degree $n - 1$. $K_5$ is connected and every vertex has degree 4, which is positive and even, so by Theorem 10.1.4 it has an Euler circuit. In $K_4$ every vertex has degree 3, which is odd, so it has no Euler circuit. An Euler trail requires exactly two vertices of odd degree (Corollary 10.1.5), but $K_4$ has four, so it has no Euler trail either.

   </details>

3. **A variation of Königsberg:** Between which two land masses should one more bridge be built in the Königsberg graph (Figure 2) so that a walk crossing every bridge exactly once becomes possible (the start and end may differ)? Where does the walk then start and end?

   <details>
   <summary>Answer</summary>

   The current degrees are 3 for $A$, 5 for $B$, 3 for $C$, and 3 for $D$, all odd. A new bridge raises the degrees of its two endpoints by 1, so turning two odd-degree vertices into even ones leaves exactly two odd-degree vertices. For example, a bridge between $C$ and $D$ gives degrees $A$ 3, $B$ 5, $C$ 4, $D$ 4, and the graph is connected, so by Corollary 10.1.5 there is an Euler trail between $A$ and $B$. The walk starts at one of $A$ and $B$ and ends at the other. In general any two of the four land masses may be joined, and the two ends of the walk are the other two land masses, those not touched by the new bridge.

   </details>

4. **Adjacency matrices and walks:** In the graph of Figure 19, use $\mathbf{A}^2$ to find the number of walks of length 2 from $v_1$ to $v_3$, and list them.

   <details>
   <summary>Answer</summary>

   The entry of $\mathbf{A}^2$ in row 1, column 3 is the scalar product of row 1 of $\mathbf{A}$, $(0, 1, 0)$, and column 3, $(0, 2, 0)$: $0 \cdot 0 + 1 \cdot 2 + 0 \cdot 0 = 2$. The second vertex must be $v_2$; combining the one edge $e_1$ from $v_1$ to $v_2$ with the two edges $e_3, e_4$ from $v_2$ to $v_3$ gives the two walks $v_1 e_1 v_2 e_3 v_3$ and $v_1 e_1 v_2 e_4 v_3$.

   </details>

5. **Isomorphic invariants:** The graph $G$ whose six vertices form one simple circuit and the graph $G'$ consisting of two separate triangles have the same numbers of vertices and edges and the same vertex degrees. Use two isomorphic invariants to show that they are not isomorphic.

   <details>
   <summary>Answer</summary>

   Both graphs have six vertices and six edges, and every vertex has degree 2. However, $G$ is connected and $G'$ is not, so by invariant 8 of Theorem 10.3.2 (is connected) they are not isomorphic. Also, $G'$ has a simple circuit of length 3, while the only simple circuit of $G$ has length 6, so invariant 6 distinguishes them as well.

   </details>

6. **Vertices and edges of trees:** (a) Is there a tree with six vertices and total degree 14? (b) Does a connected graph with nine vertices and twelve edges have a circuit? (c) Can a graph with eight vertices and six edges be connected?

   <details>
   <summary>Answer</summary>

   (a) No. A tree with six vertices has five edges, so by the handshake theorem its total degree must be $2 \times 5 = 10$. (b) Yes. The number of edges, 12, is at least the number of vertices, 9, so by Corollary 10.4.5 there is a circuit. (c) No. A connected graph has a spanning tree, which has $8 - 1 = 7$ edges, so a connected graph with eight vertices must have at least seven edges.

   </details>

7. **Counting relations for binary trees:** (a) How many internal vertices and leaves does a full binary tree with nine vertices have? (b) At least how large is the height of a binary tree with 40 leaves?

   <details>
   <summary>Answer</summary>

   (a) With $k$ internal vertices there are $2k + 1$ vertices, so $2k + 1 = 9$ gives $k = 4$, and there are $k + 1 = 5$ leaves. (b) By Theorem 10.5.2, $h \geq \log_2 40 \approx 5.32$, and the height is an integer, so it is at least 6. Indeed, a binary tree of height 5 has at most $2^5 = 32$ leaves, so it cannot have 40.

   </details>

8. **Binary search trees:** Build a binary search tree by inserting the keys 50, 30, 70, 20, 40, 60, 80, 35 in that order. What is its height, and with which keys is 35 compared when it is searched for?

   <details>
   <summary>Answer</summary>

   50 is the root, 30 is the left child of 50, and 70 is the right child of 50. 20 is the left child of 30, 40 the right child of 30, 60 the left child of 70, and 80 the right child of 70. Since $35 < 50$, $35 > 30$, and $35 < 40$, 35 becomes the left child of 40. The deepest vertex, 35, has level 3, so the height is 3. Searching for 35 compares it with 50, 30, 40, and 35 in turn.

   </details>

9. **Kruskal's algorithm:** Apply Kruskal's algorithm to the graph of Figure 38 to find a minimum spanning tree and its total weight.

   <details>
   <summary>Answer</summary>

   In order of weight, $\lbrace c, e\rbrace$ (1), $\lbrace d, e\rbrace$ (2), $\lbrace a, b\rbrace$ (3), and $\lbrace a, c\rbrace$ (4) create no circuit and are added. $\lbrace b, e\rbrace$ (5) would form the circuit $b, a, c, e$ and $\lbrace b, d\rbrace$ (6) the circuit $b, a, c, e, d$, so both are rejected. Adding $\lbrace d, z\rbrace$ (7) gives five edges for six vertices, and the algorithm stops. The total weight is $1 + 2 + 3 + 4 + 7 = 17$. In this graph the tree has the same edges as the tree of Dijkstra's algorithm starting at $a$.

   </details>

10. **Dijkstra's algorithm:** Use Dijkstra's algorithm to find a shortest path from $a$ to $f$ in the graph $G$ of Figure 37, and its length.

    <details>
    <summary>Answer</summary>

    Initially $L(a) = 0$. The neighbors of $a$ get $L(b) = 3$ and $L(c) = 2$, so $c$ is added ($`D(c) = a`$). Updating the neighbors of $c$ leaves $L(b) = \min(3, 2 + 3) = 3$ unchanged and gives $L(d) = 6$ and $L(e) = 8$. The smallest, $b$ (3), is added, but its neighbors $a, c$ are already in $T$. Next $d$ (6) is added, giving $L(f) = 6 + 1 = 7$ and leaving $L(e) = \min(8, 6 + 5) = 8$ unchanged. In the fringe $\lbrace e, f\rbrace$, $L(f) = 7$ is smallest, so $f$ is added and the algorithm ends. Following $D$ backward gives the shortest path $acdf$, of length $2 + 4 + 1 = 7$.

    </details>
