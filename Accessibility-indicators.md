# Accessibility indicators

There is no single "accessibility" number. There is a family of indicators, each answering a
different question and each making different demands on data. This page puts them side by side.

Notation used throughout: $i$ indexes origins, $j$ destinations, $d_{ij}$ is the
[[travel impedance|Travel impedance]] between them, $A_j$ the attraction (size) of destination $j$,
$P_i$ the population at origin $i$, and $f(\cdot)$ a
[[distance decay function|Distance decay functions]].

## Choosing an indicator

| If your question is… | Use | Section |
|---|---|---|
| How far is the nearest hospital? | Nearest-destination measure | [1](#1-nearest-destination-measures) |
| How many jobs can be reached within 45 minutes? | Cumulative opportunities | [2](#2-cumulative-opportunity-contour-measures) |
| How well-placed is this location overall? | Potential accessibility | [3](#3-potential-gravity-measures) |
| Is there enough supply for the demand nearby? | Competition-corrected | [4](#4-competition-corrected-measures) |
| Can *this person* reach work, school and shops in a day? | Person-based | [5](#5-person-based-measures) |
| What is the welfare effect of this new line? | Utility-based | [6](#6-utility-based-measures) |
| How central is this place in the network? | [[Network centrality]] | — |

A rule of thumb: use the **simplest** indicator that can distinguish the alternatives you are
evaluating. Complexity that does not change the ranking only costs credibility.

## 1. Nearest-destination measures

$$Acc_i = \min_j \; d_{ij}$$

Travel time or distance to the nearest destination of a given type, optionally to the *k*-th
nearest.

- **Reads as:** minutes to the nearest GP, metres to the nearest supermarket.
- **Strengths:** intuitive, no parameters to defend, works with a single destination type, easy to
  communicate to non-specialists.
- **Weaknesses:** ignores capacity and choice entirely. A village with one small school scores the
  same as a suburb with five large ones next door.
- **Typical use:** essential-services analysis, spatial equity monitoring, suitability factors for
  housing — for instance in the [social domain](https://woonzorgwijzer.nl), where distances from
  dwellings to services are inputs to housing suitability for people with mobility impairments.

## 2. Cumulative opportunity (contour) measures

$$Acc_i = \sum\limits_{j} A_j \cdot \mathbb{1}[d_{ij} \le \bar{d}]$$

The number of opportunities reachable within a threshold $\bar{d}$ — the "isochrone count".

- **Reads as:** jobs within 45 minutes by car, residents within 30 minutes by public transport.
- **Strengths:** transparent, no decay parameter to estimate, directly comparable across regions
  and modes, and the most policy-legible of all the indicators.
- **Weaknesses:** the threshold is a cliff edge — a job at 44 minutes counts fully and one at 46
  counts not at all. Results can be sensitive to the threshold, so report at least two.
- **Typical use:** national accessibility monitors; the inverse form ("travel time needed to reach
  *X* people or jobs") is often easier to map.

Related variants used in practice:

- travel time required to reach a fixed number of people or jobs
- average travel time to all populated cells within a fixed radius, or within a time budget
- travel time to the nearest settlement of a given rank in a settlement hierarchy — useful where no
  administrative zoning is available, and used in Object Vision's global network model

## 3. Potential (gravity) measures

$$Acc_i = \sum\limits_{j} A_j \cdot f(d_{ij})$$

Every destination contributes, weighted by a decreasing function of impedance. This is the
attraction-potential formulation described in [[Accessibility]].

- **Reads as:** a dimensionless index, meaningful in comparison rather than in absolute terms.
- **Strengths:** no arbitrary cut-off, behaviourally better founded, smooth response to network
  changes — which makes it well suited to scenario comparison and to
  [land-use models](https://github.com/ObjectVision/LandUseModelling/wiki) that iterate.
- **Weaknesses:** requires a decay function and its parameters, which must be estimated or borrowed
  and then defended; the resulting values are hard to explain to a non-technical audience.
- **Typical use:** attractiveness factors in land-use allocation, potential accessibility to jobs.

The choice of $f$ is consequential; see [[Distance decay functions]]. The underlying theory,
including the doubly-constrained forms, is in [[Spatial Interaction Models]].

## 4. Competition-corrected measures

Potential measures count supply but ignore that others compete for it. Competition-corrected
measures divide each destination's attraction by the demand pressing on it:

$$Acc_i = \sum\limits_{j} \frac{A_j \cdot f(d_{ij})}{D_j}, \qquad D_j = \sum\limits_{k} P_k \cdot f(d_{kj})$$

- **Shen (1998)** and the **two-step floating catchment area (2SFCA)** method (Luo & Wang, 2003)
  are the standard formulations; 2SFCA with a step function is the special case where $f$ is a
  cut-off.
- **Reads as:** effective supply per capita — GP places per 1,000 residents, adjusted for travel.
- **Strengths:** the right family whenever capacity is genuinely limited: healthcare, childcare,
  school places, sports facilities.
- **Weaknesses:** needs capacity data per destination, not just location; doubles the number of
  routing runs; sensitive to the same decay parameters as the potential measure.

## 5. Person-based measures

Derived from Hägerstrand's space-time geography: given an individual's fixed commitments (be at
work 09:00–17:00) and available modes, which destinations fall inside their **space-time prism**?

- **Strengths:** the only family that properly handles the temporal and individual components of
  [[accessibility|Accessibility]] — opening hours, time budgets, car availability.
- **Weaknesses:** requires individual or synthetic-population data and activity schedules; results
  are hard to map, because accessibility is a property of a person rather than of a place.
- **Typical use:** transport equity and social exclusion research.

## 6. Utility-based measures

The expected maximum utility of the available choice set, usually the **logsum** of a discrete
choice model:

$$Acc_i = \frac{1}{\mu} \ln \sum\limits_{j} e^{\mu V_{ij}}$$

- **Strengths:** grounded in economic theory, directly convertible into welfare effects and
  therefore into cost-benefit analysis.
- **Weaknesses:** needs an estimated choice model; the scale is not interpretable on its own, only
  differences are.
- **Typical use:** appraisal of infrastructure investments.

## Reporting an indicator honestly

Whichever family you choose, state alongside the result:

1. the **destination type and attraction measure** ($A_j$ = jobs? floor space? capacity?)
2. the **mode** and whether it is multimodal
3. the **time of day and day of week** used for impedance
4. the **threshold or decay parameters**, and a sensitivity check on them
5. the **spatial unit** and how origins were connected to the network
   ([[Zoning and spatial units]])

Two studies of the same region that differ on any of these are not comparable, however similar
their maps look.

## Related

- [[Distance decay functions]] · [[Spatial Interaction Models]] · [[Network centrality]]
- [[Applications]] — indicators as actually published
