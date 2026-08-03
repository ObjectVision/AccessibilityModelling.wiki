# GTFS

*(outline — to be written out)*

The **General Transit Feed Specification** is the de facto standard for publishing public transport
timetables. A GTFS feed is a set of related CSV files describing stops, routes, trips, stop times
and calendars, and it is the standard input for [[Public transport routing]].

## Planned contents

- **The core files** — `stops`, `routes`, `trips`, `stop_times`, `calendar` / `calendar_dates`,
  `transfers`, and how they relate
- **Static versus realtime** — GTFS and GTFS-RT, and why accessibility modelling uses the static feed
- **Choosing a service day** — the calendar problem: a feed covers many dates, an indicator covers
  one; how to pick a representative day
- **Merging feeds** — combining feeds from multiple operators, deduplicating stops and reconciling
  identifiers
- **Common quality problems** — missing shapes, stops without coordinates, trips outside the
  calendar period, inconsistent transfer definitions
- **Availability** — national and regional feed registries, including the Dutch feeds

## Related

- [[Public transport routing]] · [[Network data sources]]
