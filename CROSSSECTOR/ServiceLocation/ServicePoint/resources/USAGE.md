# ServicePoint: purpose, usage and design rationale

The schema says what each attribute is. This note explains what `ServicePoint` is for, how it is meant to be used with
the other Smart Data Models and why it is designed this way. Its companion in the same subject,
[`ServiceZone`](../../ServiceZone/resources/USAGE.md), answers a different question about the same data: which site
the data is about.

**If you only want to know what to write in your case, go to the [worked
examples](../../ServiceZone/resources/EXAMPLES.md)**: 20 situations, from a camera on a streetlight to a vehicle that
measures while it moves, with the points, devices, assets and series of each one.

## 1. What it is for

A platform that runs the services of a city installs devices on streetlights, facades, rooftops and vehicles, and
replaces them every few years: a camera breaks, a sensor reaches the end of its life, a better technology arrives. The
place where a device is installed outlives the device. A `ServicePoint` is the record of that place: where the
physical assets or devices that deliver a service are located, which is where an operator goes to install, inspect or
replace them. The base of a streetlight, a rooftop and the depot of a fleet of vehicles are service points.

The following table shows what a platform does with it:

| Use | How |
|---|---|
| **Field work**: where to go, when and what to arrange | `ServicePoint.location` and the identifier, built from a Plus Code, take the operator to the point; `ServicePoint.openingHoursSpecification`, `ServicePoint.accessRequirement` and `ServicePoint.accessInstruction` say when it can be accessed and what is needed (section 2) |
| **Inventory** of what is installed at a place | `ServicePoint.hasDevice` lists the devices installed now, and `ServicePoint.hasAsset` the other assets, such as the streetlight itself |
| **History** of a place: which devices and assets it has hosted, and when | The temporal history of `ServicePoint.hasDevice` and `ServicePoint.hasAsset`, in one request |
| **Continuity** of the data of an asset that is replaced at the same place | The history of `ServicePoint.hasAsset`: the assets the point has had, each one read in its interval (section 4) |
| **Impact** of an intervention: which series stop, and about which sites, if a streetlight is removed | `ServicePoint.hasDevice` gives the devices of the point, and their observation series give the sites that lose data |
| **Planning**: where to install a new device | The `active` points near a position, among which whoever delivers the service chooses |
| **Governance**: devices are installed only at agreed places | `ServicePoint.status`: a point can be proposed as `planned`, and devices are installed only at `active` points |

It is not tied to a sector. Lighting, environment, mobility, waste and water services install their devices in the
same way, and an operator needs the same things to reach them. Nor does a point belong to a service: several may share
it, such as lighting and mobility on a streetlight with a camera, and which ones use it follows from its devices and
assets.

## 2. How to use it

### The point and the other geographic answers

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
usual. `location`, `operationSpace` and `observationSpace` are not proposed here: they already exist in the NGSI-LD
core context. **An observation series**, or series for short, is an entity that holds the values of one piece of data
over time, such as the pedestrians a camera counts on a crossing in one direction. Each new value updates the entity,
and the NGSI-LD temporal API keeps the previous ones. The data models of these entities usually end in `Observed`,
such as `ItemFlowObserved` or `WeatherObserved`.

A simple scene shows the five answers. A streetlight carries a people counting camera; the camera is an entity of
types `Device` and `Camera`. Both are at the service point of the base of the streetlight, which is where an operator
would go to inspect either of them; the point has the streetlight in `ServicePoint.hasAsset` and the camera in
`ServicePoint.hasDevice`. `Streetlight.location` says where the streetlight is, and
`Streetlight.operationSpace`, the area it lights. The camera sees a sector of the street, `Camera.observationSpace`,
and counts the pedestrians on a crossing; each series of that count refers to the zone of the crossing
(`ItemFlowObserved.refServiceZone`), because that is the site the data is about.

The following figure shows the scene, with each answer numbered in the order of the table above, and the entities
that take part in it:

![A streetlight with a camera: five questions about the scene and the entities involved](concepts.png)

`ServicePoint.location` and the `location` of the asset usually coincide, or nearly. They differ in two cases: when
the asset moves, because the point of a camera on a vehicle is the depot where the vehicle is serviced, and when the
point is an area, such as a rooftop with several devices, whose point is the access to the rooftop while each device
keeps its own position.

**The point is flat: height belongs to the assets.** A camera at 6 m and a sensor at ground level share the point of
the same streetlight, and each one records its own height, as a streetlight does with its lantern
(`Streetlight.lanternHeight`). The exception is a place with points on several floors, such as the electrical cabinets
of a building: each point carries its level, `ServicePoint.levelIndex`, with the same meaning as in the zone (0 at
street level, positive above and negative below, as in GTFS).

### Access to the point

Many visits fail because the operator arrives at the wrong time or without what the point needs: the building is
closed, the key is somewhere else, or the device is at a height that needs a lifting platform and certified staff.
Three optional attributes of `ServicePoint` record this, each with its own use:

| Attribute | What it says | Example |
|---|---|---|
| `openingHoursSpecification` | Days and hours when operators can access the point, with the structure that other Smart Data Models already use (schema.org) | The rooftop of a municipal building, from Monday to Friday, from 08:00 to 15:00 |
| `accessRequirement` | What has to be arranged before going, as a list | `["key", "liftingPlatform", "workAtHeightCertification"]` |
| `accessInstruction` | Free-text instructions for what does not fit in the other two | "Ask the concierge at the main entrance; the hatch is behind the electrical cabinet" |

The following table gives the common values of `ServicePoint.accessRequirement`, of four kinds. They cover the usual
cases, and other values may be used when none of them fits:

| Kind | Value | When it is needed |
|---|---|---|
| Credentials | `key` | The point is behind a lock, such as the hatch of a streetlight or the door of a rooftop |
| | `permit` | The owner of the building or of the land has to authorize each visit |
| | `escort` | Someone of the owner has to accompany the operator, as in a substation or a hospital |
| Equipment | `ladder` | The device is within reach of a ladder |
| | `liftingPlatform` | The device is higher, as on a streetlight or a facade |
| | `crane` | The device or its support is heavy or very high, as on a motorway gantry |
| Traffic measures | `laneClosure` | A lane has to be closed, as when installing on the median or the gantry of a motorway |
| | `roadClosure` | The whole road has to be closed |
| Staff qualification | `workAtHeightCertification` | The work is done at a height that requires certified staff |
| | `confinedSpaceCertification` | The point is in a confined space, such as a sewer or a manhole |

This is the access to the devices. The site the data is about may have a different one, such as a fenced railway
watched from outside, and it is described with the same attributes in its
[`ServiceZone`](../../ServiceZone/resources/USAGE.md#access-to-the-site).

### What goes at a point

The following figure shows the entities around a point and how they relate to the observation series and to the sites
the data is about. The dashed arrow is a relationship that the observation models of other domains, such as
`WeatherObserved` or `NoiseLevelObserved`, do not have yet: today they relate to their site through their own
`location` or, in some models, `refPointOfInterest`, such as `NoiseLevelObserved.refPointOfInterest`.

![Entities and relationships: the point, the device and the asset in the operation layer, the series in the middle and the zone and the counting line in the business layer](entities.png)

- **Devices, through `ServicePoint.hasDevice`.** It lists every device installed at the place, also when it is mounted
  on a fixed asset, such as a camera on a streetlight.
- **Assets, through `ServicePoint.hasAsset`.** A streetlight or a waste container is also at a service point, and the
  point lists it there; the point of a moving asset is its base.
- **Devices that move with an asset, through the `refDevice` of the asset**, which already exists in Smart Data
  Models, such as `WasteContainer.refDevice`. It says which devices monitor the asset or travel on it, such as the
  filling sensor of a container or the camera of a vehicle. If the container is moved to another corner with its
  sensor, only `ServicePoint.hasAsset` changes.
- **Each piece of a device.** An open-path air quality analyser with its emitter on a rooftop and its reflector on a
  facade 400 m away is one `Device` with one series, but the operator has to go to both places. Each piece is at its
  own point, with its own access, and both points list the analyser in `ServicePoint.hasDevice`; each one says in its
  `description` which piece it has.
- **Never the site of the data.** A visibility meter on a rooftop that looks at a motorway is at the point of the
  rooftop, and its series refer to the zone of the motorway section. Who decides where a point or a zone is in
  each case is set out in the six rules of the [`ServiceZone` note](../../ServiceZone/resources/USAGE.md#4-rules).

The following figure shows, in plan, where the point and the zone are in four of the cases those rules solve:

![Four cases in plan: remote measurement, a site that coincides with the point, a device with two pieces and a moving device](../../ServiceZone/resources/cases.png)

## 3. Why an entity, and why a new one

**Devices are replaced and the place stays.** Without points, the only geographic record is the position of each
device. If a streetlight has had three cameras in fifteen years, knowing which ones means searching in time for the
devices near it. In a city centre street, a search within 100 m of a streetlight returns about eight devices, most of
them on the neighbouring streetlights and facades, and nothing tells which ones were on this one. The radius cannot be
made small, because the position recorded when a device is installed can be several metres off between buildings. With
the point, the answer is the history of `ServicePoint.hasDevice`: one request, which costs the same on the first day
and fifteen years later.

**Questions about a place need something to point to.** "Which series stop if this streetlight is removed?" takes two
requests with the point: reading the point, which gives its two devices (`ServicePoint.hasDevice`), and querying the
series of those devices, which give their sites. Without it, it also takes two, a search around the streetlight and
the series of the devices found, but the answer mixes its devices with those of its neighbours, and nothing tells them
apart. With the point, the question is answered by following the links of the knowledge graph, which is how NGSI-LD
organizes the information; a position is left out of it, because no relationship can point to it.

**Some data belongs to the place, not to the device.** How to reach it and whether it may be used belong to the
place, not to the camera: when the devices are replaced, the point stays, with its access and the history of what it
has hosted.

**The place is not the position of an asset.** The `location` of a `Device` or of a `Streetlight` is the position of
that asset, not of the point, and goes away with it. Nor do NGSI-LD or the observation ontologies have the place, as
the next subsection explains: `ServicePoint` adds it and changes none of the existing models.

### Platforms and deployments in the observation ontologies

NGSI-LD has nothing similar to a service point, but the observation ontologies do describe how a device is installed.
SOSA/SSN, of the W3C, and SAREF4AGRI, the extension of the SAREF ontology of ETSI for agriculture (ETSI TS 103 410-6),
use two concepts: the **platform** (`sosa:Platform`), which is what holds the devices, such as a pole, and the
**deployment** (`ssn:Deployment`), which is the fact that a device is installed on it, in SAREF4AGRI with its place
and period. ISO 19156, on observations, has the deployment too, with the example of a sensor attached to a pole.

A service point is the place, and it is neither of the two. If the pole is replaced, the platform is another one and
the point stays, with its access and the history of what it has hosted. That history is the history of its
deployments: **each device that has been in `ServicePoint.hasDevice`, with its dates, is equivalent to a
`Deployment`**. One entity per installation is not needed, because NGSI-LD already keeps the history of each
relationship. Nor is it new to read the data of a site without depending on the device: in SOSA and in SAREF, each
observation says separately which sensor made it and what the data is about.

The following table shows where each property of a deployment comes from, with the example of camera
C-1, installed at the base of a streetlight from March 2027 to March 2032, when camera C-2 replaces it:

| Property of the deployment | Where it comes from | Example |
|---|---|---|
| `ssn:deployedSystem` | The device, in `ServicePoint.hasDevice` | Camera C-1 |
| `ssn:deployedOnPlatform` | The point or, if the device moves with an asset, that asset (`Vehicle.refDevice`) | The point of the base of the streetlight |
| `s4agri:hasDeploymentPeriod` | From the `observedAt` with which the device enters to that of the value that no longer has it | From March 2027 to March 2032 |
| `s4agri:isDeployedAtSpace` | `ServicePoint.location` | The position of the base |

The deployments are obtained from the history of the point, which the temporal API gives; that API is optional in
NGSI-LD.

The service point itself corresponds approximately to `sosa:Platform` and to `saref4city:Facility`, and
`ServicePoint.hasDevice` and `ServicePoint.hasAsset` to `sosa:hosts`; the full correspondence is in section 9 of the
[`ServiceZone` note](../../ServiceZone/resources/USAGE.md#9-alignment-with-sosassn-and-saref).

## 4. Data stitching: what the point does and what the zone does

Data stitching is keeping the continuity of the data of a place when the devices or the assets that produce it are
replaced. The two entities complement each other: the zone stitches the data of a site, and the point does the rest.
The following table shows, for each kind of data, which entity keeps its continuity:

| Data | Example | Its continuity goes through |
|---|---|---|
| Data of a site | Pedestrians on a stretch of sidewalk counted by three successive devices | The zone: every series about the site refers to it |
| Data of a site other than the point | A visibility meter on a rooftop that looks at a motorway | The zone of the motorway section, not the rooftop |
| Data of an asset whose sensor is replaced | Filling level of a container whose sensor is changed | The container: the series goes on in it |
| Data of an asset that is replaced at the same place | Filling level of a corner whose container is replaced | The point: the history of `ServicePoint.hasAsset` gives the containers it has had, each one read in its interval |
| Which device produced each period of the data | The camera that counted the stretch from 2027 to 2030 | The point: the history of `ServicePoint.hasDevice` |

The data of a site is stitched through its zone because every series about a site refers to its zone, also when the
site coincides with the point (rule R4 of the [`ServiceZone` note](../../ServiceZone/resources/USAGE.md#4-rules)).
Over fifteen years with three devices, that is one request: the history of the series that refer to the zone. A
device that measures a site other than its point is no exception: the series of the visibility meter refer to the
zone of the motorway section, not to the rooftop.

The following figure shows what each entity contributes to the history of a stretch of sidewalk over fifteen years,
and what arrives without them: the series of the neighbouring sites, mixed with those of the stretch:

![Fifteen years of a stretch with three successive cameras: the point tells which camera was there, the zone gathers the 9 series of the stretch, and without them 45 mixed series arrive](continuity.png)

The point keeps two jobs. First, it stitches the data of an asset that is replaced at the same place: each container
keeps the series of its own filling, and the filling of the corner over the year is read from the history of
`ServicePoint.hasAsset`, which gives the containers the point has had, and one temporal read per container in its
interval. Second, the history of `ServicePoint.hasDevice` tells which device produced each period of the data of a
site, that is, where each value comes from, which the zone does not say.

`refServiceZone` is optional in the models of the series only so that the existing series stay valid and the
applications that read them go on working as before. It does not open another way to stitch the data of a site: the
data of a site always refers to its zone (rule R4).

### Moving assets

A device on a vehicle is the case where more things change at once: the device may be replaced, and each value is
about a different site. Following rule R1, the point of a moving asset is its base, and a device that moves with it is
reached through the asset. Two buses that measure nitrogen dioxide while they run, whose entities are written in full
in [example 16](../../ServiceZone/resources/EXAMPLES.md#16-a-device-on-a-vehicle), show it. The following table gives
what is written in each situation:

| What happens | What is written |
|---|---|
| The buses have their base in the depot, and each one carries an analyser | `ServicePoint.hasAsset` of the depot lists the buses; `Vehicle.refDevice` of each bus is its analyser. With twenty buses in the depot and the twenty analysers directly in `ServicePoint.hasDevice`, nothing would tell which one is on which bus |
| A bus passes along street segment 45 | One value in the series of segment 45, which refers to its zone; the value carries the analyser that produced it |
| The other bus passes along it | The next value of the same series, with its own analyser: there is one series per segment, not per bus |
| The analyser of a bus is replaced | Only the `Vehicle.refDevice` of that bus |

With that, each question has its answer:

| Question | How it is answered |
|---|---|
| Nitrogen dioxide of segment 45 over the years | The series of its zone, whatever buses and analysers produced it |
| Which analyser produced this value, and on which bus | The `refDevice` of the value, and then the history of `Vehicle.refDevice` |
| Which buses the depot had, and which analyser each one carried at each moment | The history of `ServicePoint.hasAsset` and that of `Vehicle.refDevice` of each bus |
| Data of the bus itself: position, speed, battery | In the `Vehicle` |

The `Vehicle` model of Smart Data Models does not define `refDevice`, but NGSI-LD admits additional attributes, so a
platform can add it, with the name this relationship already has in assets such as `WasteContainer.refDevice`.

## 5. Identifiers

`urn:ngsi-ld:ServicePoint:<PlusCode>`, where `<PlusCode>` is a Plus Code (Open Location Code) with enough digits to
tell neighbouring points apart. The example uses 14 digits, `8CGRC8JP+27C525`, a cell of about 2 × 4 cm at its
latitude (2.2 cm of latitude by 4.1 cm of longitude).

- **A point, the most common case.** The base of a streetlight or an electrical cabinet is a point:
  `ServicePoint.location` is a `Point`, and the identifier is the Plus Code of that position. In the example,
  `8CGRC8JP+27C525` is the Plus Code of the base of the streetlight.
- **An area, less common.** A rooftop with three devices or the depot of a fleet is an area. Its identifier should be
  the Plus Code of its access, the main one if it has several, which is where an operator arrives, and its
  `ServicePoint.location` should preferably be that same access, as a `Point`. It can be the `Polygon` of the area
  when its extent has to be known. If the area is redefined, for instance when a device is added at the other end of
  the rooftop, the identifier does not change.
- **A code that means a place.** What matters is that the operator can reach the point and find the device, and the
  Plus Code takes them there with any map application.
- **Taken once, never changed.** The identifier is computed when the point is created and never changes afterwards,
  like any NGSI-LD identifier. If the access is later improved or moved, the point keeps its identifier, and
  `ServicePoint.location` and `ServicePoint.description` are updated.
- **Points on several floors at the same place**, such as the cabinets of two floors on the same vertical, share the
  Plus Code, which has no height. Each one carries its `ServicePoint.levelIndex`, and the identifier ends with it:
  `urn:ngsi-ld:ServicePoint:8CGRC8JP+27C525:-1` is the point of the basement. Without a level, which is the usual
  case, the identifier is the Plus Code alone.

The Plus Code contains a `+`, which in a URL query string means a space: send it as `%2B`, like any reserved
character (section 8).

## 6. Life cycle and governance

`ServicePoint.status` is `planned`, `active` or `inactive`. A point is never deleted, so that the history of its
devices keeps its meaning: when it is no longer used, it becomes `inactive`.

The points are defined by the technical staff that manages the public space, who know its accesses. Points are the
supply side: the service says which sites it needs data about, as zones, and whoever delivers it chooses which of the
available points to use and which devices to install (see section 6 of the [`ServiceZone`
note](../../ServiceZone/resources/USAGE.md#6-life-cycle-and-governance)). Whoever delivers the service may also
propose points: before installing, they carry out a site survey, in which they visit the planned places and check
whether there is electricity, where to fix the device or how to reach it. The new points that come out of it enter as
`planned`, with their position and photographs, and the technical staff activate them. Either way, operators install
devices only at `active` points.

## 7. From installation to data

1. **The point is defined.** The technical staff that manages the space create it as `active`, with its access, its
   `ServicePoint.location` and, if needed, its access hours, requirements and instructions.
2. **An asset is installed**, such as the streetlight itself or a waste container. It enters `ServicePoint.hasAsset`,
   and the devices that move with it are reached through the `refDevice` of the asset.
3. **A device is installed.** The installer adds it to `ServicePoint.hasDevice`. The device keeps its own
   `Device.location` and its height.
4. **Data arrives.** Each series of the device refers to the site it is about, with its `refServiceZone`, not to the
   point; the data of an asset, such as the filling level of a container, goes in the asset.
5. **The device is replaced**, even by one of another technology. The old device leaves `ServicePoint.hasDevice` and
   the new one enters it; its history keeps both, with their dates, and the series of the site go on referring to the
   same zone.
6. **The asset is replaced** at the same place, such as a broken container. The old one leaves `ServicePoint.hasAsset`
   and the new one enters it; each keeps the series of its own data, and the history of `ServicePoint.hasAsset` joins
   them.
7. **The device is moved** to another streetlight. It leaves the `ServicePoint.hasDevice` of this point and enters
   that of the other one.
8. **The access is improved.** Only the point changes; devices, assets, zones and series do not.
9. **The point is no longer used.** It becomes `inactive`, and its history remains.

## 8. Common queries (NGSI-LD API)

| Question | Query |
|---|---|
| What is installed at this point? | `GET /ngsi-ld/v1/entities/urn:ngsi-ld:ServicePoint:8CGRC8JP%2B27C525?attrs=hasDevice,hasAsset` |
| Which devices and assets has it hosted, and when? | `GET /ngsi-ld/v1/temporal/entities/urn:ngsi-ld:ServicePoint:8CGRC8JP%2B27C525?attrs=hasDevice,hasAsset`, if the platform offers the temporal API |
| At which point is this device installed? | `GET /ngsi-ld/v1/entities?type=ServicePoint&q=hasDevice=="urn:ngsi-ld:Device:camera-0001"` |
| If this point is removed, which series stop, and about which sites? | The devices of the point and those its moving assets carry, and then `GET /ngsi-ld/v1/entities?type=ItemFlowObserved&q=refDevice=="urn:ngsi-ld:Device:camera-0001"`, which gives the series and their zones |
| Active points near a position, to choose where to install | `GET /ngsi-ld/v1/entities?type=ServicePoint&q=status=="active"&georel=near;maxDistance==50&geometry=Point&coordinates=[-3.6643,40.4300]` |

Encode the values of `q`, `id` and `georel` (`"` as `%22`, `+` as `%2B`). Two practices make the history of a point
reliable:

- **Give `ServicePoint.hasDevice`, `ServicePoint.hasAsset` and the `refDevice` of an asset an `observedAt`** with the
  date of the work in the street, which may be earlier than the date it was registered. In NGSI-LD it is the moment an
  attribute became valid, so the history answers what was installed on a given day.
- **Write those links with a partial attribute update** (`PATCH /entities/{id}/attrs`), not by merging the whole
  entity (`PATCH /entities/{id}`), because the standard lets each implementation decide whether the merge of an entity
  is recorded in the temporal history. That history is what tells which devices and assets a place has hosted: a
  streetlight with three successive cameras could show only the last one.
