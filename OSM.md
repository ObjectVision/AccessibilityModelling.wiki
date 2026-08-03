[[images/OSM_wegtypes_small.png]]

[OpenStreetMap](https://www.openstreetmap.org) is a worldwide project with the aim of collecting
freely available and editable geographic data, in particular roads, cycle paths and footpaths.

Well over 20 million kilometres of roads, cycle paths and footpaths have been mapped, by tracing
aerial imagery and by contributors surveying on the ground with GPS devices.

## Content

The primary entity in OSM is the road or path segment. Per segment, attributes are recorded such as
road type (`highway=*`), name, and whether it is one way. These segments are suitable for network
analysis. Alongside road segments, OSM also distinguishes railways, natural features and buildings.

## Availability

- OSM can be consulted online via [www.openstreetmap.org](https://www.openstreetmap.org) or
  [www.openstreetmap.nl](https://www.openstreetmap.nl).
- The data can be downloaded in various formats from several sites, including
  [download.geofabrik.de](https://download.geofabrik.de).

## Strengths and limitations

OSM is the default choice for accessibility modelling because it is global, free, and the only
widely available source that also covers cycling and walking networks. Two caveats apply.

- Completeness varies geographically. Urban Western Europe is close to exhaustive, while rural areas
  in some countries are not. Verify against a reference for the study area rather than assuming.
- Tagging is a convention, not a schema. Speed limits, access restrictions and surface types are
  inconsistently filled and occasionally implausible. Implausible values need correcting before they
  become travel times, see [[Travel speeds per mode]].

## Use

We use OSM for [[accessibility analyses|Home]].

An average travel speed per road type has been determined in collaboration with the
[Department of Spatial Economics at the VU Amsterdam](https://sbe.vu.nl/nl/index.aspx). Combined
with the length of the road segments, this yields travel distances and travel times from, for
example, dwellings to various types of facilities.

OSM is also the sole network source for the
[worldwide network model](https://github.com/ObjectVision/NetworkModel_World/wiki), which builds a
routable car network per continent for the entire planet.

## Examples

1. Using OSM and the [BAG](https://github.com/ObjectVision/BAG-Tools/wiki/BAG), a
   [[PC4 travel time matrix|Applications]] was produced for the VPRO multimedia project
   [Nederland van Boven](https://www.vpro.nl/programmas/nederland-van-boven.html).
2. Using OSM and the BAG, road distances were calculated from every building in the BAG to the
   nearest primary school. The results were made available to
   [EduGIS](http://kaart.edugis.nl/nederland.html?x=569146.5881414&y=6817038.3811563&z=13&layers=Gebouwen%0A%09:Afstanden:afstand%20tot%20basisschool%20over%20de%20weg;Achtergrondlagen%0A%09:Google:Google%20Luchtfoto%27s).

## Alternatives

- [[NWB]], for car networks in the Netherlands
- [[Network data sources]], full comparison
