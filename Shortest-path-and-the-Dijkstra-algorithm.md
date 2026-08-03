# Shortest path and the Dijkstra algorithm

[[images/Dijkstra_Animation.gif]]

The shortest path being sought is not necessarily the one that minimises *distance*. It may
minimise travel time, travel cost, or any other metric — more generally, it minimises the
[[impedance|Travel impedance]] of the links traversed. Finding it is a core problem of
[graph theory](https://en.wikipedia.org/wiki/Graph_theory).

[Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) determines the minimum
impedance of routes through a [network/graph](https://en.wikipedia.org/wiki/Graph_(abstract_data_type))
of [nodes](https://en.wikipedia.org/wiki/Vertex_(graph_theory)) and
[links](https://en.wikipedia.org/wiki/Glossary_of_graph_theory_terms#edge) with a given
link impedance, for each combination of given origins and destinations.

## How it works

Dijkstra grows a set of nodes whose minimum impedance from the origin is already known:

1. Assign the origin an impedance of 0 and every other node $\infty$. Mark all nodes unvisited.
2. Take the unvisited node with the lowest known impedance — call it the current node.
3. For each of its outgoing links, compute the impedance of reaching the neighbour through the
   current node. If that is lower than the neighbour's recorded impedance, replace it and record
   the current node as the neighbour's predecessor.
4. Mark the current node visited; it will not be revisited.
5. Repeat from step 2 until the destination is visited, or until every reachable node has been.

The path itself is recovered by walking the predecessor chain back from the destination.

The key property — and the reason step 4 is safe — is that once the lowest-impedance unvisited node
is selected, no cheaper route to it can still be found, because every remaining route must pass
through a node that is already more expensive. **This requires non-negative link impedances.** A
negative impedance (a link that pays you to use it) breaks the argument and requires a different
algorithm, such as Bellman-Ford.

## Variants used in accessibility work

| Variant | Question | Result |
|---|---|---|
| One-to-one | Route from A to B | Path and its impedance |
| One-to-all | What can be reached from A? | Impedance to every node — the basis for [[Isochrones and catchment areas]] |
| Many-to-many | Impedance between all origins and all destinations | [[Origin Destination matrix (trip table)]] |
| Cut-off | What is reachable within a limit? | One-to-all, stopped once impedance exceeds $\bar{d}$ — dramatically cheaper |

Because one-to-all is barely more expensive than one-to-one, matrices are computed as one Dijkstra
run *per origin*, not per origin-destination pair. This is why adding destinations to a study is
cheap and adding origins is not.

Two further accelerations matter at national and continental scale:

- **Cut-off**, as above. Most accessibility indicators do not need impedances beyond a threshold,
  and stopping early prunes the vast majority of the search.
- **Network reduction**, which removes nodes that cannot affect any route — see
  [[Network optimisation algorithm]].

Public transport does not fit this framework directly, because impedance depends on departure time;
see [[Public transport routing]].

## Implementation

The GeoDMS provides [network functions](https://github.com/ObjectVision/GeoDMS/wiki/Network-functions)
to build a network topology and
[impedance functions](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-general-%28formerly-known-as-Dijkstra%29)
to compute impedances per origin point or as a full matrix. Considerable attention has gone into
making these calculations fast and memory-efficient, which is what allows impedances to be computed
in very large networks within reasonable time.

## Related

- [[Building a routable network]] — what the algorithm needs as input
- [[Network optimisation algorithm]]
- [[Origin Destination matrix (trip table)]]
