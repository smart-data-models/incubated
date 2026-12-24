# ServicePoint and ServiceZone: what they are and how they work together

A city measures the same places for decades, but changes its devices every few years. When someone asks which device
measured a value three years ago, where it was or how to reach it, the answer left with the device and with the people
who maintained it, in the municipality or in the company that provided the service. And when another device replaces it,
or another company measures the same site, the data ends up in series, one per device, that nothing joins: each
application has to guess which ones it needs by comparing positions or polygons.

Two entities for NGSI-LD, the ETSI API used by open, standards-based urban platforms, solve it:

- **The service point**, `ServicePoint`, is the place where devices and other assets are installed. It serves whoever
  has to go there.
- **The service zone**, `ServiceZone`, is the site the data is about. It serves whoever uses the data.

Devices come and go, and the two entities remain. That is what makes it possible to keep the history of each place, to
compare what two devices or two companies measure at the same site, to know what some roadworks will affect before they
start and to check whether contracts are met. Above all, it gives continuity to the data, known as *data stitching*:
each device has its own series, and their relationships with the zone and the point say which ones go together and which
device was there at each moment.

This page covers what the two have in common. How to write each one is in its own guide,
[`ServicePoint`](../../ServicePoint/resources/USAGE.md) and [`ServiceZone`](USAGE.md), and the [examples](EXAMPLES.md)
develop 21 cases.

## 1. What they are and what they give

### 1.1 Two different questions

A camera on a streetlight counts the pedestrians on a nearby crossing. The operator who is going to repair it needs to
know where the streetlight is: that is the point. The analyst who looks at the data needs to know which crossing it is
about: that is the zone. They are two questions, asked by different people, and their answers change for different
reasons. The point is updated when its access changes. The geometry of the zone is never modified: if the city decides
to measure another site, another zone is created. An ETSI report on buildings (GR CIM 051) makes the same distinction,
with a sensor located in a room that measures the humidity of the whole dwelling.

The shape does not tell them apart: a point can be an area, such as a rooftop, and a zone can be as small as a crossing
or as large as a district.

Three other questions also have a geographic answer and are easy to confuse with these two. They are about the devices
and about the assets, which are the elements of the city, such as the streetlight itself. They already have their
property in the NGSI-LD core context, its common vocabulary, and are used as they are. The following table shows the
five:

| No. | Question | What answers it | In NGSI-LD |
|---|---|---|---|
| 1 | Where is the device or the asset installed, that is, where does the operator go? | `ServicePoint` | Entity |
| 2 | What is the exact position of the asset? | `Streetlight.location`, `Camera.location`… | Property of the asset |
| 3 | What does the asset serve? | `Streetlight.operationSpace`… | Property of the asset |
| 4 | What does the device see? | `Camera.observationSpace`… | Property of the device |
| 5 | Which site is the data about? | `ServiceZone` or, for a flow across a line, `CountingLine` | Entity, which each series points to |

![A streetlight with a camera: five questions about the scene and the entities involved](../../ServicePoint/resources/concepts.png)

The streetlight is a `Streetlight` entity, and the camera, one with two types, `Device` and `Camera`. The point, at the
base of the pole, has the streetlight in `ServicePoint.hasAsset` and the camera in `ServicePoint.hasDevice`. Each series
of counts is an `ItemFlowObserved` entity, and its `refServiceZone` points to the zone of the crossing. It is the most
common case, written in full in [example 19](EXAMPLES.md#19-a-camera-on-a-streetlight-counts-on-a-crossing).

Two frequent confusions:

- **The area an asset serves is not a zone.** What a streetlight lights is its `operationSpace` as long as nobody
  measures anything there. If a light meter starts measuring the illuminance, there is data about that site and its zone
  is needed. The same goes for a pedestrian crossing, a garden or a road segment of an inventory: its site gets a zone
  only when someone wants data about what happens there ([section 5.3](#53-a-site-that-is-already-in-an-inventory)). The
  `areaServed` attribute of Smart Data Models does not serve either: it is free text, which cannot be queried
  geographically.
- **The position of the asset is not that of the point**, although they nearly always coincide. They differ when the
  asset moves, such as a camera on a bus, whose point is the depot, and when the point is an area, such as a rooftop
  with several devices.

### 1.2 What they give

The following table shows what a city gains, which entity gives it and where it is explained: first what improves the
data, then what helps the operation and finally what makes management easier. It holds for any service, and no existing
data model changes its meaning.

| Contribution | What it allows | Given by | Where |
|---|---|---|---|
| **Continuity of the data** (*data stitching*) | Reading the history of a place for decades as one, even if the devices, the companies and the technologies change | The zone, for sites, and the point, for assets | [6.1](#61-the-data-goes-on-even-if-the-devices-change) |
| **Exact answers by site** | Getting every series of a site, and only those | The zone | [Zone guide, 8](USAGE.md#8-why-an-entity-and-not-a-geometry) |
| **Comparison between devices and over time** | Contrasting two devices or two companies at the same site, at once or years apart, because the zone never changes shape | The zone | [5.1](#51-six-rules) |
| **Composed data** | Computing the occupancy of a park from the counts at its accesses | The zone | [7](#7-the-cases) |
| **Data without a device** | Treating a camera, a satellite, a manual count or a mobile operator in the same way | The zone | [7](#7-the-cases) |
| **Traceability** | Knowing where the device that measured a value years ago was, and which one replaced it | The point | [6.2](#62-backwards-and-forwards-traceability-and-impact) |
| **Impact of a change** | Knowing, before digging up a corner, which devices are removed and which sites are left without data | Both | [6.2](#62-backwards-and-forwards-traceability-and-impact) |
| **No wasted visits** | Knowing before leaving how to get there, at what times and whether keys, permits or a lifting platform are needed | The point and, to go to the site, the zone | [4](#4-floor-and-access) |
| **One place shared by every service** | Seeing at once what lighting, mobility or environment have there, and combining the noise and the footfall of a square | Both | [Point guide, 8](../../ServicePoint/resources/USAGE.md#8-why-an-entity-and-not-something-simpler) and [zone guide, 8](USAGE.md#8-why-an-entity-and-not-a-geometry) |
| **Contract compliance** | Evaluating service level agreements (SLA) by place and by site, even if the devices are replaced | Both | [6.3](#63-contract-compliance) |
| **The city decides what is measured and where** | Defining sites and places without depending on a device or a company: if the contract changes, they are still the same | Both | [Point guide, 4](../../ServicePoint/resources/USAGE.md#4-creating-a-point) and [zone guide, 3](USAGE.md#3-from-the-definition-to-the-data) |
| **Planning** | Registering places and sites before there are devices | Both | Section 1 of each guide |
| **One change, one write** | Renaming a site without rewriting any of its series | The zone | [Zone guide, 8](USAGE.md#8-why-an-entity-and-not-a-geometry) |
| **Identifiers without a central registry** | Registering a place or a site without asking anyone for a code | Both | [Point guide, 3](../../ServicePoint/resources/USAGE.md#3-identifier) and [zone guide, 2](USAGE.md#2-identifier) |
| **Coexistence with inventories** | Loading the points from the existing ones and keeping their code | The point | [Point guide, 8](../../ServicePoint/resources/USAGE.md#8-why-an-entity-and-not-something-simpler) |

### 1.3 Assets and series

An **asset** is any element of the city, physical or digital, that the platform represents with an entity: a
streetlight, a waste container, a measuring device. When there may be doubt, attributes are written with their entity in
front, such as `ServicePoint.location`, because the same name appears in several of them. The server that stores the
entities and answers the queries is the *broker*.

A **series** is an entity that holds the values of one piece of data over time, such as the pedestrians that enter a
crossing, counted by a camera. Each new value updates it, and the NGSI-LD temporal API keeps the previous ones. Its data
models usually end in `Observed`.

There is one series per feature of interest, which is what the data is about (a site, a line or an asset), per source
and per thing measured. Each device has its own series. If it is replaced, the new one starts its own, even if it is of
the same model, and the history of the site is not cut: the zone joins those of both. That way it is always known who
measured each value, and the two devices can coexist during the changeover. Adjusting the camera or updating its
software, on the other hand, opens no series: it is the same device looking at the same site, and the change stays in
the history of the device.

There are two exceptions. If the source is a group, such as the analysers of a station or the buses that take turns
along a street, the series belongs to the group and each value says which device measured it. And the data an asset
stores, such as the filling level of a container, stays in the asset even if its sensor is replaced.

Why not a single series per site that outlives all its devices? Because it would mix, without warning, values that may
not be comparable, it would make it harder for two devices to measure at once, and it would still not join the different
data of one site, such as the flow and the occupancy. It is better for each device to have its own and to join them
through the zone.

## 2. How they fit with what already exists

### 2.1 Smart Data Models

The proposal does not start from scratch: it completes what NGSI-LD and Smart Data Models already have. It adds the
minimum: two data models, `ServicePoint` and `ServiceZone`, and one attribute in those of the series, `refServiceZone`,
with which each series says which zone its data is about. Since they serve any service, the two data models are proposed
in `CROSSSECTOR`, the domain common to all sectors.

The `refServiceZone` attribute is optional: the data model of the series accepts it but does not require it. That way,
existing series stay valid without it, and those that are not about a site, such as the energy a heat pump consumes, do
not have to carry it. Only the rules of this proposal ask for it, and only in new series with data about a site
([section 5.1](#51-six-rules)). If the data model of one of them does not define it yet, the series carries it as an
additional attribute, which NGSI-LD allows.

Today Smart Data Models says which site a piece of data is about in three ways: with a domain relationship, such as
`refPointOfInterest` or `refRoadSegment`; only with the `location`, as `WeatherObserved` does; or by keeping it in the
site itself, as `ParkingSpot.status` does. The zone adds a fourth one that serves any domain and touches none of the
others.

What is new is what the `location` of a new series with a zone says: the site the data is about, while in many current
series it is the position of the device ([section 5.1](#51-six-rules)). Existing relationships keep their meaning, and
the applications that only read the existing series go on working as before.

The examples use other pieces that are proposed separately: `CountingLine`, the line a flow crosses,
`ZoneOccupancyObserved`, `refCountingLine`, `countingDirection`, `compositionType` and `refParts`.

How each entity relates to the terms of NGSI-LD and to the precedents of other sectors is in its guide: [the
point](../../ServicePoint/resources/USAGE.md#9-precedents-and-equivalents) and [the
zone](USAGE.md#9-the-terms-of-ngsi-ld-and-the-work-of-etsi).

### 2.2 Observation ontologies

The following table shows the correspondence with SOSA/SSN, of the W3C and the OGC, and SAREF, of ETSI. It is a
correspondence of terms, not of structure: there each value is an observation, while in NGSI-LD the series keeps the
current value and the temporal API the previous ones.

| NGSI-LD and Smart Data Models | SOSA/SSN | SAREF 4.1.1 |
|---|---|---|
| `ServiceZone`, `CountingLine` and an asset, for the data it stores | `sosa:FeatureOfInterest` | `saref:FeatureOfInterest` |
| Each value of a series, with its time window | `sosa:Observation` | `saref:Observation` |
| `refServiceZone`, `refCountingLine` | `sosa:hasFeatureOfInterest` | `saref:observes`, which links both the feature of interest and what is measured |
| Measured attribute, such as `intensity` | `sosa:observedProperty` | `saref:observes`, to a `saref:Property` |
| Value and its `unitCode` | `sosa:hasSimpleResult` or, with its unit, `sosa:hasResult` | `saref:hasResult`, with `saref:hasValue` and `saref:isMeasuredIn` |
| `observedAt` of the value | `sosa:resultTime` | `saref:hasResultTime` |
| Window (`dateObservedFrom`, `dateObservedTo`) | `sosa:phenomenonTime` | `saref:hasPhenomenonTime` |
| `refDevice` of a series | `sosa:madeBySensor` | `saref:madeBy` |
| `Device` | `sosa:Sensor` | `saref:Device`, `saref:Sensor` |
| Asset that holds devices | `sosa:Platform` | Only in SAREF4AGRI, `sosa:Platform` |
| `refDevice` of an asset that carries the device | `sosa:hosts` | Only in SAREF4AGRI, `sosa:hosts` |
| `ServicePoint` | No class of its own: the place of an `ssn:Deployment` | `s4agri:isDeployedAtSpace` and, only approximately, `s4city:Facility`, which may also be a piece of equipment |
| Each device in the history of `hasDevice` | `ssn:Deployment` | `s4agri:Deployment` |

`ServiceZone.location` corresponds to `geo:hasGeometry` of GeoSPARQL, and the checks between zones ([zone guide, section
4](USAGE.md#4-checks-when-a-zone-is-created)), to `geo:sfEquals`, `geo:sfOverlaps`, `geo:sfWithin` and `geo:sfContains`.
`hasAsset` has no equivalent: the point is the place, not what holds the asset, so it is not `sosa:hosts`.

### 2.3 OGC standards

The OGC, the organization of geospatial standards, has similar concepts, with differences that matter:

- `FeatureOfInterest`, of SensorThings 1.1 (OGC 18-088), resembles the zone, but by default it comes from the location
  of the device and follows it if it moves, and it has no status or life cycle.
- `HistoricalLocation`, also of SensorThings, says where a device has been; the point, which devices a place has had.
- The *sampling feature* of OGC API – Connected Systems (OGC 23-001) belongs to a system, so it does not outlive a
  change of device; the zone does.
- The `Deployment` of Connected Systems is of some systems, with a purpose and a period; the point outlives them.

## 3. Why two entities

That other sectors already give an identity to the place does not prove that an entity is needed here. The criterion is
this: something deserves to be an entity when it outlives what it relates to, when several entities share it, when it
has attributes that change or when others have to point to it. If the geometry belongs to a single entity, a property is
enough, such as the area a streetlight lights. The point meets the criterion because it outlives the devices and the
supports that pass through it. The zone, also because many series share it.

The proof is in what can and cannot be done without them. Each guide compares its entity with the alternatives, first by
what they allow and then by what each question costs: [the
point](../../ServicePoint/resources/USAGE.md#8-why-an-entity-and-not-something-simpler), against positions, supports,
external codes and one inventory per service; and [the zone](USAGE.md#8-why-an-entity-and-not-a-geometry), against
copied geometries, external codes and domain relationships.

The real cost is keeping the catalogue: registering each point and each zone, and updating the point at each
replacement. For the points it is the work each service does today on its own, done once for all of them. For the zones
it is new work, once per site.

## 4. Floor and access

**Floor.** Geometries are flat, because height belongs to the device: a camera at 6 m and a sensor at ground level share
one streetlight, and each keeps its own. The exception is stacked places. Two identical classrooms, one above the other,
would give the same zone, and their sensors, the same point. The height of the sensor does not solve it, because it says
where the sensor is and not which floor the data is about. That is what `levelIndex` is for: 0 at street level, positive
above and negative below. It is an index, not the name of the floor, which may change, or its elevation, which is seldom
known. It follows the criterion of GTFS, the public transport format, although here only with integers.

In buildings and stations it is set from the first day, even if only one floor is measured, and also at street level,
with 0. A zone without a level and another with level 0 are different, and filtering by level 0 only returns the second.
If a place was registered without a level and another floor comes later, what existed stays as it was, with its floor
noted in its description, and only what is new carries a level.

**Access.** Many visits fail because of arriving at the wrong time or without what is needed. Three attributes prevent
it:

- `openingHoursSpecification`: the days and hours when it can be entered, with the structure other data models already
  use.
- `accessRequirement`: what has to be arranged, as a list. The table below gives the usual values, and others are
  allowed.
- `accessInstruction`: everything else, as free text, such as whom to ask for the key. Never codes or passwords, because
  every service reads it, and the platform decides who can see it.

| Value of `accessRequirement` | When it is needed |
|---|---|
| `key` | The place is behind a lock, such as the hatch of a streetlight or the door of a rooftop |
| `permit` | The owner of the building or of the land has to authorize each visit |
| `escort` | Someone sent by the owner has to accompany the operator, as in a substation or a hospital |
| `ladder` | The device is within reach of a ladder |
| `liftingPlatform` | The device is higher, as on a streetlight or a facade |
| `crane` | The device or its support is heavy or very high, as on a motorway gantry |
| `laneClosure`, `roadClosure` | A lane, or the whole road, has to be closed |
| `workAtHeightCertification` | The work is done at a height that requires certified staff |
| `confinedSpaceCertification` | The place is a confined space, such as a sewer or a manhole |

The access of the point and that of the zone are independent. A camera on an overpass that watches the railway tracks is
inspected without a permit; entering the tracks takes an authorization.

## 5. The rules

### 5.1 Six rules

The six rules of the following table solve every case analysed. If a new one did not fit, they would have to be
reviewed, not given an exception.

| Rule | Statement | Example |
|---|---|---|
| R1 | Every installed piece is reached from a point, directly or through the asset it moves with. A moving asset is at the point of its base | The camera on a streetlight is listed at the point of the streetlight. The camera of a bus is listed in the bus, and the bus, at the point of its depot |
| R2 | Each series has one feature of interest (a site, a line or the asset itself), one source (a device, a group of devices or the platform that computes it) and one piece of data, the one its data model defines | A camera that counts on a crossing and on a sidewalk gives different series; the device that replaces it opens others |
| R3 | The data that describes an asset goes in the asset, or in the record that Smart Data Models links to it; that of what happens at a site, in a series with its zone | The filling level goes in the container; the footfall, in a series |
| R4 | The data of what happens at a site carries its zone, also if the site coincides with the point or with an element of an inventory | The people waiting at a bus shelter; the pedestrians of a crossing of the inventory |
| R5 | The zone is defined by whoever needs the data, and its geometry does not change. Without data no zone is needed | If the sidewalk is widened, it is another zone: more people fit in it and the data is not comparable |
| R6 | The series carries the geometry of its zone in its `location`; the name and the status are read from the zone | Searches by area find the series, and renaming the site means writing only in the zone |

The six are mandatory. R4 and R6, only for new series: one that already exists can add its `refServiceZone` and keep its
`location`. R6 does not bring back the problems of a copied geometry, because the relationship identifies the site and
the copy only serves to search by area. Nor does it go out of date, since the geometry of a zone does not change; the
name and the status do change, and that is why they are read from it. A series of a line carries, in the same way, the
geometry of the line.

Carrying `refServiceZone` is not enough to know what the `location` of a series is: in new ones it is that of the site,
but in many of the current ones it is that of the device, and one of these can add the relationship without changing it.
Whoever needs the geometry of the site has to read it from the zone.

It follows from R1 that a device that cannot be reached from any point is not installed: it is in the warehouse, in the
workshop or not registered.

Also mandatory are the attributes marked as such, the identifier of the zone, the checks when registering, the rules of
the relationships, the way of writing the history and a broker with the temporal API, which NGSI-LD leaves as optional;
without them, two platforms would store the same thing in different ways. The S2 cell as the identifier of the point and
who does each task are recommendations, as long as the zone is defined or validated by whoever needs the data.

### 5.2 The most debated one: a zone even if it coincides with the point

R4 seems to create one entity too many. It might be enough to say that "a series without a zone is about the site of its
point", but then the data of one site would be written in two ways: that of the camera across the street, with a zone,
and that of the sensor in the shelter, without one. Each query would go from one request to three (the series with a
zone, the points of the place with their devices and the series of these without a zone), and every application would
have to know the exception. Nor are they the same thing: the point can be redefined, and the zone cannot. Besides, they
seldom coincide, because the point has to be precise enough to find the device: a buried probe needs one at its exact
position, and its zone is the whole irrigation sector. They only coincide at small sites, such as the shelter, where the
device is seen on arrival.

### 5.3 A site that is already in an inventory

A pedestrian crossing can be an element of the inventory and, at the same time, a site that someone measures. What the
data describes decides it. The state of the paint is of the crossing and goes in it. How many pedestrians cross it is
something that happens there, and goes in a series with its zone. When in doubt, just ask whether the data would make
sense without the element: the moisture of a flower bed disappears with it, but people cross even if the paint is
erased. And if the platform does not have the element, the data is about the site and carries its zone.

The crossing should not be a `ServiceZone` as well, either with two types or with `allOf`. An entity carries several
types when they describe the same thing, such as `Device` and `Camera`, and here they are two: the crossing keeps the
identifier of the inventory and its drawing can be corrected, while the zone does not change and may not coincide with
it, for instance if the people waiting on the sidewalk are counted too. Besides, `status` would mean two things. Whoever
wants to go from one to the other without searching the map can add a `refAsset` in the zone, which is not part of the
data model and is not the `hasAsset` of the point.

## 6. What happens over time

### 6.1 The data goes on even if the devices change

*Data stitching* is the main contribution, and it is solved with relationships only. The following table shows what
joins each piece of data.

| Data | Example | What joins it |
|---|---|---|
| Of a site | The pedestrians of a sidewalk, counted by three successive devices | The zone |
| Of a site other than the point | The visibility of a motorway, measured from a rooftop | The zone of the motorway, not the rooftop |
| Of an asset that is replaced at the same place | The filling level of a corner whose container is changed | The point: its history gives the containers and the dates of each one |
| Of an asset whose sensor is changed | The filling level of a container | The container: there is nothing to join |
| Which device was there in each period | The camera installed from 2027 to 2032 | The point |

To read the history of a site as one, the series of its zone are requested, with a single request to the temporal API,
and those that measure the same thing (the same type and the same descriptors, such as the class of object, the
direction or the window) and do not overlap are chained. The result is a single graph of the site, not one per device.
At each joint, `refDevice` says which device ends and which one starts, and whoever analyses the data decides whether
the values need an adjustment. A period without a device is seen as a gap, which is not filled in. Joining through the
point, as with the container, takes two requests: its history and that of the containers, cut to the period of each one.

That two series are about the same site does not mean that they can be added up. If a camera and a lidar count at once
on the same crossing, their series are compared; adding them would count each pedestrian twice.

![Fifteen years of a stretch with three successive cameras: the point tells which camera was there, the zone gathers the 9 series of the stretch, and with copied geometry (A0) 45 mixed series arrive](../../ServicePoint/resources/continuity.png)

A0, in the figure, is the copied geometry, one of the [alternatives to the
zone](USAGE.md#8-why-an-entity-and-not-a-geometry).

### 6.2 Backwards and forwards: traceability and impact

**Backwards.** An air quality series has a peak three years ago, and someone has to know whether it is reliable. The
value says which device measured it, and the history of the points, where it was that day, what it had around it and
which one replaced it. With that, the data can be validated, corrected at its source, or whoever is responsible can be
held accountable.

**Forwards.** Before digging up a corner, one has to know who is affected. Identifiers are followed: from the point to
its devices, from each device to its series, through their `refDevice` or, if the devices keep changing, through that of
each value, and from each series to its zone. The only geographic question is who is left in the dark by a streetlight,
and its `operationSpace` answers it.

### 6.3 Contract compliance

A city contracts data about some sites and devices at some places, with agreements on their availability, their
deadlines or their quality. If it is measured device by device, the count starts from zero at each replacement, and a
site left without a device disappears from the list instead of counting as a breach. With the two entities, what remains
is measured. This is what can be evaluated, and where it comes from.

| What is evaluated | Where it comes from |
|---|---|
| Availability of the data of a site | The gaps in the series of its zone, whatever the device |
| Contracted sites that still have no data | The zones without series with recent values, also the `planned` ones |
| Time to replace a removed device | The dates of `hasDevice`: from when one leaves until the next one enters |
| Quality of the measurement | The series of the contracted device and those of a reference one, on the same zone |
| Who was responsible for a piece of data | The `refDevice` of the series and the contract of that device; if there is no device, its `dataProvider` |

The contract and its conditions are other entities, which this model does not define; they are linked with an additional
attribute, from the devices and, if the data of a site is contracted, also from its zone. That way, a contracted site
that never had a device, or whose data does not come from any, is not left without a contract. Repair times come from
the maintenance record: a broken device that is still installed leaves a gap in its series, not in the point.

### 6.4 Each change touches only one of the two

This is what is written at each change.

| What happens | In the point and in the assets | In the zone and in the series |
|---|---|---|
| The device is replaced | `hasDevice`, with the date | New series on the same zone |
| The device is moved | `hasDevice` of the point it leaves and of the one it goes to | Nothing, if it still measures the same site |
| It is turned to measure another site | Nothing | New series on another zone |
| The access improves | Its access attributes | Nothing |
| The site is redefined, such as a sidewalk that is widened | Nothing | New zone, and the previous one, `inactive`; new series |
| A container is replaced and its sensor is reused | `hasAsset` of the point and `refDevice` of the two containers | Nothing: each container keeps its filling level |
| The sensor of a container is changed | `refDevice` of the container; in the point, nothing | Nothing: the data stays in the container |
| A container goes to another corner with its sensor | `hasAsset` of the two points | Nothing: the data stays in the container |

What happens when a site is redefined, or recovers a geometry it had before, is in the [zone guide, section
5](USAGE.md#5-when-the-site-changes).

## 7. The cases

Knowing what to write comes down to answering two questions separately: how the device is reached and what the data is
about. The figure shows four cases in plan, and the table gathers them all.

![Four cases in plan: remote measurement, a site that coincides with the point, a device with two pieces and a moving device](cases.png)

In brackets, the [example](EXAMPLES.md) that develops each case. The most common one is
[19](EXAMPLES.md#19-a-camera-on-a-streetlight-counts-on-a-crossing).

| Case | Example | How the device is reached | Where the data goes |
|---|---|---|---|
| Data of the asset ([1](EXAMPLES.md#1-the-data-is-about-an-asset)) | Filling level of a container; battery of a sensor | `WasteContainer.refDevice`; the container, in the `hasAsset` of the point of the corner | In the container (`fillingLevel`) or in the sensor (`batteryLevel`). No zone |
| Moving device ([2](EXAMPLES.md#2-a-device-on-a-vehicle)) | NO₂ analyser on a bus | `Vehicle.refDevice`; the bus, in the `hasAsset` of the point of the depot | One series per street segment, not per bus, with the analyser in each value. If an analyser is changed, the series goes on. That of the bus itself, in the `Vehicle` |
| Device with two pieces ([3](EXAMPLES.md#3-a-device-with-pieces-in-two-places)) | Emitter on a rooftop and reflector on a facade 400 m away | `hasDevice` of the two points | One series, with the zone of the stretch the beam crosses |
| Several devices, one series ([4](EXAMPLES.md#4-several-devices-feed-the-same-series)) | Air quality station with one analyser per pollutant | `hasDevice` of the point of the station | One series with all of them in `refDevice`, and each value with its own. If the data model only accepts one, as `AirQualityObserved` does today, one series per device on the same zone |
| Two sources of one piece of data of an asset ([5](EXAMPLES.md#5-two-devices-give-the-same-data-of-an-asset-at-once)) | Parking spot monitored by a camera and by a sensor in the ground | `hasDevice` of the point of each one | In `ParkingSpot.status`, two values told apart by `datasetId`; the one without it is read by default. Each one carries its `type`: the standard allows omitting it, but some brokers need it. At a site they would be two series, because their windows and classes are usually different |
| Moving device that reads elements ([6](EXAMPLES.md#6-combining-the-answers-a-patrol-car-that-reads-parking-spots)) | Patrol car that looks at which spots are taken | `Vehicle.refDevice`; the car, in the `hasAsset` of the point of its base | In each spot, with the camera in the value. No zone |
| One device, several sites ([7](EXAMPLES.md#7-one-device-several-sites)) | Camera that counts on a crossing and on a sidewalk | `hasDevice` of the point of its support | One series per site, each with its zone |
| Several devices, one site ([8](EXAMPLES.md#8-several-devices-one-site)) | Two rain gauges over the same catchment | `hasDevice` of the point of each one | Two series with the same zone, which are compared that way |
| Crossing a line ([9](EXAMPLES.md#9-crossing-a-line)) | Bicycle counter on a cycle lane | `hasDevice` of the point of its support | One series per direction, with `refCountingLine` |
| Stacked sites ([10](EXAMPLES.md#10-stacked-sites)) | CO₂ sensors in two classrooms, one above the other | `hasDevice` of the point of each sensor | One series per classroom. Points and zones carry `levelIndex`. Several sensors at different heights at one site are not levels |
| Site that is redefined ([11](EXAMPLES.md#11-the-site-is-redefined)) | A sidewalk that is widened | No changes | New series with the new zone |
| Composed site ([12](EXAMPLES.md#12-a-site-composed-of-others)) | Occupancy of a park with four accesses | `hasDevice` of the point of each counter | One computed series, entries minus exits, with the zone of the park. No device sees the whole park, so it lists the four lines in `refParts` instead of a device |
| Site with separate parts ([13](EXAMPLES.md#13-one-piece-of-data-about-a-site-with-separate-parts)) | One probe for an irrigation sector with two flower beds | `hasDevice` of a point at the exact position of the probe | One series and one zone with the two polygons, because there is a single piece of data. With one probe per flower bed they would be two zones; if the flower bed is already a `FlowerBed`, the data is its own, without a zone |
| No device ([14](EXAMPLES.md#14-data-without-a-device)) | Satellite, manual count, model or mobile operator | There is no point | Series with its zone and its provenance (`dataProvider`, `source`), without `refDevice` |
| Data of the asset in a linked record ([15](EXAMPLES.md#15-the-data-of-an-asset-goes-in-a-linked-record)) | Energy of a heat pump | `hasDevice` of the point of the electrical cabinet, with the meter | In `ThreePhaseAcMeasurement`, which points to the pump with `refTargetDevice` even if the meter is changed. No zone |
| Element that stores its state ([16](EXAMPLES.md#16-a-parking-spot-monitored-by-a-camera)) | Parking spot monitored by a camera | `hasDevice` of the point of the camera | In `ParkingSpot.status`. No zone: a series would store the same thing twice. The spot is not a kind of zone, because it can be repainted wider and still be the same one. The NGSI-LD standard has a similar case (TS 104 175, C.2.3), with `providedBy` instead of `refDevice` |
| Area served by an asset ([17](EXAMPLES.md#17-the-area-an-asset-serves)) | What a streetlight lights | The streetlight, in the `hasAsset` of the point | There is no data: it is `operationSpace` |
| Site that is already in an inventory ([18](EXAMPLES.md#18-the-site-is-also-an-element-of-an-inventory)) | Pedestrians of a crossing of the road inventory | `hasDevice` of the point of the camera | Series with the zone of the crossing. Smart Data Models has no data model for a pedestrian crossing; the inventory uses a type of its own |
| Remote measurement ([19](EXAMPLES.md#19-a-camera-on-a-streetlight-counts-on-a-crossing)) | Camera on a streetlight that counts on a crossing; visibility meter on a rooftop that looks at a motorway | `hasDevice` of the point of the streetlight or of the rooftop. Not in `Streetlight.refDevice`: it neither monitors it nor moves with it | Series with the zone of the crossing or of the motorway section |
| The site coincides with the point ([20](EXAMPLES.md#20-the-site-coincides-with-the-point)) | Sensor that counts the people waiting at a bus shelter | `hasDevice` of the point of the shelter | Series with the zone of the waiting area. If the sensor is moved to a pole across the street, the series does not change |
| The device is replaced ([21](EXAMPLES.md#21-the-device-is-replaced)) | A lidar of another company instead of the camera | `hasDevice` of the same point, with the date | New series on the same zone |
| Measurement inside a larger site ([10](EXAMPLES.md#10-stacked-sites) and [13](EXAMPLES.md#13-one-piece-of-data-about-a-site-with-separate-parts)) | CO₂ sensor in a classroom; probe in a flower bed | `hasDevice` of a point at its exact position | Series with the zone of the classroom or of the sector |

## 8. Step by step

From an empty city to a device that is replaced, this is what is written, in order:

1. **The place is registered.** The technical staff creates the point, `active`, with its position and its access.
2. **The site is defined.** The manager of the service creates the zone, `planned`, with its geometry and the identifier
   computed from it.
3. **The asset is installed**, such as the streetlight. It enters the `hasAsset` of the point.
4. **The device is installed.** It enters the `hasDevice` of the point, with the date of the work, and someone says
   which zone or which line each of its outputs goes to.
5. **The data arrives.** Each series carries its `refDevice`, its `refServiceZone` and, in its `location`, the geometry
   of the zone. With its first series, a validated zone becomes `active`.
6. **The device is replaced.** The new list of `hasDevice` is written, with the date, and the new device opens its own
   series on the same zone. The zone and the earlier series are not touched.
7. **The site is redefined.** A new zone is created, the previous one becomes `inactive`, and the new series refer to
   the new one.

The entities are written in full in [example 19](EXAMPLES.md#19-a-camera-on-a-streetlight-counts-on-a-crossing), and
[example 21](EXAMPLES.md#21-the-device-is-replaced) gives what is written in each one at the replacement.
