[[images/Accessibility_w400.png]]

[[Accessibility]] in spatial applications is the quality of how easy it is to reach (a) destination location(s). 

It is an important driving factor in [Land Use Modelling](https://github.com/ObjectVision/LandUseModelling/wiki) and also relevant for many other applications.

## impedance

In accessibility analyses, [impedances](https://github.com/ObjectVision/GeoDMS/wiki/Impedance) are calculated between origin and destination locations. An impedance can e.g. be distance, travel time or travel cost.   

An important distinction needs to be made between:
- impedances in a [Euclidean space ](https://en.wikipedia.org/wiki/Euclidean_space) (as the crow flies)
- impedances over a [network](https://en.wikipedia.org/wiki/Graph_theory)  

With the GeoDMS both types of impedances can be calculated, but usually, networks are used to calculate more realistic impedances. The GeoDMS contains [network functions](https://github.com/ObjectVision/GeoDMS/wiki/Network-functions) to build a network topology and use it in [impedance functions](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-general-%28formerly-known-as-Dijkstra%29) to calculate impedances per origin point or in an [origin/destination matrix (trip table)](wikibooks:Fundamentals_of_Transportation/Destination_Choice "wikilink").

Much attention has been given to making network calculations fast and efficient. This allows users to calculate impedances in large networks in a limited time.

## applications

- [[Accessibility]] measures are calculated and used as driving factors for Land Use Modelling
- [[Origin Destination matrix (trip table)]] for many applications
- In our projects in the [social domain](https://woonzorgwijzer.nl), distances from houses to services are calculated. These distances are important suitability factors for housing for persons with mobility issues.

## downloads
- [[PC4 travel time matrix for Nederland van Boven]] (in Dutch)