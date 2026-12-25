# ServiceZone: purpose and usage

A `ServiceZone` is the site a piece of data is about: the stretch of sidewalk whose pedestrians are counted, the
catchment whose rainfall is measured or the square whose noise is monitored. Each observation series about that site
points to its zone with `refServiceZone`, whatever device, technology or company produces it. That is how the data of a
site is found with one exact query, and how it goes on when the devices change.

It is not what a device sees or the place where it is installed. That second question belongs to its companion in the
same subject, [`ServicePoint`](../../ServicePoint/resources/USAGE.md). What the two give together, the six rules and the
table of cases are in the [overview](OVERVIEW.md), and what to write in each case, in the [examples](EXAMPLES.md).

## 1. Attributes and status

The following table gives the attributes of a zone. Any platform can add others, because NGSI-LD allows it; what belongs
to one service only, such as the official capacity of a square, is left out on purpose. A zone does not belong to a
service: which ones use it follows from the series.

| Attribute | Use |
|---|---|
| `id` | Mandatory. Computed from the geometry (section 2) |
| `location` | Mandatory. A polygon or, if a single piece of data is about a site with separate parts, a multipolygon. It never changes |
| `status` | Mandatory: `planned`, `active` or `inactive` |
| `name` | Optional |
| `levelIndex` | Optional, an integer: the floor. It never changes ([overview, section 4](OVERVIEW.md#4-floor-and-access)) |
| `openingHoursSpecification`, `accessRequirement`, `accessInstruction` | Optional: how to reach the site ([overview, section 4](OVERVIEW.md#4-floor-and-access)) |

It also carries the common attributes of Smart Data Models, such as `description`, and its coordinates are in WGS 84. It
does not list devices or assets: they are reached from a point. What else is mandatory, and what is only recommended, is
in the [overview, section 5.1](OVERVIEW.md#51-six-rules).

A zone is `planned` from the moment it is defined, `active` when its manager has validated it and its first series
refers to it, and `inactive` when its manager retires it, because no service needs it any more. It is never deleted, so
that what points to it keeps its meaning, and it can be reactivated.

## 2. Identifier

It is the first 16 characters of the SHA-256 of its normalized geometry and, if it has one, of its level:
`urn:ngsi-ld:ServiceZone:7a54387b56b9e7e9`. The same geometry, with the same vertices, always gives the same zone, and
another geometry, another zone. Section 10 gives the exact rule, with test vectors.

The hash avoids having to ask anyone for a code, but the sources do not recompute it with their own drawing: they use
that of the validated zone. The search is exact because someone has assigned that identifier to the site and everyone
uses the same one.

## 3. From the definition to the data

**Who defines it.** The municipal manager of the service that needs the data, even if there are no devices yet. What the
city wants to measure is thus written apart from the devices and the companies. The zone belongs to the site and not to
the service: it is in a common catalogue, and several can use it.

**How it reaches the series.** When a device is registered, someone says which zone or which line each of its outputs
goes to. The platform keeps that correspondence and uses it to write the `refServiceZone` or the `refCountingLine` of
each series. If the device measures a site that already has a zone, it is assigned to it even if its drawing differs by
a few centimetres. If it is a new site, its area enters as a `planned` zone for the manager to validate; if the manager
corrects it, it is another zone. New lines enter in the same way, as `planned`.

**What the manufacturer does.** It does not have to keep any of this in the device: it only delivers its areas and its
lines in WGS 84 coordinates. Those that a camera draws in pixels are placed on the map by whoever installs it.

## 4. Checks when a zone is created

The platform checks that the geometry is valid (section 10) and how it relates to the others on its level. It is enough
to do it when the zone is registered or used again, because it does not change:

- If it is equal to another one (`equals`), in any status, it is the same site and the existing one is used, even if an
  extra vertex gives it another hash.
- If it shares area with another one that is `planned` or `active` (`overlaps`, `within` or `contains`), the platform
  warns, because adding up the two would count the common part twice. Sharing only a border does not matter. The
  exception is a part of a composed zone, such as a sector of a park: whoever registers it tells the platform which zone
  it is part of, and the platform checks that it lies inside.
- Two zones on different levels are not compared. If only one of them has a level, whoever registers the new one decides
  whether it is the same floor, with what the description says.

## 5. When the site changes

If the site is redefined, such as a sidewalk that is widened, a new zone is created, the previous one becomes `inactive`
and the device opens new series. The zones a place had before are found with a geographic query on the `inactive` ones,
because none is deleted. The data model does not say which one each zone replaces. Whoever needs it can add a
relationship to the previous one and note whether only the drawing was corrected, and then the data can still be
compared, or the site changed.

If a site recovers a geometry it already had, the hash gives its old zone. When trying to create it, the broker answers
that it already exists (HTTP 409): it is the same site, and no other is created. For it to match, the published geometry
has to be used, which is searched for among the `inactive` ones; drawn again, a few centimetres apart, it would be
another zone. After the usual checks, the old one goes back to `planned`, and to `active` when a series refers to it;
the one that took its place becomes `inactive` if nobody else needs it.

## 6. What the series carry

An occupancy series points to its zone. A flow one points to a line or to a zone, but not to both, depending on what has
to be known:

- **To the line** (`refCountingLine`), if what matters is how many cross it and towards which side, such as the bicycles
  of a cycle lane in each direction.
- **To the zone** (`refServiceZone`), if what matters is how many enter or leave a site, such as the pedestrians of a
  crossing. The two directions are then entering and leaving through its outline.

If what mattered about that crossing were towards which sidewalk each pedestrian goes, a line would be needed. It is a
separate type, and not a narrow zone, because it has two sides, and merging them would not save any request.

Each new series with a zone also carries the geometry of that zone in its `location` ([rule
R6](OVERVIEW.md#51-six-rules)). And every series that comes from a device, or from a fixed group of devices, carries
`refDevice`, even if its data model does not define it yet. Without it, when a probe is removed it would seem that no
data is lost. If several fixed devices feed one series, it lists them, and each value carries its own; if they keep
changing, such as the buses, only each value carries it. If the series also has a domain relationship, such as
`refRoadSegment`, the site of the data is that of its zone.

![Entities and relationships: the point, the device and the asset in the operation layer, the series in the middle and the zone and the counting line in the business layer](../../ServicePoint/resources/entities.png)

With the dashed arrow, the relationship goes as an additional attribute while the data model does not define it.

## 7. Common queries

The temporal API is optional in NGSI-LD, but it is needed here, because it keeps the earlier values of the series. The
values of `q`, `id` and `georel` have to be encoded (`"` as `%22`). A query by site lists in `type` every type of series
that has to come back.

| Question | Query |
|---|---|
| Series of a site, in its whole history | `GET /ngsi-ld/v1/temporal/entities?type=ItemFlowObserved,ZoneOccupancyObserved&q=refServiceZone=="urn:ngsi-ld:ServiceZone:7a54387b56b9e7e9"&timerel=after&timeAt=2011-01-01T00:00:00Z&timeproperty=modifiedAt` |
| Series of a site, in an interval | The current series (next row), which give their identifiers, and then `GET /ngsi-ld/v1/temporal/entities?id=…&type=ItemFlowObserved,ZoneOccupancyObserved&timerel=between&timeAt=…&endTimeAt=…` |
| Current series of a site | `GET /ngsi-ld/v1/entities?type=ItemFlowObserved,ZoneOccupancyObserved&q=refServiceZone=="urn:ngsi-ld:ServiceZone:7a54387b56b9e7e9"` |
| Data of several services, such as the footfall and the noise | The same query, with the types of all of them: `type=ItemFlowObserved,NoiseLevelObserved` |
| Names and statuses of the zones of a dashboard | `POST /ngsi-ld/v1/entityOperations/query` with the list of zones, which avoids the length limit of a URL |
| Active zones of a district | `GET /ngsi-ld/v1/entities?type=ServiceZone&q=status=="active"&georel=within&geometry=Polygon&coordinates=…` |
| Zones to compare with a new one | `GET /ngsi-ld/v1/entities?type=ServiceZone&georel=intersects&geometry=Polygon&coordinates=…`, in any status, keeping those on the same level and, if only one of the two has a level, those too |
| Which streetlights light this crossing? | `GET /ngsi-ld/v1/entities?type=Streetlight&geoproperty=operationSpace&georel=intersects&geometry=Polygon&coordinates=…` |

In the temporal API, `q` is checked against the values written within the interval of the query, and the
`refServiceZone` of a series is written once, when it is created. That is why the first query covers the whole history
by modification date, and an interval takes two requests.

## 8. Why an entity and not a geometry

### 8.1 What the alternatives allow

Without the zone there are three ways to say which site a series is about. For example, the count of a camera on a
stretch of sidewalk:

- **A0, copied geometry**: the series keeps the polygon of the stretch in its `location` and copies its name, "North
  sidewalk of Calle Mayor, 12-20", and its status.
- **A1, external code**: it keeps its `location` and, in `geographicIdentifier`, "TA-04512", the code of the stretch in
  the geographic information system (GIS) of the city.
- **A2, domain relationship**: it points with `refRoadSegment` to the street segment between two junctions, which has
  its own data model.

With the zone, the series carries `refServiceZone`, and the name and the status are kept only once, in the zone. The
following table shows which of the six things the zone gives the alternatives give too.

| What the zone allows | A0: copied geometry | A1: external code | A2: domain relationship |
|---|---|---|---|
| Joining and comparing the series of a site | Series are missing or those of the neighbours arrive | Yes, if every source uses the same code | Only if the element coincides with the site |
| Combining data of different services | Approximate, for the same reason | Yes, on the same condition | Seldom: each domain uses its relationship |
| Renaming a site with one write | No: one per series | Yes, outside the broker | Yes |
| Computing composed data and linking it to its site | No: a geometry cannot be pointed to | Halfway: only if the code is a URI, and the broker does not resolve the link | Yes |
| Planning a site before measuring it | No | Only if the GIS has it | Only if the domain has it |
| Knowing which sites have been left without data | Only among those that already had a series | Yes, by comparing with the list of the GIS | Only where the domain has the element |

**A0 fails when each source draws its own polygon.** Two companies measure the same stretch, one with a camera and the
other with a lidar, and their polygons differ by 20 cm. A search with `equals` does not find the lidar. A search with
`intersects` does, but together with the neighbouring sites, and nothing says which ones are not wanted: a crowding
alarm would count the pedestrians next door. Enlarging the polygon a few centimetres and using `within` lets each
application choose its tolerance, and the copied name is not reliable either, because each company writes it its own
way. Of the seven geographic predicates of NGSI-LD, none means "the same site": the closest one, `equals`, compares
drawings.

![With copied geometry (A0), a geographic search misses series or adds those of other sites; with the zone, it is exact](same-site.png)

If all of them copied the polygon the city has validated, `equals` would get it right, but that shared polygon is
already the zone, only without an identifier, a name, a status or anything that points to it. One integration that
copied it with another rounding would be enough to lose its series without anyone noticing.

Changes get complicated too. Renaming a site means finding and rewriting all its series, also the closed ones, and since
batch writes are not atomic, while the failed ones are retried the site has two names. With the zone there is always a
single name; at most, the old one lasts until the write is repeated.

**A1 gets it right if there is a common gazetteer** and every series carries its code. Then it finds the same ones as
the zone. What it does not give is the site inside the broker: it has no status, the broker cannot follow the code to it
and, if it is new, one has to wait for another system to register it. That only changes if the GIS publishes its places
as NGSI-LD entities and the broker has it registered as a source. The two combine well: the zone can carry the code of
the GIS as an additional attribute.

**A2 gets it right only if the element coincides with the site.** The street segment gathers the two sidewalks and the
carriageway, so it does not serve for one of them, and it only exists where a domain has a data model. `PointOfInterest`
does not serve either: it describes places of interest, such as a shop or a monument, not the site of a piece of data.
The zone is the same for every domain, and that is why one query brings together the noise and the footfall of a square.

**An H3 or S2 cell does not identify a site either**, even if it is stored as a code. They are grids that split the map,
and each source computes its own, so they repeat the problem of A0. It was checked with the two drawings of the stretch
and an adjacent crossing, placed at random 2,000 times in Madrid, by comparing the cell of the centre of each one: the
H3 cell with 4 m edges separates the two drawings of the same stretch in 3 % of the cases and joins the stretch with the
crossing in 7 %. With 29 m cells they are joined in 85 %, and with 0.6 m cells the same stretch is separated in 24 %. No
resolution avoids both things, and each size of site would need its own. These cells do fit in analytics, computed from
the `location`, and as a zone when the data already comes by cells, such as the footfall a mobile operator gives by
hexagon.

The price of the zone is, sometimes, one more request: the one that reads the names of the sites of a dashboard, which
are not in the series. That request reads all the zones at once, and it is not needed if they are cached or if the
broker returns them with the series, with the `join` option of the API (TS 104 175, clause 7.7).

### 8.2 What each question costs

Each query of a dashboard or of an application is one or several requests to the API. The one saved in the design is
saved every day and all over the city, and the one that brings too much data forces whoever reads it to filter, with the
risk of getting it wrong. The costs are given as formulas, leaving pagination aside, so that each city can put its own
values. The figures in brackets are illustrative, not measured: those of a small city with ten cameras on poles for
fifteen years.

| Symbol | What | Value |
|---|---|---|
| n | Sites measured: for each camera, a stretch of sidewalk and a crossing | 20 |
| d | Devices a site has had, with the cameras renewed every five years | 3 |
| s | Series of each device at each site: the pedestrians in each direction and the occupancy | 3 |
| S = s·d | Series of a site, which are kept when they are closed | 9 |
| k | Measured sites that touch or overlap a given one, such as the adjacent stretches and the crossings at its ends | 4 |
| m | Sites renamed at once | 12 |
| p | Probability that a write fails, with independent failures | 0.1 % |

A2 does not appear because it depends on the domain having an element that coincides with the site; where there is one,
it answers like the zone.

| Question | With the zone | A0: copied geometry | A1: external code |
|---|---|---|---|
| History of a site with d devices | 1 request: S series (9) | 1 request: S·(k + 1) series (45), of which k·S are about others (36, 80 %) | 1 request: S series (9) |
| The same for the whole city, by site | 1 request: n·S series with their zone (180) | 1 request, and comparing n·S polygons (180) | 1 request: n·S series with their code (180) |
| Do two devices count the same? | 1 request | 1 request with `intersects`, and discarding k·S series | 1 request, if they use the same gazetteer |
| Renaming m sites | m writes (12). If one fails, which has a probability of 1.2 %, that site keeps its old name until it is retried | m·S writes (108): the zone saves 89 %. Probability of seeing two names: 1 − (1 − p)^(m·S), 10 % | None in the broker |
| Dashboard with name and status | 1 request, or 2 without `join` or a cache | 1 request | 1 to the broker and 1 to the GIS, without status |
| A site that is not measured yet | It exists, as `planned` | It does not exist | Only if the GIS registers it |

Over the years, the difference grows. S grows with each device that is replaced, and with the copied geometry everything
that is not wanted grows with it: the series of others, the polygons to compare and the writes when renaming. With the
zone no series is unwanted and there are no polygons to compare, and renaming always costs m writes. With A1 the same
happens if every source uses the same gazetteer. Searching by area, such as all the series of a district, costs the same
with every option.

In return, each zone has to be registered. It is new work, once per site.

## 9. The terms of NGSI-LD and the work of ETSI

### 9.1 The closest terms

The following table shows the closest terms of NGSI-LD, in the 2026 versions of the API (ETSI TS 104 175) and of the
information model (TS 104 178), which contains the ontology.

| Term | What it is | Where it is | Relation to the proposal |
|---|---|---|---|
| `observationSpace` | What a device observes | API, core context and ontology | Used as it is: it says which cameras see a site. It is not the zone: it covers more than what is measured, it changes with the device and it has no identifier. A camera that counts on the crossing and on the sidewalk has only one, and nothing says which one each series is about |
| `operationSpace` | Where an asset acts | API, core context and ontology | Used as it is |
| `Zone` | A zone with an identity | Only in the ontology, since 2019, without attributes | `ServiceZone` is a specialization, with its own type |
| `hasObservationZone` | From a device to the `Zone` it observes | Only in the ontology | Optional, in the device, to its `ServiceZone` entities and as an additional attribute; it already follows from its series |
| `hasOperationZone` | From an asset to the `Zone` where it acts | Only in the ontology | Not needed |

### 9.2 Why the terms of the ontology are not used

It would seem simpler to call the zone `Zone` and to put `hasObservationZone` in each series, but they do not say the
same thing. A series does not observe: it is about a site, a link that SOSA, the ontology of observations of the W3C and
the OGC, calls `hasFeatureOfInterest`. Putting it only in the device is not enough, because a camera that counts in
three zones would have three values and none would say which one each series is about; besides, when it is replaced, the
link would go away with it. And since `Zone` is not in the core context, using it would not give a shared meaning; if it
enters some day, a zone will be able to carry both types. With such a general name, moreover, the rules of this data
model could clash with those ETSI defines, and in Smart Data Models names are specific, such as `HeatingZone`. The
*scopes* of NGSI-LD do not replace it either: they are labels, such as `/City/Parks`, without geometry or status.

### 9.3 Did ETSI not solve it already?

In part. GR CIM 049 (2024) pointed out, after interviewing cities, how hard it is to define the regions of interest of
the data, and suggested studying how to develop the `Zone` concept, which the current ontology does not do. GS CIM 050
(2024, clauses 4.3.1 and 6.1) answered in another way: keeping the location as a property and naming it with
`geographicIdentifier`, the identifier of a place in a gazetteer (an official list of places with their code, which is
given in `gazetteer`), and `geographicName`, its name. It found no new entities to add to the common ontology, and it
considers defining them in data models such as these.

They solve different problems: `geographicIdentifier` names the location of an entity, and `ServiceZone` gives an
identity to the site that many series share. And they fit together: the zone can carry those two properties, which are
not in the core context yet either, as additional attributes.

The correspondence with SOSA/SSN, SAREF and the OGC standards is in the [overview, section
2](OVERVIEW.md#2-how-they-fit-with-what-already-exists).

## 10. The exact rule of the identifier

Every implementation has to compute the same hash, so the normalization allows no variants. Before applying it, the
platform checks, on the geometry as it arrives, that it is valid according to OGC Simple Features (ISO 19125-1): rings
that do not cross themselves or each other, holes inside the exterior ring and polygons that, if they touch, do so only
at single points; two flower beds that share a side are a single polygon. The normalization takes it for granted: it
does not look for crossings or check the holes, and it only rejects the rings that degenerate when rounded.

1. **Reading.** Each coordinate is the 64-bit IEEE 754 number the JSON gives. The altitude is dropped. A multipolygon
   with a single part is treated as a polygon.
2. **Rounding** to 6 decimals, about 10 cm, a precision that RFC 7946 (clause 11.2) considers well within that of GPS.
   It starts from the shortest decimal representation of each number, and ties go away from zero: `-3.6642015` becomes
   `-3.664202`.
3. **Vertices.** Each ring is treated as cyclic, and every vertex equal to the previous one is removed, also the closing
   one. At least three have to remain, with an area other than zero, computed without rounding errors with the
   coordinates in millionths of a degree, which are integers. If a ring does not meet this, even that of a hole, the
   geometry is not valid and has no identifier.
4. **Direction and start.** The exterior ring goes counter-clockwise, and the interior ones, clockwise, by the sign of
   that area. Each one starts at its smallest vertex, by longitude and then by latitude. If that vertex is repeated, it
   starts at the occurrence that gives the smallest sequence in lexicographic order.
5. **Order.** The interior rings, and the polygons of a multipolygon, go in lexicographic order: vertex by vertex, by
   longitude and then by latitude, and in the polygons, ring by ring from the exterior one. If one is a prefix of
   another, the shorter one goes first.
6. **Hash.** The object with `type`, `coordinates` and, only if the zone has it, `levelIndex` is written in the
   canonical JSON of RFC 8785. On that text, in UTF-8, the SHA-256 is computed, and its first 16 hexadecimal characters
   are taken, in lowercase.

The deck of the footbridge of the [example](../examples/example.json) is normalized like this:

```json
{"coordinates":[[[-3.6642,40.4301],[-3.6633,40.4301],[-3.6633,40.4303],[-3.6642,40.4303]]],"type":"Polygon"}
```

Its identifier is `urn:ngsi-ld:ServiceZone:7a54387b56b9e7e9`, and on level 1 it would be `d3e72d62be2b2496`, another
zone. That form is only the input of the hash: without the closing vertex it is not valid GeoJSON, and the zone keeps
the geometry as it was published. With 64 bits, the probability that two of a million zones coincide is about 3 in 100
million.

The following test vectors check an implementation. In order: the deck; the deck on level 1 and on level 0, which is not
the same as having no level; the deck drawn clockwise from another vertex, with more decimals, a repeated vertex and a
hole; two flower beds in reverse order; two ties, one of them written with 17 digits; vertices that only become equal,
or only change the start, after rounding; two holes in reverse order; the deck as a multipolygon of one part with
altitude; two invalid geometries, three aligned vertices and a hole that collapses when rounded, whose `id` is `null`;
and a valid ring whose smallest vertex appears twice after rounding.

```json
[
  {"geometry": {"type": "Polygon", "coordinates": [[[-3.6642, 40.4301], [-3.6633, 40.4301], [-3.6633, 40.4303], [-3.6642, 40.4303], [-3.6642, 40.4301]]]},
   "id": "urn:ngsi-ld:ServiceZone:7a54387b56b9e7e9"},
  {"geometry": {"type": "Polygon", "coordinates": [[[-3.6642, 40.4301], [-3.6633, 40.4301], [-3.6633, 40.4303], [-3.6642, 40.4303], [-3.6642, 40.4301]]]}, "levelIndex": 1,
   "id": "urn:ngsi-ld:ServiceZone:d3e72d62be2b2496"},
  {"geometry": {"type": "Polygon", "coordinates": [[[-3.6642, 40.4301], [-3.6633, 40.4301], [-3.6633, 40.4303], [-3.6642, 40.4303], [-3.6642, 40.4301]]]}, "levelIndex": 0,
   "id": "urn:ngsi-ld:ServiceZone:a5ab00fa8dc05464"},
  {"geometry": {"type": "Polygon", "coordinates": [
     [[-3.66330004, 40.43030001], [-3.6633, 40.4301], [-3.6633, 40.4301], [-3.66420049, 40.4301], [-3.6642, 40.4303], [-3.66330004, 40.43030001]],
     [[-3.6639, 40.4302], [-3.6638, 40.4302], [-3.6638, 40.43025], [-3.6639, 40.43025], [-3.6639, 40.4302]]]},
   "id": "urn:ngsi-ld:ServiceZone:6e73568ccfb1382b"},
  {"geometry": {"type": "MultiPolygon", "coordinates": [
     [[[-3.662, 40.431], [-3.6618, 40.431], [-3.6618, 40.4312], [-3.662, 40.4312], [-3.662, 40.431]]],
     [[[-3.6625, 40.431], [-3.6623, 40.431], [-3.6623, 40.4312], [-3.6625, 40.4312], [-3.6625, 40.431]]]]},
   "id": "urn:ngsi-ld:ServiceZone:9aba18eb728b98a4"},
  {"geometry": {"type": "Polygon", "coordinates": [[[-3.6642005, 40.4301], [-3.6633, 40.4301], [-3.6633, 40.4303], [-3.6642014999999999, 40.4303], [-3.6642005, 40.4301]]]},
   "id": "urn:ngsi-ld:ServiceZone:4e3f81571c61383d"},
  {"geometry": {"type": "Polygon", "coordinates": [[[-3.6642, 40.4301], [-3.6633, 40.4301], [-3.66329999, 40.4301], [-3.6633, 40.4303], [-3.66420004, 40.4303], [-3.66420003, 40.43010002], [-3.6642, 40.4301]]]},
   "id": "urn:ngsi-ld:ServiceZone:7a54387b56b9e7e9"},
  {"geometry": {"type": "Polygon", "coordinates": [
     [[-3.6642, 40.4301], [-3.6633, 40.4301], [-3.6633, 40.4303], [-3.6642, 40.4303], [-3.6642, 40.4301]],
     [[-3.6636, 40.43015], [-3.6635, 40.43015], [-3.6635, 40.4302], [-3.6636, 40.4302], [-3.6636, 40.43015]],
     [[-3.664, 40.43015], [-3.6639, 40.43015], [-3.6639, 40.4302], [-3.664, 40.4302], [-3.664, 40.43015]]]},
   "id": "urn:ngsi-ld:ServiceZone:15c2ce8088fb9388"},
  {"geometry": {"type": "MultiPolygon", "coordinates": [[[[-3.6642, 40.4301, 0], [-3.6633, 40.4301, 0], [-3.6633, 40.4303, 0], [-3.6642, 40.4303, 0], [-3.6642, 40.4301, 0]]]]},
   "id": "urn:ngsi-ld:ServiceZone:7a54387b56b9e7e9"},
  {"geometry": {"type": "Polygon", "coordinates": [[[-3.6642, 40.4301], [-3.6637, 40.4302], [-3.6632, 40.4303], [-3.6642, 40.4301]]]},
   "id": null},
  {"geometry": {"type": "Polygon", "coordinates": [
     [[-3.6642, 40.4301], [-3.6633, 40.4301], [-3.6633, 40.4303], [-3.6642, 40.4303], [-3.6642, 40.4301]],
     [[-3.66380001, 40.4302], [-3.66380002, 40.4302], [-3.66380002, 40.43020001], [-3.66380001, 40.4302]]]},
   "id": null},
  {"geometry": {"type": "Polygon", "coordinates": [[[-3.6645, 40.43], [-3.665, 40.43000004], [-3.664, 40.431], [-3.663, 40.43], [-3.664, 40.429], [-3.665, 40.42999996], [-3.6645, 40.43]]]},
   "id": "urn:ngsi-ld:ServiceZone:678598ec16cb9c21"}
]
```
