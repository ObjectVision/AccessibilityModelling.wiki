[[images/Accessibility_w400.png]]

[[Accessibility]] in spatial applications is the quality of how easy it is to reach (a) destination location(s). 

It is an important driving factor in [Land Use Modelling](https://github.com/ObjectVision/LandUseModelling/wiki) and also relevant for many other applications.

# structure of this wiki

- How to find the shortest path between an origin and destination
- Network optimisation algorithms
- What if you want to look at more than one origin and or destination
- How can we use these matrices to say something about accessibility (diving into Spatial Interaction Models)
- Overview of useful Accessibility indicators
- Applications

## Finding the shortest path using the Dijkstra Algorithm

The shortest path that has to be found does not necessarily need to be about minimising distance, but it could also be travel time, travel cost, or any metric you could think of. A more general way to think about this is to minimise the [impedance](https://github.com/ObjectVision/GeoDMS/wiki/Impedance) of a segment (e.g., a piece of road) in the network. The procedure for finding the shortest path is a large part of [graph theory](https://en.wikipedia.org/wiki/Graph_theory). 

The [dijkstra algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) determines the minimum impedance of the routes through a
[network/graph](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)) of [nodes](https://en.wikipedia.org/wiki/Vertex_(graph_theory)) and
[links](https://en.wikipedia.org/wiki/Glossary_of_graph_theory_terms#edge) with given link-impedance for each combination of given origins and
destinations.

[[images/Dijkstra_Animation.gif]]


---- explain in more detail how it works


## Network optimisation algorithm

- make sure links are not doubled (i.e. with a return trip), and if necessary reverse the start and end nodes.
- transform link set from arcs to segments (i.e. links with only two nodes).
- remove dead ends in the network (if a node has only one link)
- remove nodes from a junction-free section, and aggregate relevant data field (original link length and impedance)
- repeat removing dead-end and junction-free sections until no more nodes are removed.

[[See here for a detailed description of the algorithm|Network optimisation algorithm]]


## Creating Origin-Destination matrices

Finding the path with the lowest impedance from A to B is relatively easy with Dijkstra's algorithm. However, for many applications, it is very useful to calculate this for a large set of origins and/or destinations.


## Spatial interaction models
The following text is based on and citated from [De Vries, Nijkamp & Rietveld (2000)](https://econpapers.repec.org/scripts/redir.pf?u=https%3A%2F%2Fpapers.tinbergen.nl%2F00062.pdf;h=repec:tin:wpaper:20000062).

[[Spatial Interaction Models]]

## Overview of useful accessibility indicators
- travel time to reach x amount of people
- how many people can be reached within x minutes of travel
- average travel time to all populated cells within 120km Euclidean and within 4 hours
- potential accessibility to destination population with a distance decay function


## Applications
- EU networks
- Public transport modelling


An important distinction needs to be made between:
- impedances in a [Euclidean space ](https://en.wikipedia.org/wiki/Euclidean_space) (as the crow flies)
- impedances over a [network](https://en.wikipedia.org/wiki/Graph_theory)  

With the GeoDMS both types of impedances can be calculated, but usually, networks are used to calculate more realistic impedances. The GeoDMS contains [network functions](https://github.com/ObjectVision/GeoDMS/wiki/Network-functions) to build a network topology and use it in [impedance functions](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-general-%28formerly-known-as-Dijkstra%29) to calculate impedances per origin point or in an [origin/destination matrix (trip table)](wikibooks:Fundamentals_of_Transportation/Destination_Choice "wikilink").

Much attention has been given to making network calculations fast and efficient. This allows users to calculate impedances in large networks in a limited time.

# applications

- [[Accessibility]] measures are calculated and used as driving factors for Land Use Modelling
- [[Origin Destination matrix (trip table)]] for many applications
- In our projects in the [social domain](https://woonzorgwijzer.nl), distances from houses to services are calculated. These distances are important suitability factors for housing for persons with mobility issues.

# downloads
- [[PC4 travel time matrix for Nederland van Boven]] (in Dutch)