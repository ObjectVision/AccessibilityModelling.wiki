# Travel impedance

The [impedance](https://www.geodms.nl/docs/impedance-general.html) of an origin destination relation
is the cost of travelling it: time, distance, money, effort, or a weighted combination. It is the
quantity that routing minimises and that [[decay functions|Distance decay functions]] consume, so
almost every modelling choice in an accessibility study eventually shows up here.

Impedance can be defined for a single travel mode, or represent a combination of modes, such as a
walk to the station, a train, and a bicycle at the other end.

## Generalised cost

A single quantity impedance is rarely realistic. Travellers trade off time against money and against
comfort, which is normally expressed as a generalised cost:

$$d_{ij} = t_{ij} + \frac{c_{ij}}{VoT} + \sum_k \beta_k \cdot x_{ijk}$$

where $t_{ij}$ is travel time, $c_{ij}$ monetary cost, $VoT$ the value of time, and $x_{ijk}$
additional penalised attributes such as transfers, waiting time, elevation gain or perceived
unsafety. Weights are mode specific: a minute of waiting for a bus is typically valued at roughly
twice a minute in the vehicle.

Two consequences are worth stating explicitly.

- The unit matters for comparison. An indicator in minutes and the same indicator in generalised
  euros will rank locations differently wherever fares and speeds are not proportional.
- Penalties are policy assumptions. Choosing a transfer penalty of 5 rather than 10 minutes changes
  which public transport network looks better.

## Where impedance comes from

| Route type | How impedance is obtained |
|---|---|
| Euclidean | Straight line distance times an assumed speed, see [[Euclidean versus network distance]] |
| Road network | Sum of link impedances along the least cost path, see [[Shortest path and the Dijkstra algorithm]] |
| Public transport | Timetable based routing over a time expanded graph, see [[Public transport routing]] |
| Air, water | Network or great circle, with terminal handling times |

Per link impedance is normally derived from length and an assigned speed; see
[[Travel speeds per mode]].

## Time dependence

Impedance is not a constant. It varies with time of day through congestion, with day of week, with
season, and over the years as infrastructure is built. An indicator computed for the morning peak
and one computed for a Sunday afternoon are different indicators, not different estimates of the
same one. State which you used.

Illustrations:

- [How congestion in the Netherlands influences travel times during the day](http://www.youtube.com/watch?v=hq00p9yeJfg)
- [The effect of historical railroad construction on travel times in the Netherlands](http://www.youtube.com/watch?v=fVo5UtBOntw)
- Suriname's new infrastructure, and its effect on travel times to the interior

## Implementation

The GeoDMS calculates impedances with its
[impedance functions](https://www.geodms.nl/docs/impedance-functions.html), either per origin point
or as a full [[Origin Destination matrix (trip table)]]. Considerable effort has gone into making
these calculations fast, which is what makes nationwide and continental matrices feasible.
