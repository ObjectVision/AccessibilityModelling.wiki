# Overview

- make sure links are not doubled (i.e., with a return trip), and reverse the start and end nodes if necessary.
- transform link set from arcs to segments (i.e. links with only two nodes).
- remove dead ends in the network (if a node has only one link)
- remove nodes from a junction-free section and aggregate relevant data field (original link length and impedance)
- repeat removing dead-end and junction-free sections until no more nodes are removed.

# Glossary
- OD-connection-road =  the link from/to an origin/destination point. Result of a connect-operator.
- NodeSet = set of a nodes in the network. This is unchanged from the beginning to the end of the script
- LinkSet = set of links between nodes in the network. This is repeatedly created in each iteration
- JunctionFreeSection = a set of links that are together a link without junctions. 

# Assumptions
1. A node can be deleted if the number of connecting links == 2, while it is not an OD-connection-link

# Detailed description

![image](https://github.com/ObjectVision/AccessibilityModelling/assets/48675272/8482999e-52e6-491a-b628-12167fec5766)

_In this image, nodes 1 to 6 are regular nodes in the network. Node 7 is an OD-point. Links a to e are regular links, and f is an OD-link._

## Prep
We use iterations, where in Iter0, we start with the _LinkSet_src_ from the _CreateInitialLinkSet_. In later iterations, we start with the _IntermediateLinkSet_ from the previous iteration.

The unique locations are constant over the iterations. However, the _LinkSet_ is not constant over iterations, so we need a new Link_rel in the location set. In the NodeSet, which is the same domain as the _NodeSet_src_ and thus constant over the iterations, we define the nodes that can be deleted. 

## Identify JunctionFreeSections
The first step is to identify the nodes that can be deleted because they are not junctions and not part of an OD-connection-link (assumption 1). That would be Node 5. 
Then, we use the _NodeSet/WillBeDeleted_ to identify which links in the _LinkSet_ are part of the _JunctionFreeSection_. 
- IsPartOfJunctionFreeSection is defined as the F1 **OR** the F2 WillBeDeleted. 
- IsInsideJunctionFreeSection is defined as the F1 **AND** the F2 WillBeDeleted.
- IsOnBorderOfJunctionFreeSection is defined as IsPartOfJunctionFreeSection **AND NOT** IsInsideJunctionFreeSection.
- IsFinalLink = UnchangedLink are those links that will not change.




