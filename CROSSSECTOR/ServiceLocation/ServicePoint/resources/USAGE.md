# ServicePoint: purpose and usage

A `ServicePoint` is the place where the devices and other assets that deliver a service are installed: the base of a
streetlight, a rooftop, the corner of a waste container or the depot of a fleet of buses. It serves whoever has to go
there, and it keeps the history of what the place has hosted, with the dates, even if the devices, the poles or facades
that support them and the companies change.

It is not the position of a device or the site the data is about. That second question belongs to its companion in the
same subject, [`ServiceZone`](../../ServiceZone/resources/USAGE.md). What the two give together, the six rules and the
table of cases are in the [overview](../../ServiceZone/resources/OVERVIEW.md), and what to write in each case, in the
[examples](../../ServiceZone/resources/EXAMPLES.md).

## 1. Attributes and status

The following table gives the attributes of a point. Any platform can add others, because NGSI-LD allows it; what
belongs to one service only is left out on purpose. A point does not belong to a service: which ones use it follows from
its devices and its assets.

| Attribute | Use |
|---|---|
| `id` | Mandatory. Unique and permanent; the platform chooses it (section 3) |
| `location` | Mandatory. The position or, if it is an area, preferably that of its access; it can be the polygon if its extent matters. It can be corrected |
| `status` | Mandatory: `planned`, `active` or `inactive` |
| `name` | Optional |
| `levelIndex` | Optional, an integer: the floor. It never changes ([overview, section 4](../../ServiceZone/resources/OVERVIEW.md#4-floor-and-access)) |
| `openingHoursSpecification`, `accessRequirement`, `accessInstruction` | Optional: how to reach the device ([overview, section 4](../../ServiceZone/resources/OVERVIEW.md#4-floor-and-access)) |
| `hasDevice`, `hasAsset` | Optional: the devices and the other assets installed, with their history (sections 5 and 6) |

It also carries the common attributes of Smart Data Models, such as `description`, and its coordinates are in WGS 84.
What else is mandatory, and what is only recommended, is in the [overview, section
5.1](../../ServiceZone/resources/OVERVIEW.md#51-six-rules).

A point is `planned` while it is proposed, `active` when the technical staff accepts it, and only then is anything new
installed at it, and `inactive` when it is no longer used. It is never deleted, so that what points to it keeps its
meaning, and it can be reactivated.

## 2. What is the same point

A point is the same one as long as it is the same place for whoever goes to it. Correcting its position or changing its
entrance does not make it another one. Moving it does: if some roadworks move the streetlight ten metres away, the new
place is another point and the old one becomes `inactive`, with its history. If the same point were moved, its history
would mix what two places hosted, and nobody would know that the streetlight changed place. The streetlight, on the
other hand, is still the same asset, and the two points say until when it was at one and since when it is at the other.

## 3. Identifier

The platform chooses it, with three conditions: it is unique, it never changes and it can be generated without asking
anyone. The recommendation is the S2 cell of level 30 of its position or of its access, written as a *token*, 16
hexadecimal characters in lowercase. The base of the streetlight of the [example](../examples/example.json), at
longitude −3.66435 and latitude 40.43005, is `urn:ngsi-ld:ServicePoint:0d4228b48f853e97`. If there is a level, it goes
at the end, with a sign only when it is negative: `:-1` is the basement and `:1`, the floor above street level. It is
computed once and does not change even if the position is corrected: where the point is, is always read from `location`.

A cell works here, and not in the zone, because nobody else has to arrive at the same identifier: it is computed when
the point is registered, and everyone else uses it. The following table shows why S2, compared with two other systems at
their finest level and with values measured in Madrid.

| | Plus Code, 15 digits | S2, level 30 | H3, resolution 15 |
|---|---|---|---|
| Cell | 0.44 × 1.03 cm | 0.57 cm² | 0.92 m² |
| Two cabinets 50 cm apart | Different codes | Different cells | The same cell in 44 % of the cases |
| In a URL | The "+" is written `%2B`, and at least one broker decodes it twice | As it is | As it is |
| Read by a person | Yes, but nobody reaches the point by its identifier | No | No |
| Native function in BigQuery | No | Yes, `S2_CELLIDFROMPOINT` | No: with an extension |

The *token* is used and not the number because some systems, such as BigQuery, store the number with a sign, and on two
of the six faces of S2 it comes out negative; when read from them it has to be converted to unsigned hexadecimal. A
platform can choose another code, because nothing else depends on it, but with H3 it will have to tell apart in another
way the points less than a metre from each other.

These test vectors check an implementation:

| Longitude, latitude | Token | Face of the cube |
|---|---|---|
| −3.66435, 40.43005 | `0d4228b48f853e97` | 0 |
| −87.63, 41.88 | `880e2cbc9969dc5b` | 4, negative as a signed number |
| 0, −80 | `b07f8757d6029fe3` | 5, negative as a signed number |

## 4. Creating a point

The points are defined by the technical staff that manages the public space, and the company chooses which ones it uses.
If it proposes others after the site survey, the visit before the installation, they enter as `planned`. In both cases
they belong to the city: when the contract changes, the next company finds the same places, with their access and their
history. What is already installed enters in the same way, from the inventories: the positions that are together are
proposed as a single `planned` point, and the technical staff reviews and activates it.

Before creating one, the platform searches for those already a few metres away (`near`), and a person decides whether it
is one of them. The identifier does not serve for that, because two measurements of the same place give different cells.
If the cell is taken even so, the broker answers that it already exists (HTTP 409), as long as the create operation is
used and not the one that overwrites. Then a person also decides: if it is the same place, the existing one is used,
reactivated if needed; if not, as with two rooftops with the same entrance, the new one takes any other unique
identifier.

## 5. Devices and assets

The point points to what it has, and not the other way round, so that the history of the place is read in a single
entity:

- `hasDevice`, the devices installed, also those mounted on a fixed asset, such as the camera of a streetlight.
- `hasAsset`, the other assets: the streetlight, the container or, in the depot, the buses.
- What moves with an asset is reached through it, by its `refDevice`, which lists the devices that monitor it or travel
  on it. The sensor of a container is in `WasteContainer.refDevice`: if the container changes corner, only `hasAsset`
  changes. And if the analysers of twenty buses were in the `hasDevice` of the depot, nothing would say which one is on
  each bus.
- A device with pieces in several places is a single `Device`, listed at the point of each piece; the description of the
  point says which one it has.

They are named after the link they express, like `hasObservationZone` in the NGSI-LD ontology, and with the precedent of
`AgriGreenhouse.hasDevice` in Smart Data Models.

![Entities and relationships: the point, the device and the asset in the operation layer, the series in the middle and the zone and the counting line in the business layer](entities.png)

With the dashed arrow, the relationship goes as an additional attribute while the data model does not define it.

## 6. How the history is written

Each change writes the complete list of what is there, with the date of the work in `observedAt`. Without that date, the
change does not appear in the history.

```json
{
  "id": "urn:ngsi-ld:ServicePoint:streetlight-1",
  "type": "ServicePoint",
  "hasDevice": [
    {"object": ["urn:ngsi-ld:Device:camera-1"], "observedAt": "2027-03-10T09:00:00Z"},
    {"object": ["urn:ngsi-ld:Device:camera-1", "urn:ngsi-ld:Device:noise-1"], "observedAt": "2030-05-14T10:00:00Z"},
    {"object": ["urn:ngsi-ld:Device:camera-2", "urn:ngsi-ld:Device:noise-1"], "observedAt": "2032-03-02T08:30:00Z"}
  ]
}
```

What was there on a given day is the last list with that date or an earlier one: on 1 January 2031, camera 1 and the
noise sensor. If a device comes back, another period starts. For the history to be reliable:

- **The platform writes it**, with the changes each service reports. If two services wrote at once, the second one would
  erase what the first one wrote.
- **The attribute is updated, the entity is not merged**: `PATCH /entities/{id}/attrs`, which also creates it if it was
  missing, and not `PATCH /entities/{id}`. The standard lets each broker keep the merge in the history or not. It is
  checked that the broker keeps the changes.
- **A change registered late** is added with the temporal API (`POST /temporal/entities/{id}/attrs`), and the later
  lists are corrected by their `instanceId` (`PATCH /temporal/entities/{id}/attrs/{attrId}/{instanceId}`), If the last
  one changes, the current value is updated too, with its date. There are never two different lists with the same date.
- **If the point is left empty**, the attribute is deleted and the NGSI-LD null (`urn:ngsi-ld:null`) is added to the
  history with the temporal API (`POST /temporal/entities/{id}/attrs`), with the date of the work.
- **A list with one element and that element alone are the same** for NGSI-LD, and applications have to accept both.

The `refDevice` of the assets is written in the same way. NGSI-LD also allows one value per device, each one with its
`datasetId`, which tells them apart, but then, to know what was there on a given day, the histories of all of them would
have to be combined, and the attribute would no longer be a list in the simplified representation.

## 7. Common queries

The temporal API is optional in NGSI-LD, but it is needed here, because it keeps the history of the points and of the
series. The values of `q`, `id` and `georel` have to be encoded (`"` as `%22`).

| Question | Query |
|---|---|
| What is installed at this point? | `GET /ngsi-ld/v1/entities/urn:ngsi-ld:ServicePoint:0d4228b48f853e97?attrs=hasDevice,hasAsset` |
| What has it had, and when? | `GET /ngsi-ld/v1/temporal/entities/urn:ngsi-ld:ServicePoint:0d4228b48f853e97?attrs=hasDevice,hasAsset` |
| What was installed on 1 January 2031? | The last value of `GET /ngsi-ld/v1/temporal/entities/urn:ngsi-ld:ServicePoint:0d4228b48f853e97?attrs=hasDevice&timerel=before&timeAt=2031-01-02T00:00:00Z` |
| At which point is this device? | `GET /ngsi-ld/v1/entities?type=ServicePoint&q=hasDevice=="urn:ngsi-ld:Device:camera-0001"` |
| If this point is dug up, which series stop, and about which sites? | The devices of the point and those its moving assets carry, and then `GET /ngsi-ld/v1/entities?type=ItemFlowObserved,ZoneOccupancyObserved&q=refDevice=="urn:ngsi-ld:Device:camera-0001"`, with every type of series the platform uses. Each series says its zone |
| The same, if the devices of the series keep changing, such as those of the buses | The `refDevice` is in each value: `GET /ngsi-ld/v1/entities?type=AirQualityObserved&q=no2.refDevice=="urn:ngsi-ld:Device:no2-3"` |
| Which active points are near, to choose where to install? | `GET /ngsi-ld/v1/entities?type=ServicePoint&q=status=="active"&georel=near;maxDistance==50&geometry=Point&coordinates=[-3.6643,40.4300]` |

## 8. Why an entity, and not something simpler

### 8.1 What the alternatives allow

Without an entity for the place there are four ways to say what is there. For example, at the base of a streetlight with
a counting camera and a noise sensor:

- **P0, position only**: the streetlight, the camera and the sensor keep their coordinates, and what is at the place is
  searched by proximity.
- **P1, the support as the place**: the streetlight lists the camera and the sensor in `Streetlight.refDevice`.
- **P2, external code**: each device keeps the code of the place, such as "FA-20877", in an inventory or in the
  geographic information system (GIS) of the city.
- **P3, one inventory per service**: mobility has a place with the camera, and environment, another one with the sensor.

The point gives six things. The following table shows which of them the alternatives give too.

| What the point allows | P0: position | P1: support | P2: external code | P3: per service |
|---|---|---|---|---|
| Seeing everything there is at a place | Mixed with what is next to it | Only what hangs from it | Yes, if every device keeps the code | Only what each service has |
| Knowing what was there before and when it was missing | Approximate, by position and dates | Cut when the support is replaced | In the inventory, or rebuilt device by device | Only what each service has |
| Joining the data of an asset that is replaced | Approximate, by position and dates | No: the asset is what changes | Rebuilt asset by asset | Only within its service |
| Writing only once how to get there | No: one copy per device | Yes, while the support lasts | Yes, outside the broker | No: once per service |
| Knowing what some roadworks affect | Mixed with what is next to it | Only what hangs from it | Yes, on the same condition | Only what each service has |
| Planning a place | No | Only if there is already a support | Yes, outside the broker | Only for each service |

**P0 does not know where a place ends.** Positions have errors of metres, so the search needs a radius, and it also
returns the neighbouring devices. A removed device disappears from the search or, if nobody changed its position,
appears as if it were still installed.

**P1 lasts as long as the support.** The new pole does not know what there was on the previous one. Besides, many places
have no support, such as a facade or a flower bed, and in others there are things that do not depend on each other, such
as the container next to the streetlight.

**P3 only sees its own.** If lighting digs up the base of the streetlight, nobody warns mobility that its camera is
about to be left without data. And the access belongs to the place, not to the service: the key of a rooftop is the same
for whoever inspects the camera and for whoever changes the lamp, and the inventory that nobody updates keeps the old
one.

**P2 is the closest one.** With a shared inventory, the broker filters by the code and gets it right, and the devices
lead to their series. What is missing is the place itself: its access, its status and its history are in another system,
with another API, and in the broker there is nothing to point to. That is why they do not compete: the inventory is the
best source of the points, which are loaded from it and keep its code as an additional attribute.

### 8.2 What each question costs

Each query of a dashboard or of an application is one or several requests to the API. The one saved in the design is
saved every day and all over the city, and the one that brings too much data forces whoever reads it to filter, with the
risk of getting it wrong. The costs are given as formulas, leaving pagination aside, so that each city can put its own
values. The figures in brackets are illustrative, not measured.

| Symbol | What | Value |
|---|---|---|
| D | Devices of a point | 2 |
| N | Devices of any service less than 10 m away, the radius that covers the error of the positions | 4 |
| r | Times the support of a point is replaced, in fifteen years | 1 |

P2 answers as well as the point two of the questions: what is there and which series depend on it. For the access and
the history, the inventory has to be consulted. P3 answers like the point, but service by service.

| Question | With the point | P0: position | P1: support |
|---|---|---|---|
| What is at the base of this streetlight? | 1 request: the D devices (2) and the assets | 1 request: the N devices of the radius (4). A share 1 − D/N is not from here, 50 %, without knowing which | 1 request: only what hangs from it |
| Which device was there on 15 February? | 1 request: the history of `hasDevice` | 1 request on the history, and discarding by hand | r + 1 requests (2), if it is known which supports there were |
| What is needed to go to this camera? | 1 request: the access of the point | It is in the device, if someone copied it; changing a lock takes D writes | 1 request, if the streetlight has it |
| If this base is dug up, which series stop? | 2 requests: the devices and their series; one more if an asset carries its own | 2 requests, with devices from elsewhere | 2 requests, without what does not hang from the streetlight |
| Filling level of a corner in a year, with the container replaced | 2 requests: the history of `hasAsset` and that of the containers | 1 request, and deducing by position and dates | There is no support |
| Which buses does the depot have, and which devices do they carry? | 2 requests: `hasAsset` and the `refDevice` of each one | Those inside at that moment | There is no support |

In return, each point has to be registered and updated at each replacement. It is the work each service does today on
its own, done once for all of them.

## 9. Precedents and equivalents

### 9.1 The place in other sectors

NGSI-LD has no term for the place where devices are installed, but in other sectors it already has an identity of its
own. In a home, the code of the electricity supply is always the same, even if the holder, the tariff or the supplier
changes. The following table shows the precedents closest to the point.

| Precedent | What it shares | How it differs |
|---|---|---|
| CUPS, the code of the supply point in Spain | It identifies the place, not the holder; unique and permanent | It is of a single supply; the point, of every service |
| `UsagePoint` of IEC CIM, the common information model of electric utilities (IEC 61968-9) | The point that readings are attributed to, even without a meter | It is of the network of one service, not the place where any device is installed |
| `ServiceLocation` of IEC CIM (IEC 61968-11) | It keeps how to get there and the access problems, in `accessMethod` and `siteAccessProblem` | It is the premises where the service is consumed. The `ServicePoint` of CIM (IEC 62325) is something else: the end of a transmission path |
| Functional location of maintenance systems | The history of the position, apart from that of the equipment | It is internal to whoever maintains it; the point is shared |
| Identifiers of AIOTI (HLA, release 7) | It separates the identifier of a place from that of a thing | It gives the class of identifier, not a data model |
| `EnvironmentalMonitoringFacility` of INSPIRE | It gathers the devices of a station, and can host others | It is the station; the point is the place, apart from what it contains |

### 9.2 Platforms and deployments

SOSA/SSN, of the W3C and the OGC, and SAREF4AGRI, the agriculture extension of the ETSI ontology SAREF (ETSI TS 103
410-6), describe the installation from the device, with two concepts: the platform, which is what holds it, and the
deployment, the fact of being installed, which is also in ISO 19156. The point is neither of them, but the place of the
deployments. If the pole is changed, the platform is another one and the point remains. Each period of a device in
`hasDevice` is equivalent to a deployment, so one entity per installation is not needed:

- `ssn:deployedSystem`: the device, in `hasDevice`.
- `ssn:deployedOnPlatform`: the asset that holds it, in the `hasAsset` of the same point or, if it travels, that asset.
  If there are several, the description of the device says which; on a facade, it is omitted.
- `s4agri:isDeployedAtSpace`: the point. A device that travels is not deployed at any: that of the asset is its base.
- `s4agri:hasDeploymentPeriod`: from the first list of `hasDevice` that contains it to the next one that no longer does.

The correspondence with the other terms of these ontologies is in the [overview, section
2.2](../../ServiceZone/resources/OVERVIEW.md#22-observation-ontologies).
