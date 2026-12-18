# ServiceZone: purpose, usage and design rationale

The schema says what each attribute is. This note explains what `ServiceZone` is for, how it is meant to be used with
the other Smart Data Models and why it is designed this way. Its companion in the same subject,
[`ServicePoint`](../../ServicePoint/resources/USAGE.md), answers where the devices are installed.

**If you only want to know what to write in your case, go to the [worked examples](EXAMPLES.md)**: 20 situations, from
a camera on a streetlight to a vehicle that measures while it moves, with the entities of each one.

## 1. What it is for

Every observation is about something: in the terms of W3C SOSA, its feature of interest. For many services that
something is a site: the stretch of sidewalk whose pedestrians are counted, the catchment whose rainfall is measured,
the square whose occupancy is monitored. A `ServiceZone` is the record of that site, and every observation series
about it refers to it with the `refServiceZone` of the series, whatever device or technology produces it.

Sites outlive devices. Over fifteen years a stretch of sidewalk may be counted by three devices, from several
companies and with different technologies, and the people who use the data still want one answer to "how many
pedestrians cross here". The following table shows what a platform does with the zone:

| Use | How |
|---|---|
| **Continuity** of the data of a site when its devices are replaced (data stitching) | One temporal query by the `refServiceZone` of the series returns every series of the site, and only those |
| **Comparison** of devices that measure the same site | Their series refer to the same zone, even if each company drew the site its own way |
| **Context for dashboards**: name and status of each site | One read of the zones of all the series, which can be cached because zones change little |
| **Composed data**: the occupancy of a park from the lines of its four accesses | A composed series lists the lines and refers to the zone of the park |
| **Planning**: sites to be measured that have no device yet | The zone exists as `planned` before its first series |
| **Data without a device in the city**: satellite images, manual counts, models, the footfall of a district estimated by a mobile operator | The series refers to the zone; its provenance goes in the series |

It is not tied to a sector: pedestrian counts, air quality, noise, water levels and rainfall are all about sites.

The figures in this note use a small example city, with ten counting cameras and the values of the following table.
They are not real measurements, but they are reasonable, and they show what each option costs and how that cost
grows:

| What | Example value |
|---|---|
| Counting cameras, each one on its streetlight | 10 |
| Sites they measure: each camera, a stretch of sidewalk and a pedestrian crossing | 20 |
| Period, with every camera renewed each five years: 3 successive cameras on each streetlight, 30 in all | 15 years |
| Series of each camera on each site (e.g. pedestrians in each direction, and occupancy) | 3 |
| Series of a site in the 15 years, which are kept when they are closed | 9 (180 in all) |
| Sites that touch or overlap a stretch of sidewalk: the adjacent stretches and the crossings at its ends | 4 |
| Sites of the main street, measured by six of the cameras | 12 |
| Devices of any service within 100 m of a streetlight, in a city centre street | 8 |
| Probability that one write fails | 0.1 % |

## 2. How to use it

### The zone and the other geographic answers

Any piece of data raises two different questions, usually asked by different people: where the physical asset or
device that delivers the service is located, which is the question of the operator who installs, inspects or replaces
it, and which site the data is about, which is the question of the analyst or of whoever runs the service. Three other
questions also have a geographic answer and are easy to confuse with them. In them, an asset is any element of the
city, physical or digital, that the platform represents with an entity, such as a streetlight, a waste container or a
device. The following table shows the five questions, the concept that answers each one and how it is represented in
NGSI-LD:

| No. | Question | Concept | In NGSI-LD |
|---|---|---|---|
| 1 | Where is the physical asset or device that delivers the service? | `ServicePoint` | Entity |
| 2 | Where is the physical or digital asset? | `Streetlight.location`, `Camera.location`… | Geo-property of the asset, not of the point |
| 3 | What does the asset serve? | `Streetlight.operationSpace`… | Geo-property of the asset |
| 4 | What does the device see? | `Camera.observationSpace`… | Geo-property of the device |
| 5 | Which site is the data about? | `ServiceZone` or, for a flow across a line, `CountingLine` | Entity, referenced from the entity of each observation series |

Two clarifications apply to the table and to the rest of this note. **Attributes are written with their entity**, as
`Entity.attribute`, because the same name appears in several of them: `ServicePoint.location` is where the operator
goes, and `Streetlight.location`, the position of the streetlight. When something holds for any asset or any series,
it is said in words, such as "the `location` of the asset". In queries and payloads the attribute goes alone, as
usual. **An observation series**, or series for short, is an entity that holds the values of one piece of data over
time, such as the pedestrians a camera counts on a crossing in one direction. Each new value updates the entity, and
the NGSI-LD temporal API keeps the previous ones. The data models of these entities usually end in `Observed`, such as
`ItemFlowObserved` or `WeatherObserved`.

A simple scene shows the five answers. A streetlight carries a people counting camera; the camera is an entity of
types `Device` and `Camera`. Both are at the service point of the base of the streetlight, which is where an operator
would go to inspect either of them; the point has the streetlight in `ServicePoint.hasAsset` and the camera in
`ServicePoint.hasDevice`. `Streetlight.location` says where the streetlight is, and `Streetlight.operationSpace`, the
area it lights. The camera sees a sector of the street, `Camera.observationSpace`, and counts the pedestrians on a
crossing. Each series of that count refers to the zone of the crossing (`ItemFlowObserved.refServiceZone`), because
that is the site the data is about.

The following figure shows the scene, with each answer numbered in the order of the table above, and the entities
that take part in it:

![A streetlight with a camera: five questions about the scene and the entities involved](../../ServicePoint/resources/concepts.png)

Geometry alone does not tell a zone from the other answers: a zone can be as small as a crossing or as large as a
park or a district, and a point can be a polygon, such as a rooftop. What tells them apart is the question they
answer, and they change for different reasons: the point changes when its access changes or the device is moved, and
the zone only when the city decides to measure another site. In particular, **a zone exists because someone wants data
about it, not because an asset serves it**. The area lit by a streetlight (`Streetlight.operationSpace`) or served by
a waste container (`WasteContainer.operationSpace`) belongs to that asset. It becomes a zone only when someone wants
data about it, such as the illuminance measured at street level. `areaServed`, a free text in Smart Data Models,
cannot be queried geographically.

Of these geographic answers, what is added is the zone. `location`, `operationSpace` and `observationSpace` are not
proposed here: they already exist in the NGSI-LD core context, which defines them, and are reused as they are. The
zone is an entity because it needs an identity of its own: the series of several devices share it, it has a status,
and other entities point to it, which is the general criterion of section 3.

### What the standards already have and what is added

The model relies on what NGSI-LD and Smart Data Models already define, and adds the minimum: two data models,
`ServicePoint` and `ServiceZone`, and one optional attribute in the series, `refServiceZone`.

NGSI-LD allows keeping an area as a geometry inside an entity, or as another entity that is pointed to. **Both forms
coexist, and neither replaces the other.** The following table shows the terms of each one in the current version,
published by ETSI in 2026: the API (TS 104 175), with its core context, and the information model (TS 104 178), with
its ontology.

| Term | What it is | What it is for | Where it is defined | Use in this note |
|---|---|---|---|---|
| `observationSpace` | Geometry inside the entity | The location that is being observed, such as the sector a camera sees | API, core context and ontology | The same: what a device sees, not the site of the data |
| `operationSpace` | Geometry inside the entity | Where an asset is active, such as the reach of a crane | API, core context and ontology | The area an asset serves, such as what a streetlight lights |
| `Zone` | Entity type | A zone with an identity of its own | Only in the ontology, without attributes | `ServiceZone` is a kind of `Zone` |
| `hasObservationZone` | Relationship to a `Zone` | Which zone a device observes | Only in the ontology | Optional, in the device, to its `ServiceZone` entities |
| `hasOperationZone` | Relationship to a `Zone` | In which zone an asset is active | Only in the ontology | Not needed: `operationSpace` is enough |

**Why what the device observes is not enough.** The API defines `observationSpace` as "the geographic location that is
being observed, e.g. by a sensor", and explains it with a camera, which can be at one place and observe another. That
location might seem to be already the zone of the data, but they are two different things:

- **It is everything the device sees, not what it measures.** The sector seen by the camera on the streetlight covers
  the crossing, part of the sidewalk and part of the carriageway, and the count is only about the crossing. If the
  same camera also counts on the sidewalk, there is one `observationSpace` and two sites, and nothing tells which
  series is about which.
- **It belongs to the device and changes with it.** Another camera on the same streetlight would see another sector,
  even if it went on counting on the same crossing. And if a camera and a lidar measure the same site, each one has
  its own `observationSpace`.
- **It is a geometry.** It has no identifier, name or status, so the series cannot point to it (section 3).

That is why both are used, each one for its question: `Camera.observationSpace` tells which cameras see a crossing,
and `ServiceZone`, what has been counted on it, whatever the device.

A zone as an entity is not a new idea either: it is in the NGSI-LD ontology since its first version (ETSI GS CIM 006,
2019), although only as a name. In 2024, ETSI GR CIM 049, based on interviews with cities, described how hard it is to
define the regions of interest of the data and suggested considering "the opportunity to model and enrich the Zone
concept", which the current version does not do yet. `ServiceZone` is one concrete way to do it: a kind of `Zone` with
an identity, a geometry, a status and rules of use.

**Why the terms of the ontology, `Zone` and `hasObservationZone`, are not used directly.** Putting
`hasObservationZone` in each series and calling the zone `Zone` would look simpler, but it is not equivalent, for four
reasons:

- **It says something else.** `hasObservationZone` is what a device observes, and a series does not observe anything:
  it is about a site. What `refServiceZone` says is what the SOSA ontology calls `sosa:hasFeatureOfInterest` (section
  9).
- **In the device it is not enough.** A camera that counts in three zones would have three values, and none would tell
  which series is about which zone. Besides, when the camera is replaced, the link would go away with it.
- **It would not be a real alignment.** `Zone` is not in the core context, so an entity with that type does not refer
  to the `Zone` of ETSI but to a generic term without a shared meaning.
- **The name is too general.** This model would give it rules, such as a geometry that never changes, that could clash
  with the ones ETSI defines. And in Smart Data Models the models of zones have a specific name, such as
  `HeatingZone`.

Whoever wants to use `hasObservationZone` can do so where the ontology places it, in the device and pointing to its
`ServiceZone` entities, although it already follows from its series. Nor do the *scopes* of NGSI-LD replace the zone:
they are labels to group entities, such as `/City/Parks`, without geometry or status.

The ETSI documents have examples that follow the same criterion as this note. ETSI GR CIM 051 describes a sensor
located in a room that measures the humidity of the whole dwelling: the room is its location and the dwelling, the
feature of interest.

### Relationships

- **The `refServiceZone` of a series says which zone its data is about.** It goes only in the series, as an optional
  attribute. A series of occupancy refers to its zone (`ZoneOccupancyObserved.refServiceZone`); a series of flow, to
  its line (`ItemFlowObserved.refCountingLine`) or, when it counts across the contour of a zone, to the zone
  (`ItemFlowObserved.refServiceZone`). The line is a separate type, and not a narrow zone, because it has a direction
  and sides, and merging them would not save any request. A device that measures several sites produces one series
  per site.
- **The `refDevice` of a series**, such as `ItemFlowObserved.refDevice`, says which device produces it, and it is what
  leads from a service point to its data. Every series that comes from a device should carry it, also when its model
  does not define it yet, as in the water quality model: NGSI-LD admits additional attributes. Without it, "which data
  is lost if this probe is removed?" would be answered with "none". When several devices feed the same series, such as
  the five analysers of an air quality station, the series lists them and each value carries its own `refDevice`. Some
  models accept only one reference, such as `AirQualityObserved.refDevice`; to comply with them, use one series per
  device.
- **Existing domain relationships are kept.** Smart Data Models already says which site a piece of data is about in
  three ways: a domain relationship from the observation (`refPointOfInterest` in the air quality, noise and water
  models, `refRoadSegment` in the traffic flow models), only the `location` of the observation (`WeatherObserved`), or
  the value stored in the site itself (`ParkingSpot.status`). `ServiceZone` replaces none of them: it adds a fourth
  way that serves any domain, which is why both models are proposed among the cross-sector ones. The existing
  relationships keep their meaning and the series keep their `location`, so current data and applications go on
  working as before.
- **Nothing in the zone belongs to a domain.** Notes about the site go in `ServiceZone.description`, the free text
  common to all the data models. What is specific to one service, such as the official capacity of a square or the
  link to the segment of a road inventory, is left out of the model, and a platform that needs it can add it, because
  NGSI-LD admits additional attributes. For the same reason, a zone does not belong to a service: several may use it
  at once, and which ones follows from the devices, the assets and the series.

`ZoneOccupancyObserved`, `CountingLine` and the series attributes `refServiceZone`, `refCountingLine`,
`countingDirection`, `compositionType` and `refParts` are proposed separately for `dataModel.Transportation`; other
observation models, which do not have `refServiceZone` yet, carry it as an additional NGSI-LD attribute.

The following figure shows these relationships, from the operation layer, where the points, devices and assets are, to
the sites the data is about. The dashed arrow is a relationship that the observation models of other domains, such as
`WeatherObserved` or `NoiseLevelObserved`, do not have yet: today they relate to their site through their own
`location` or, in some models, `refPointOfInterest`, such as `NoiseLevelObserved.refPointOfInterest`.

![Entities and relationships: the point, the device and the asset in the operation layer, the series in the middle and the zone and the counting line in the business layer](../../ServicePoint/resources/entities.png)

### Stacked sites

The geometry of a zone is flat, because height almost always belongs to the devices and not to the site. Several
devices at different heights or depths that measure one site are several devices on the same zone, each one with its
own height or depth. The exception is sites
stacked on top of each other. Two identical classrooms, one above the other, share their outline and would get the
same zone, and the zones of two floors of a building would seem to overlap. The height of the sensors does not solve
it: it says where each sensor is, not which floor the data is about, and sensors are replaced while the classroom
remains.

For those sites only, the zone carries a level, `ServiceZone.levelIndex`, with the meaning of `level_index` in GTFS,
the standard used to publish public transport data: 0 at street level, positive above and negative below. It is an
index rather than the name of the floor, which may change, or its elevation, which is seldom known. It is part of the
identity of the zone: it never changes and it enters its hash (section 5). A service point has the same optional
attribute, for places with points on several floors.

### Access to the site

Someone may have to go to the site itself, such as to attend an alert or to check a count. The zone describes that
access with the same three optional attributes as the service point (`openingHoursSpecification`, `accessRequirement`
and `accessInstruction`), explained in the [`ServicePoint`
note](../../ServicePoint/resources/USAGE.md#access-to-the-point).

The two are independent: the access of the point is for whoever inspects the device, and that of the zone, for whoever
goes to the site. A camera on an overpass that watches the tracks of a high-speed railway can be inspected without a
permit, but the tracks are fenced and entering them takes an authorization:

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:overpass",
    "type": "ServicePoint",
    "hasDevice": {"object": "urn:ngsi-ld:Device:camera-7"}
  },
  {
    "id": "urn:ngsi-ld:ServiceZone:railway-tracks",
    "type": "ServiceZone",
    "accessRequirement": {"value": ["permit"]}
  }
]
```

## 3. Why an entity and not a geometry

The simplest alternative to `ServiceZone` is not having it: each series keeps the polygon of its site in its
`location`, and copies the name and the status of the site. The entity is better in four respects.

**Exactness.** NGSI-LD has seven geo-predicates (`near`, `within`, `contains`, `intersects`, `equals`, `disjoint`,
`overlaps`), and none of them means "the same site". A camera and a lidar from two companies count the same stretch of
sidewalk, and each company drew the stretch its own way: the polygons differ by 20 cm. Searching for the series of the
stretch with `equals` and the polygon of the camera misses the lidar. Searching with `intersects` finds it, together
with the 36 series of the four neighbouring sites that touch the stretch, and nothing tells which ones are about the
stretch. Filtering by the copied name is not safe either, because each company writes it its own way. With the
entity, the series of both devices refer to the same zone, the one the city has validated: deciding that two polygons
are the same site is done once, when the zone is defined, and every query afterwards compares identifiers.

The following figure shows the three searches for the series of the stretch:

![With only the location, a geographic search misses series or adds those of other sites; with the entity, it is exact](same-site.png)

**Changes.** Names and statuses change little, but they change. If the main street, with 12 sites, is renamed, the
entity needs 12 writes, one per zone. With the name copied in each series, the 9 series of each site have to be
rewritten: 108 writes. NGSI-LD batch operations are not atomic, so each write can fail on its own: with 0.1 % of
failed writes, the probability that at least one of the 108 fails is 10 %, and a dashboard then shows two names for
the same street. It gets worse over the years, because closed series are kept and have to be rewritten too.

**References.** NGSI-LD organizes the information as a knowledge graph (the standard calls it a property graph): the
entities are the nodes, and the relationships, the links between them. A relationship always points to an identifier,
and nothing can point to a geometry, so a polygon copied in each series is left out of the graph. The occupancy of a
park with four accesses is computed from the entries and exits counted on the lines of its accesses, as a composed
series that lists the four lines and refers to the zone of the park. Without entities, there would be nothing to point
to: neither the lines that make up the series nor the park the data is about.

**Reads.** The entity costs one more request only when a client needs an attribute of the site that the series does
not copy, such as its name for a dashboard: one request reads the zones of all the series of the dashboard at once,
and zones can be cached because they change little. A geographic search, such as all the series of a district, costs
the same either way, because each series keeps its own `location`: a copy of `ServiceZone.location`, which never goes
out of date because that geometry never changes.

The arguments for the two entities are easier to see with everyday questions. The following table compares, with the
values of the example city, what it costs to answer them with `ServicePoint` and `ServiceZone` and without either of
them, that is, only with the position of each device and with the polygon, the name and the status of the site copied
in each series. In both cases it counts every request until the answer is ready and what is left for the application
to do:

| Question | With `ServicePoint` and `ServiceZone` | Without them | Gain |
|---|---|---|---|
| Pedestrians of the last 15 years on a stretch that has had three cameras | 1 request: the history of the series that refer to the zone. 9 arrive, all of them about the stretch | 1 request: the history of the series whose polygon touches the stretch. 45 arrive, and the application has to compare polygons to discard the 36 of the neighbouring sites | Exact answer, with 80 % fewer series |
| The same, for the 20 sites of the city | 1 request: the 180 series arrive, and each one says its zone | 1 request: the 180 series arrive, and the application has to compare their polygons to group them by site | Exact answer, without comparing 180 polygons |
| The main street, with 12 sites, is renamed | 12 writes, one per zone | 108 writes, one per series and non-atomic: a 10 % chance that a dashboard shows both names | 89 % fewer writes |
| If this streetlight is removed, which series stop, and about which sites? | 2 requests: the point, which gives its two devices, and the series of those devices, which say their zone | 2 requests: the devices within 100 m, which are 8, and the series of the 8. Only 2 devices are on the streetlight, and no data tells which | Exact answer, with 75 % fewer devices |
| Do the camera and the lidar on the same stretch count the same? | 1 request: the series that refer to the zone, which are those of both devices | 1 request with `intersects`, because `equals` misses the series of the lidar, by 20 cm. Those of the neighbours arrive too and have to be discarded by comparing polygons | Exact answer |
| Filling level of a corner over the year, with its container replaced once | 2 requests: the history of `ServicePoint.hasAsset`, which gives the two containers and their dates, and that of their filling level | 1 request: the history of the nearby containers. Those of the other corners arrive too, and which ones were at this corner has to be deduced from their position and dates | Exact answer, with 1 more request |
| A site to be measured that has no device yet | It exists as a `planned` zone, and devices can be assigned to it | It does not exist until its first series arrives | Planning is possible |
| Dashboard with the name and status of the 20 sites | 2 requests: the series and their 20 zones, which are cached | 1 request: the name and status are in each series | 1 more request, only the first time |

The main gain is that the answer is exact. Without the entities, it arrives mixed with data about other sites, and
someone has to clean it. Whoever looks at a dashboard cannot do it, so each application would have to compare polygons
on its own, with its own criterion and no guarantee of getting it right. A crowding alarm or an expert system that did
not do it would count the pedestrians of four neighbouring sites as if they were on the stretch. With the entities,
the data arrives ready to use and is the same for everyone. Besides, with a similar number of reads, up to 80 % less
is received and a change costs 89 % less.

The questions about removing a streetlight or replacing a container are impact questions: what is affected by a
change before making it. With the two entities they are answered by following identifiers, without searching for
anything: from a point to its devices or its assets, from each device to its series and from each series to its zone.
That is using the knowledge graph described under "References" above. Without the two entities, the search has to use
a wide radius, because the recorded position can be several metres off, and the devices around come out too. The only
geometric question is whom a streetlight leaves without light, which `Streetlight.operationSpace` answers.

With the entities, the cost of these requests is the same on the first day and fifteen years later. Without them, it
grows in steps, one each time the cameras are renewed, because closed series are kept and add to what has to be read
or rewritten. If each camera were renewed on a different date, there would be more steps, and smaller ones.

The following figure shows how the first three questions evolve over the 15 years of the example city, with the
cameras renewed every five years:

![Three questions over fifteen years: with the zone, the cost is constant; without it, it grows with every new device](everyday-requests.png)

The first question is data stitching: keeping the continuity of the data of a site when its devices are replaced, even
by devices of another technology. The following figure develops it for the example stretch and shows that the zone and
the service point complement each other: the zone joins the data, because every series of the stretch refers to it,
whatever its camera, and the point tells which camera was there at each moment, which is what makes it possible to
know where each value comes from. Without them, 36 series about other sites arrive:

![Fifteen years of a stretch with three successive cameras: the point tells which camera was there, the zone gathers the 9 series of the stretch, and without them 45 mixed series arrive](../../ServicePoint/resources/continuity.png)

**General criterion.** A concept is an entity when several entities share its identity, when it has attributes that
change or when other entities must point to it. It is a geo-property of an entity when the geometry belongs to that
entity only and the question is what crosses it or what lies inside. The area lit by a streetlight is a property of
the streetlight; the site of the series of several devices is an entity.

**Why a new model.** Smart Data Models already says which site a piece of data is about in three ways, listed under
[Relationships](#relationships): a domain relationship, such as `refRoadSegment` in the traffic flow models, only the
`location` of the observation, which is a geometry with the limits described above, or the value stored in the site
itself. `ServiceZone` adds a fourth way, which serves any domain, and changes none of the other three.

## 4. Rules

Everything above is summed up in the six rules of the following table, checked against every case analysed. A new
case that does not fit should change the rules, not add an exception.

| Rule | Statement | Example |
|---|---|---|
| R1 | Every installed piece is reached from a service point: directly or, if it moves with an asset, through that asset. A moving asset is at the point of its base | The camera on a streetlight goes in `ServicePoint.hasDevice`, at the point of its base; the camera of a vehicle, in `Vehicle.refDevice`, and the vehicle, in the `ServicePoint.hasAsset` of its depot |
| R2 | Each series has one feature of interest: a site, a line or the asset itself | A camera that counts on a crossing and on a sidewalk gives separate series for each site |
| R3 | The data of an asset goes in the asset, or in the record that Smart Data Models links to it; the data of a site, in a series that refers to its zone | The filling level goes in the container (`WasteContainer.fillingLevel`); the pedestrians of a sidewalk, in a series with `refServiceZone` |
| R4 | The data of a site refers to its zone, also when the site coincides with the point | The series of a presence sensor that counts people waiting at a bus shelter refers to the zone of the waiting area, even if it is the same place as the point |
| R5 | The zone is defined by the business, with a geometry that never changes. A site without data needs no zone | If works widen a sidewalk, a new zone is created and the previous one becomes inactive: with more capacity, its data is not comparable, so the zone is not resized |
| R6 | What never changes may be copied; what changes is referenced | A series copies the geometry of its zone (`ServiceZone.location`) into its own `location`, but not its name or status |

R4 is the most debated, because it seems to create one entity too many. An implicit rule, "a series without a zone is
about the site of its point", would save that entity, but the data of a site would then be written in two ways: with a
zone, that of devices installed at other points, such as a camera across the street that looks at the shelter, and
without it, that of the point itself. Each query by site would go from one request to three (the series with a zone,
the points at that place, which give their devices, and the series of these without a zone), and every client would
have to know the exception. The two entities are not redundant either: the point can be redefined, for instance when
its access improves, and the zone cannot.

In practice, besides, the point and the site seldom coincide, because the point must be precise enough to find the
device. A soil moisture probe buried in a flower bed needs a point at its exact position, while its zone is the
irrigation sector. They only coincide at small sites where the device is seen on arrival, such as a bus shelter with
a presence sensor that counts the people waiting.

The following figure shows, in plan, four cases that the rules solve, with the point and the zone of each one:

![Four cases in plan: remote measurement, a site that coincides with the point, a device with two pieces and a moving device](cases.png)

Knowing what to write in each case comes down to answering two questions: how the device is reached and what the data
is about. The two answers are independent, so any combination is solved by answering each one separately. The
following table gives every case analysed, what to write in each one and the [worked example](EXAMPLES.md) that
develops it:

| Case | Example | How the device is reached | Where the data goes |
|---|---|---|---|
| Remote measurement ([example 1](EXAMPLES.md#1-a-camera-on-a-streetlight-counts-on-a-crossing)) | Camera on a streetlight that counts on a pedestrian crossing; visibility meter on a rooftop looking at a motorway | `ServicePoint.hasDevice`, at the point of the streetlight or of the rooftop | Series with `refServiceZone`: the crossing; the motorway section |
| In-situ measurement of a larger site ([examples 7](EXAMPLES.md#7-stacked-sites) and [10](EXAMPLES.md#10-one-piece-of-data-about-a-site-with-separate-parts)) | Soil moisture probe buried in a flower bed; CO₂ sensor in a reading room | `ServicePoint.hasDevice`, at a point with the exact position of the device | Series with `refServiceZone`: the irrigation sector; the room |
| The site coincides with the point ([example 2](EXAMPLES.md#2-the-site-coincides-with-the-point)) | Presence sensor that counts the people waiting at a bus shelter | `ServicePoint.hasDevice`, at the point of the shelter | Series with `refServiceZone`: the waiting area, which is the same place as the point |
| One device, several sites ([example 3](EXAMPLES.md#3-one-device-several-sites)) | Camera that counts in three zones | `ServicePoint.hasDevice`, at the point of its support | Three series, each one with its `refServiceZone` |
| Several devices, one site ([example 4](EXAMPLES.md#4-several-devices-one-site)) | Two rain gauges over the same catchment | `ServicePoint.hasDevice`, at the point of each one | Two series with the same `refServiceZone`, so that they can be compared |
| Several devices, one series ([example 18](EXAMPLES.md#18-several-devices-feed-the-same-series)) | Air quality station with one analyser per pollutant | `ServicePoint.hasDevice`, at the point of the station | One series with all of them in its `refDevice`, and each value with its own |
| Crossing a line ([example 6](EXAMPLES.md#6-crossing-a-line)) | Bicycle counter on a cycle lane | `ServicePoint.hasDevice`, at the point of its support | One series per direction, with `refCountingLine` |
| A device with two pieces ([example 17](EXAMPLES.md#17-a-device-with-pieces-in-two-places)) | Open-path NO₂ analyser: emitter on a rooftop and reflector on a facade | `ServicePoint.hasDevice`, at both points, one per piece | One series with `refServiceZone`: the avenue section crossed by the beam |
| Stacked sites ([example 7](EXAMPLES.md#7-stacked-sites)) | CO₂ sensors in two identical classrooms, one above the other | `ServicePoint.hasDevice`, at the point of each sensor | One series per classroom; each point and each zone, with its `levelIndex` |
| Site with separate parts ([example 10](EXAMPLES.md#10-one-piece-of-data-about-a-site-with-separate-parts)) | A single probe for an irrigation sector with two flower beds | `ServicePoint.hasDevice`, at the point of the probe | One series with `refServiceZone`: the sector, with both polygons |
| Composed site ([example 9](EXAMPLES.md#9-a-site-composed-of-others)) | Occupancy of a park with four accesses | `ServicePoint.hasDevice`, at the point of each counter | A computed series, with the four lines in `refParts` and `refServiceZone`: the park |
| Moving device ([example 16](EXAMPLES.md#16-a-device-on-a-vehicle)) | NO₂ analyser on a bus | `Vehicle.refDevice`; the bus, in the `ServicePoint.hasAsset` of its depot | One series per street segment, with the analyser in each value |
| No device in the city ([example 11](EXAMPLES.md#11-data-without-a-device)) | Satellite temperature, manual count, model; footfall of a district estimated by a mobile operator | No point | Series with `refServiceZone` and its provenance (`dataProvider`, `source`), without `refDevice` |
| Data of the asset ([example 12](EXAMPLES.md#12-the-data-is-about-an-asset)) | Filling level of a container; battery of a device | `WasteContainer.refDevice`; the container, in the `ServicePoint.hasAsset` of the corner | In the container (`WasteContainer.fillingLevel`); in the device (`Device.batteryLevel`). No zone |
| Data of the asset in a linked record ([example 13](EXAMPLES.md#13-the-data-of-an-asset-goes-in-a-linked-record)) | Energy consumed by a heat pump | `ServicePoint.hasDevice`, at the point of the electricity meter | Measurement that refers to the pump (`ThreePhaseAcMeasurement.refTargetDevice`). No zone |
| Element that stores its own state ([example 14](EXAMPLES.md#14-a-parking-spot-monitored-by-a-camera)) | Parking spot monitored by a camera | `ServicePoint.hasDevice`, at the point of the camera | In the spot (`ParkingSpot.status`). No zone |
| Area served by an asset ([example 15](EXAMPLES.md#15-the-area-an-asset-serves)) | What a streetlight lights | The streetlight, in `ServicePoint.hasAsset` | No data: it is `Streetlight.operationSpace` |

Over time, each change touches one entity, as examples 5, 8 and 12 show. Moving a device changes its point; turning
it to measure another site gives new series on another zone; replacing it, even with one of another technology,
changes the device, and the series of the site stays on the zone; redefining the site creates a new zone and makes the
old one inactive; and improving the access to a point changes only the point. A redefined zone is another site: a
widened sidewalk has more capacity, and its counts cannot simply be compared with the earlier ones. The zones that
were there are found with a geographic query on the inactive ones (`intersects`), because none is deleted.

The same happens with assets. If a container is replaced and its sensor is kept, each container keeps the series of
its own filling, and that of the corner is joined through `ServicePoint.hasAsset`, with one more request per
container. If the sensor is replaced and the container is kept, the series goes on in the container without joining
anything.

### Elements that store their own state

A parking spot is a site and, at the same time, an element of the inventory, and its model already has an attribute
for its state. Whether it is free goes in the spot itself (`ParkingSpot.status`), be it monitored by a sensor in the
ground or by a camera, and `ParkingSpot.refDevice` lists what monitors it. The spot already says which site the data
is about, so a series with a zone would store the same value twice.

With respect to its state, the spot plays the same role that a zone plays with respect to a series, because both say
which site the data is about; in SOSA, both are features of interest. But the spot is not a kind of zone: it has its
own identifier, it stores its data, and it can be repainted somewhat wider and still be the same spot.

It only covers the state of the element. If the same camera counts the pedestrians of the sidewalk next to it, that
count is about another site and goes in a series with its zone.

### Other details

**A change in how the device computes the data opens a new series** on the same zone, like replacing the device. If
the company only changes the software that counts and not the device, the series is also a new one, because its values
may not be comparable.

## 5. Identifiers

`urn:ngsi-ld:ServiceZone:<hash>`, where `<hash>` is the first 16 hexadecimal characters, in lowercase, of the SHA-256
of the normalized geometry and, if the zone has one, of its level. The same geometry always yields the same zone: two
sources that use the published geometry of a zone reach the same identifier without coordinating, and publishing it
again creates nothing. A zone is a
`Polygon`. It is a `MultiPolygon` only when a single piece of data is about a site with separate parts, such as the
soil moisture of an irrigation sector with two flower beds; if each part has its own data, each one is a zone
([example 10](EXAMPLES.md#10-one-piece-of-data-about-a-site-with-separate-parts)). Normalization:

- WGS 84 coordinates rounded to 6 decimals;
- polygon: without repeating the closing vertex, exterior ring counter-clockwise and interior rings clockwise
  (RFC 7946), each one starting at its smallest vertex (longitude, then latitude);
- multipolygon: polygons sorted by their first vertex;
- compact JSON with `type`, then `coordinates` and, only if the zone has it, `levelIndex`, without spaces, each number
  in its shortest decimal form (`40.43`, not `40.430000`; `40`, not `40.0`), hashed as UTF-8.

The deck of the footbridge of the [example](../examples/example.json) normalizes to
`{"type":"Polygon","coordinates":[[[-3.6642,40.4301],[-3.6633,40.4301],[-3.6633,40.4303],[-3.6642,40.4303]]]}`, and
its identifier is `urn:ngsi-ld:ServiceZone:dd2c9324744a86cc`. With `,"levelIndex":1` before the last brace, the hash
would be `32e5d1a306f3add3`: another zone. `ServiceZone.name` is optional, as in the service point: the identifier and
the geometry are enough for a platform to tell zones apart and place them on a map, and a name only helps the people
who look at them.

## 6. Life cycle and governance

A zone is never deleted, so that the series that point to it keep their meaning: when no service needs data about the
site any more, it becomes `inactive`. Its geometry never changes: a different geometry is a different zone.

Two roles have to be told apart: the service, which decides which data it needs, where and with which detail, and
whoever delivers it, which decides how to obtain that data. A service raises the need for a zone, and the manager of
the service defines or validates it, with the detail it needs and even before any device exists, as a `planned` zone.
But **the zone belongs to the site, not to the service**: it stays in a common catalogue, other services may use it,
and it only becomes `inactive` when none of them does. Which services use a zone is not stored in it: it follows from
the devices, the assets and the series. Whoever delivers the service then chooses which of the available service
points to use and which devices to install.

Some devices, such as many cameras, bring their own counting areas drawn. When the device is registered, each area
enters as a `planned` zone, for the manager of the service to validate it. If the manager corrects it, for instance
to fit it to the kerb, the polygon changes and, since the identifier comes from the geometry, it is another zone, with
another identifier; the configuration of the device then says which zone each of its areas goes to.

When a zone is created, the platform checks how it relates to the active zones. If it overlaps another one
(`intersects`), it warns, because adding up the series of both would count twice what falls in the common part. If it
is part of a composed zone, such as a sector of a park, it checks that it lies within it (`within`). Two zones with
different levels do not overlap. Since the geometry of a zone never changes, checking once is enough.

## 7. From definition to data

1. **The site is defined.** The manager of the service creates the zone, `planned` if no device measures it yet, with
   its geometry, its identifier computed from it and, if it helps, a name.
2. **A device starts measuring the site.** Each of its series about the site refers to the zone with its
   `refServiceZone` and copies the geometry of the zone into its own `location`. The zone becomes `active`.
3. **A device brings its own counting areas.** Each one enters as a `planned` zone; the manager of the service
   validates it, or corrects it, which creates another zone, and the device is configured to send each area to its
   zone.
4. **The device is replaced**, even by one of another technology. The new series refer to the same zone, so the data
   of the site goes on without a break.
5. **A second device measures the same site.** Its series refer to the same zone, and the two can be compared.
6. **The site is renamed.** One write in the zone; the series do not change.
7. **The site is redefined**, for instance because works widen the sidewalk. A new zone is created, the old one
   becomes `inactive`, and the new series refer to the new zone.

## 8. Common queries (NGSI-LD API)

| Question | Query |
|---|---|
| Series of a site, over its whole life | `GET /ngsi-ld/v1/temporal/entities?type=ItemFlowObserved&q=refServiceZone=="urn:ngsi-ld:ServiceZone:dd2c9324744a86cc"&timerel=after&timeAt=2011-01-01T00:00:00Z&timeproperty=modifiedAt`, if the platform offers the temporal API |
| Series of a site, in an interval | The current series of the site (next row), which give their identifiers, and then `GET /ngsi-ld/v1/temporal/entities?id=…&type=ItemFlowObserved&timerel=between&timeAt=…&endTimeAt=…` |
| Current series of a site | `GET /ngsi-ld/v1/entities?type=ItemFlowObserved&q=refServiceZone=="urn:ngsi-ld:ServiceZone:dd2c9324744a86cc"` |
| Names and statuses of the zones of a dashboard | `POST /ngsi-ld/v1/entityOperations/query` with the list of zone identifiers, which avoids the length limit of a URL |
| Active zones in a district | `GET /ngsi-ld/v1/entities?type=ServiceZone&q=status=="active"&georel=within&geometry=Polygon&coordinates=…` |
| Active zones that overlap a new one, before creating it | `GET /ngsi-ld/v1/entities?type=ServiceZone&q=status=="active"&georel=intersects&geometry=Polygon&coordinates=…` |
| Which streetlights light this crossing? | `GET /ngsi-ld/v1/entities?type=Streetlight&geoproperty=operationSpace&georel=intersects&geometry=Polygon&coordinates=…` |

In the temporal API, `q` is checked against the values written within the interval of the query, and the
`refServiceZone` of a series is written once, when the series is created. That is why the first query covers the whole
life of the site by modification date, and why an interval takes two requests, which is still a constant number.

Encode the values of `q`, `id` and `georel` (`"` as `%22`).

## 9. Alignment with SOSA/SSN and SAREF

These entities have equivalents in the two most used observation ontologies, SOSA/SSN, of the W3C and the OGC, and
SAREF, of ETSI, which makes it possible to relate the data to other systems. The zone is the feature
of interest of both. The following table shows the correspondence of each term. It is a correspondence of terms, not
of structure: in both ontologies each value with its time is an observation, while in NGSI-LD the series keeps the
current value and the temporal API the previous ones.

| NGSI-LD and Smart Data Models | SOSA/SSN | SAREF 4.1.1 |
|---|---|---|
| `ServiceZone`, `CountingLine` and, for the data it stores, an asset | `sosa:FeatureOfInterest` | `saref:FeatureOfInterest` |
| Each value of a series, with its window | `sosa:Observation` | `saref:Observation` |
| `refServiceZone` and `refCountingLine` of a series | `sosa:hasFeatureOfInterest` | `saref:observes` |
| Measured attribute, such as `ItemFlowObserved.intensity` | `sosa:observedProperty` | `saref:observes`, to a `saref:Property` |
| Value and its `unitCode` | `sosa:hasSimpleResult` | `saref:hasResult`, with `saref:hasValue` and `saref:isMeasuredIn` |
| `observedAt` of the value | `sosa:resultTime` | `saref:hasResultTime` |
| Window of the series (`dateObservedFrom`, `dateObservedTo`) | `sosa:phenomenonTime` | `saref:hasPhenomenonTime` |
| `refDevice` of a series | `sosa:madeBySensor` | `saref:madeBy` |
| `Device` | `sosa:Sensor` | `saref:Device`, `saref:Sensor` |
| `ServicePoint` | `sosa:Platform`, approximately: it keeps its identity when its devices change | `saref4city:Facility`, approximately: a facility may also be a piece of equipment |
| `ServicePoint.hasDevice`, `ServicePoint.hasAsset` | `sosa:hosts` | No equivalent in the core; SAREF4AGRI uses `sosa:hosts` |
| Each device in the history of `ServicePoint.hasDevice`, with its dates | `ssn:Deployment` | `s4agri:Deployment` |

How to obtain each property of a deployment is in the [`ServicePoint`
note](../../ServicePoint/resources/USAGE.md#platforms-and-deployments-in-the-observation-ontologies).

The property `ServiceZone.location` corresponds to `geo:hasGeometry` of OGC GeoSPARQL, and the checks made when a
zone is created to `geo:sfIntersects` and `geo:sfWithin`.
