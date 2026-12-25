# ServicePoint and ServiceZone: worked examples

This note shows what to write in each situation. The reasons and the six rules are in the [overview](OVERVIEW.md), and
how to write each entity, in the guides of [`ServicePoint`](../../ServicePoint/resources/USAGE.md) and
[`ServiceZone`](USAGE.md).

## How to find your case

Every case is solved by answering two questions, and **the two answers are independent**: take one row from each table
and combine them. The most common case, a camera on a streetlight that counts on a crossing, is [example
19](#19-a-camera-on-a-streetlight-counts-on-a-crossing).

In them, a series is an entity that holds the values of one piece of data over time, such as an `ItemFlowObserved` with
the pedestrians that enter a crossing, counted by a camera. Each new value updates it, and the NGSI-LD temporal API
keeps the previous ones.

**What is the data about?**

| The data is about… | It goes in… | Examples |
|---|---|---|
| A site: a crossing, a room, a district, also when the site is an element of an inventory | A series that refers to its zone with `refServiceZone` | [2](#2-a-device-on-a-vehicle) to [4](#4-several-devices-feed-the-same-series), [7](#7-one-device-several-sites), [8](#8-several-devices-one-site), [10](#10-stacked-sites) to [14](#14-data-without-a-device), [18](#18-the-site-is-also-an-element-of-an-inventory) to [21](#21-the-device-is-replaced) |
| The flow across a line | A series that refers to the line with `refCountingLine` | [9](#9-crossing-a-line) |
| An element that the platform already has, and the data describes the element itself: a container, a vehicle, a parking spot, the device itself | That element or, if Smart Data Models keeps it apart, a record that refers to the element. No zone | [1](#1-the-data-is-about-an-asset), [5](#5-two-devices-give-the-same-data-of-an-asset-at-once), [15](#15-the-data-of-an-asset-goes-in-a-linked-record), [16](#16-a-parking-spot-monitored-by-a-camera) |
| Nothing: it is only the area an asset serves | No series and no zone: the `operationSpace` of the asset, such as `Streetlight.operationSpace` | [17](#17-the-area-an-asset-serves) |

**How is the device reached?**

| The device… | It is listed in… | Examples |
|---|---|---|
| Is fixed, on its own or mounted on a fixed asset | `ServicePoint.hasDevice`, at the point where it is | [16](#16-a-parking-spot-monitored-by-a-camera), [19](#19-a-camera-on-a-streetlight-counts-on-a-crossing) |
| Moves with an asset | The `refDevice` of the asset, such as `Vehicle.refDevice`. The asset is in `ServicePoint.hasAsset`, at the point where it stands or has its base | [1](#1-the-data-is-about-an-asset), [2](#2-a-device-on-a-vehicle) |
| Has pieces in several places | `ServicePoint.hasDevice`, at the point of each piece | [3](#3-a-device-with-pieces-in-two-places) |
| Does not exist in the city: satellite images, manual counts, models, third-party estimates | No point; the provenance goes in the series | [14](#14-data-without-a-device) |

Example [6](#6-combining-the-answers-a-patrol-car-that-reads-parking-spots) combines a row of each table in a case
that is not in the others.

**Conventions.** The entities are in the concise representation of NGSI-LD, with only the attributes that matter in each
case: a real entity also carries its `location`, its `status` and whatever its model requires, and each relationship to
a device or an asset, its date in `observedAt`. Identifiers are shortened to be readable: a real zone is identified by
the hash of its geometry, and a point, by the S2 cell of its position, the recommended form. In the text, attributes are
written with their entity, as `Entity.attribute`, or with the entity in words, such as "the `refDevice` of the series".
`refServiceZone` is part of this proposal, and the series whose model does not define it yet carry it as an additional
NGSI-LD attribute. `ZoneOccupancyObserved`, `CountingLine` and the series attributes `refCountingLine`,
`countingDirection`, `compositionType` and `refParts` are proposed separately.

## How the device is reached

In these six, what has to be solved is how the device is reached or which one gave each value.

### 1. The data is about an asset

A waste container carries a sensor of its filling level. The data is about the container, not about the corner, so it
goes in the container and needs no zone.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:corner",
    "type": "ServicePoint",
    "hasAsset": {"object": "urn:ngsi-ld:WasteContainer:C-001"}
  },
  {
    "id": "urn:ngsi-ld:WasteContainer:C-001",
    "type": "WasteContainer",
    "fillingLevel": {"value": 0.7, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:filling-77"}
  }
]
```

The following table shows what is written in each change and what happens to the filling level over the years.

| What happens | What is written | The filling level over the years |
|---|---|---|
| The sensor is replaced | `WasteContainer.refDevice` | It goes on in the container: there is nothing to join |
| The container is moved to another corner, with its sensor | `ServicePoint.hasAsset` of the two points | It goes on in the container |
| The container is replaced and its sensor is reused | `ServicePoint.hasAsset`; `WasteContainer.refDevice` of both containers | Each container keeps its own. That of the corner is joined through the history of `ServicePoint.hasAsset` |

The battery of the sensor is also data about an asset, the sensor itself, and goes in it (`Device.batteryLevel`).

### 2. A device on a vehicle

Two buses measure nitrogen dioxide while they run. The operator finds the analysers in the depot, inside each bus, and
each value is about the street segment the bus was in.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:depot",
    "type": "ServicePoint",
    "hasAsset": {"object": ["urn:ngsi-ld:Vehicle:bus-12", "urn:ngsi-ld:Vehicle:bus-15"]}
  },
  {
    "id": "urn:ngsi-ld:Vehicle:bus-12",
    "type": "Vehicle",
    "refDevice": {"object": "urn:ngsi-ld:Device:no2-1"}
  },
  {
    "id": "urn:ngsi-ld:Vehicle:bus-15",
    "type": "Vehicle",
    "refDevice": {"object": "urn:ngsi-ld:Device:no2-3"}
  },
  {
    "id": "urn:ngsi-ld:AirQualityObserved:segment-45",
    "type": "AirQualityObserved",
    "no2": {
      "value": 41,
      "observedAt": "2027-03-01T10:15:00Z",
      "refDevice": {"object": "urn:ngsi-ld:Device:no2-1"}
    },
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:segment-45"}
  }
]
```

- The analyser moves with the bus, so it is reached through the bus: the depot has the bus in `ServicePoint.hasAsset`,
  and the bus, the analyser in `Vehicle.refDevice`. With twenty buses in the depot and the twenty analysers directly
  in `ServicePoint.hasDevice`, nothing would tell which one is on which bus.
- There is **one series per segment**, not per bus: its source is the group of buses, and each value carries the
  analyser that produced it; the series does not list them in its `refDevice`, because they keep changing with each bus
  that passes. When bus 15 passes, it writes the next value of the same series, with `no2-3`.
- If the analyser of a bus is replaced, only the `Vehicle.refDevice` of that bus changes. The history of the two
  relationships tells which buses the depot had and which analyser each one carried at each moment.
- What is about the bus itself (position, speed, battery) goes in the `Vehicle`, as in example 1. The `Vehicle` model
  of Smart Data Models does not define `refDevice`, but NGSI-LD allows additional attributes.

### 3. A device with pieces in two places

An open-path analyser has its emitter on a rooftop and its reflector on a facade 400 m away. It is one device with one
series, and the operator has to go to two places.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:rooftop",
    "type": "ServicePoint",
    "description": "Rooftop with the emitter of the open-path analyser",
    "hasDevice": {"object": "urn:ngsi-ld:Device:open-path-1"}
  },
  {
    "id": "urn:ngsi-ld:ServicePoint:facade",
    "type": "ServicePoint",
    "description": "Facade with the reflector of the open-path analyser",
    "hasDevice": {"object": "urn:ngsi-ld:Device:open-path-1"}
  },
  {
    "id": "urn:ngsi-ld:AirQualityObserved:avenue",
    "type": "AirQualityObserved",
    "no2": {"value": 38, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:open-path-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:avenue-section"}
  }
]
```

### 4. Several devices feed the same series

An air quality station has one analyser per pollutant, and each one is replaced on its own. The series lists them all,
so that it is found from any of them, and each value says which one produced it.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:station",
    "type": "ServicePoint",
    "hasDevice": {"object": ["urn:ngsi-ld:Device:no2-7", "urn:ngsi-ld:Device:o3-7"]}
  },
  {
    "id": "urn:ngsi-ld:AirQualityObserved:station",
    "type": "AirQualityObserved",
    "no2": {
      "value": 35,
      "observedAt": "2027-03-01T10:00:00Z",
      "refDevice": {"object": "urn:ngsi-ld:Device:no2-7"}
    },
    "o3": {
      "value": 62,
      "observedAt": "2027-03-01T10:00:00Z",
      "refDevice": {"object": "urn:ngsi-ld:Device:o3-7"}
    },
    "refDevice": {"object": ["urn:ngsi-ld:Device:no2-7", "urn:ngsi-ld:Device:o3-7"]},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:neighbourhood"}
  }
]
```

The list in `refDevice` is the general way to say that several devices feed a series. The schema of `AirQualityObserved`
accepts only one reference today: until it accepts more, write one series per analyser, all of them on the same zone,
and each value still carries its device.

### 5. Two devices give the same data of an asset at once

A parking spot is monitored by a camera and, to compare them, by a sensor in the ground. The spot has one state, but
two sources for it. NGSI-LD keeps both in the same attribute, told apart by `datasetId`; the value without it is the
one everybody reads by default.

```json
[
  {
    "id": "urn:ngsi-ld:ParkingSpot:B-07",
    "type": "ParkingSpot",
    "status": [
      {
        "type": "Property",
        "value": "occupied",
        "observedAt": "2027-03-01T10:15:00Z",
        "refDevice": {"object": "urn:ngsi-ld:Device:camera-2"}
      },
      {
        "type": "Property",
        "value": "free",
        "observedAt": "2027-03-01T10:15:00Z",
        "datasetId": "urn:ngsi-ld:Dataset:ground-sensor",
        "refDevice": {"object": "urn:ngsi-ld:Device:magnetometer-7"}
      }
    ]
  }
]
```

Here each instance carries its `type`, although the concise representation allows leaving it out, because some
implementations take a list without it as a single value.

For the data of a site it is not needed: each device has its own series on the same zone, as in example 8, because
their windows, classes and intervals are usually different.

### 6. Combining the answers: a patrol car that reads parking spots

A patrol car drives along the street and its camera reads which parking spots are taken. It combines two other cases,
and it is solved by answering separately what the data is about and how the device is reached: the data is about an
element that the platform already has, the spot (example 16), and the device moves with an asset (example 2).

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:police-depot",
    "type": "ServicePoint",
    "hasAsset": {"object": "urn:ngsi-ld:Vehicle:patrol-3"}
  },
  {
    "id": "urn:ngsi-ld:Vehicle:patrol-3",
    "type": "Vehicle",
    "refDevice": {"object": "urn:ngsi-ld:Device:camera-9"}
  },
  {
    "id": "urn:ngsi-ld:ParkingSpot:A-12",
    "type": "ParkingSpot",
    "status": {
      "value": "occupied",
      "observedAt": "2027-03-01T10:15:00Z",
      "refDevice": {"object": "urn:ngsi-ld:Device:camera-9"}
    }
  }
]
```

No zone is needed, because the data is about the spots, and each value carries its camera, because the next one may
come from another car.

## Which site the data is about

In these twelve, what has to be solved is which site the data is about, or whether a zone is needed.

### 7. One device, several sites

A camera counts on a crossing and measures the occupancy of the sidewalk next to it. Each site has its zone and its
series.

```json
[
  {
    "id": "urn:ngsi-ld:ItemFlowObserved:crossing-people",
    "type": "ItemFlowObserved",
    "intensity": {"value": 84, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:camera-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:crossing"}
  },
  {
    "id": "urn:ngsi-ld:ZoneOccupancyObserved:sidewalk-people",
    "type": "ZoneOccupancyObserved",
    "occupancyCount": {"value": 12, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:camera-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:sidewalk"}
  }
]
```

### 8. Several devices, one site

Two rain gauges, on two rooftops, measure the same catchment. Each one has its point and its series, and both series
refer to the same zone, which is what allows comparing them.

```json
[
  {
    "id": "urn:ngsi-ld:WeatherObserved:catchment-gauge-1",
    "type": "WeatherObserved",
    "precipitation": {"value": 2.4, "observedAt": "2027-03-01T10:00:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:gauge-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:catchment"}
  },
  {
    "id": "urn:ngsi-ld:WeatherObserved:catchment-gauge-2",
    "type": "WeatherObserved",
    "precipitation": {"value": 2.1, "observedAt": "2027-03-01T10:00:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:gauge-2"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:catchment"}
  }
]
```

### 9. Crossing a line

A counter registers the bicycles that pass along a cycle lane, in each direction. The data is about a line.

```json
[
  {
    "id": "urn:ngsi-ld:CountingLine:cycle-lane",
    "type": "CountingLine",
    "name": "Cycle lane, kilometre 2",
    "positiveDirectionLabel": "Towards the park"
  },
  {
    "id": "urn:ngsi-ld:ItemFlowObserved:cycle-lane-positive",
    "type": "ItemFlowObserved",
    "itemType": "vehicle",
    "countingDirection": "positive",
    "intensity": {"value": 31, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:counter-1"},
    "refCountingLine": {"object": "urn:ngsi-ld:CountingLine:cycle-lane"}
  }
]
```

### 10. Stacked sites

Two identical classrooms, one above the other, each with its CO₂ sensor. The zones have the same polygon and differ in
their level, so they are two zones with two identifiers. The same is true of the two points, because each sensor is on
the same wall of its classroom. Since it is a building, they would carry a level even if only one of the classrooms were
measured.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:classroom-wall:1",
    "type": "ServicePoint",
    "levelIndex": 1,
    "hasDevice": {"object": "urn:ngsi-ld:Device:co2-1"}
  },
  {
    "id": "urn:ngsi-ld:ServicePoint:classroom-wall:2",
    "type": "ServicePoint",
    "levelIndex": 2,
    "hasDevice": {"object": "urn:ngsi-ld:Device:co2-2"}
  },
  {
    "id": "urn:ngsi-ld:ServiceZone:classroom-1",
    "type": "ServiceZone",
    "name": "Classroom 1.04",
    "levelIndex": 1
  },
  {
    "id": "urn:ngsi-ld:ServiceZone:classroom-2",
    "type": "ServiceZone",
    "name": "Classroom 2.04",
    "levelIndex": 2
  },
  {
    "id": "urn:ngsi-ld:IndoorEnvironmentObserved:classroom-2",
    "type": "IndoorEnvironmentObserved",
    "co2": {"value": 1.1, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:co2-2"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:classroom-2"}
  }
]
```

- The sensor is small and the classroom is large, so the point is the exact position of the sensor. The level of a
  point goes at the end of its identifier, after the S2 token.
- Devices at several heights that measure **one** site are not several levels: they are several devices on the same
  zone, each one with its own height or depth.

### 11. The site is redefined

Roadworks widen a sidewalk. It is another site, with more capacity, and its counts cannot simply be compared with the
earlier ones. The following table shows what is written and where.

| What is written | Where |
|---|---|
| `ServiceZone.status` becomes `inactive` | In the old zone, which is never deleted |
| A new zone, with the new polygon and therefore another identifier | A new entity |
| A new series that refers to the new zone | A new entity. The old series keeps pointing to the old zone |
| Nothing | In the point and in the device, if they stay |

Which zones were there before is a geographic question: `type=ServiceZone`, `q=status=="inactive"` and
`georel=intersects` with the polygon of the new one.

### 12. A site composed of others

The occupancy of a park is computed from the entries and exits counted on its accesses. No device sees the whole park,
so the series lists its parts instead of a device.

```json
[
  {
    "id": "urn:ngsi-ld:ZoneOccupancyObserved:park",
    "type": "ZoneOccupancyObserved",
    "occupancyStatistic": "balance",
    "compositionType": "accesses",
    "occupancyCount": {"value": 412, "observedAt": "2027-03-01T10:15:00Z"},
    "refParts": {
      "object": [
        "urn:ngsi-ld:CountingLine:north-gate",
        "urn:ngsi-ld:CountingLine:south-gate",
        "urn:ngsi-ld:CountingLine:east-gate",
        "urn:ngsi-ld:CountingLine:west-gate"
      ]
    },
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:park"}
  }
]
```

### 13. One piece of data about a site with separate parts

An irrigation sector waters two flower beds with the same valve, and one probe measures the soil moisture of the
sector. It is an unusual case: there is a single piece of data, it is about both beds and it cannot be shared out
between them, so one zone gathers the two polygons.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:probe",
    "type": "ServicePoint",
    "hasDevice": {"object": "urn:ngsi-ld:Device:moisture-1"}
  },
  {
    "id": "urn:ngsi-ld:ServiceZone:irrigation-sector",
    "type": "ServiceZone",
    "location": {
      "type": "MultiPolygon",
      "coordinates": [
        [[[-3.6650, 40.4310], [-3.6648, 40.4310], [-3.6648, 40.4311], [-3.6650, 40.4311], [-3.6650, 40.4310]]],
        [[[-3.6646, 40.4310], [-3.6644, 40.4310], [-3.6644, 40.4311], [-3.6646, 40.4311], [-3.6646, 40.4310]]]
      ]
    }
  },
  {
    "id": "urn:ngsi-ld:GreenspaceRecord:irrigation-sector",
    "type": "GreenspaceRecord",
    "soilMoistureVwc": {"value": 0.23, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:moisture-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:irrigation-sector"}
  }
]
```

- The probe is in one of the beds, and its point is its exact position. The zone is the whole sector, because that is
  what the data is about.
- With one zone per bed, the series would have nothing to refer to: the data is not about either of them.
- If each bed had its own probe, there would be one piece of data per bed, and each bed would be a zone with its own
  series. If the platform already has each bed as a `FlowerBed`, the soil moisture describes that element, and the
  record refers to it with `GreenspaceRecord.refGreenspace`, without a zone (rule R3), as in example 15.
- It is not a composed site (example 12), whose data the platform computes from that of its parts.

### 14. Data without a device

A mobile operator estimates the footfall of a district. There is nothing to install or maintain, so there is no point
and no `refDevice`: the series says where the data comes from with `dataProvider` and `source`. Satellite images,
manual counts and models are written in the same way.

```json
[
  {
    "id": "urn:ngsi-ld:ZoneOccupancyObserved:district-operator",
    "type": "ZoneOccupancyObserved",
    "occupancyCount": {"value": 18500, "observedAt": "2027-03-01T10:00:00Z"},
    "dataProvider": "Mobile operator",
    "source": "https://example.org/footfall-by-district",
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:district"}
  }
]
```

### 15. The data of an asset goes in a linked record

For some data, Smart Data Models has a record apart from the asset. It is the case of the energy a heat pump consumes,
measured by a meter in a switchboard.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:switchboard",
    "type": "ServicePoint",
    "hasDevice": {"object": "urn:ngsi-ld:Device:meter-1"}
  },
  {
    "id": "urn:ngsi-ld:ThreePhaseAcMeasurement:heat-pump",
    "type": "ThreePhaseAcMeasurement",
    "totalActiveEnergyImport": {"value": 1520, "unitCode": "KWH", "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:meter-1"},
    "refTargetDevice": {"object": "urn:ngsi-ld:Device:heat-pump-1"}
  }
]
```

`ThreePhaseAcMeasurement.refTargetDevice` is to an asset what the `refServiceZone` of a series is to a site: it says
what the measurement is about. The energy of the pump is followed through it: if the meter is replaced, the new one
opens its own record, and both refer to the same pump.

### 16. A parking spot monitored by a camera

A parking spot is a site and also an element of the inventory, and whether it is taken describes the spot itself (rule
R3): its model already has an attribute for that state. The state goes in the spot (`ParkingSpot.status`), be it
monitored by a sensor in the ground or by a camera, and the spot needs no zone. The same camera counts the pedestrians
of the sidewalk: that count is about another site, and goes in a series with its zone.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:pole",
    "type": "ServicePoint",
    "hasDevice": {"object": "urn:ngsi-ld:Device:camera-2"}
  },
  {
    "id": "urn:ngsi-ld:ParkingSpot:A-12",
    "type": "ParkingSpot",
    "status": {"value": "occupied", "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:camera-2"}
  },
  {
    "id": "urn:ngsi-ld:ItemFlowObserved:sidewalk-people",
    "type": "ItemFlowObserved",
    "itemType": "people",
    "intensity": {"value": 27, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:camera-2"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:sidewalk"}
  }
]
```

- Creating also a series with its zone would store the same value twice.
- With respect to its state, the spot plays the same role that a zone plays with respect to a series, because both say
  which site the data is about, but it is not a kind of zone: the spot has its own identifier, stores its data and can
  be repainted somewhat wider and still be the same spot.
- The specification of NGSI-LD has a similar case (ETSI TS 104 175, clause C.2.3): its example of a car park stores the
  free places in the car park itself and, inside the value, points to the camera that gave it. There the relationship is
  called `providedBy`; here it is `refDevice`, the name Smart Data Models uses.

### 17. The area an asset serves

A streetlight lights part of the street. Nobody measures anything there, so there is no data, no series and no zone.

```json
[
  {
    "id": "urn:ngsi-ld:Streetlight:0001",
    "type": "Streetlight",
    "operationSpace": {
      "type": "Polygon",
      "coordinates": [[[-3.6645, 40.4299], [-3.6642, 40.4299], [-3.6642, 40.4302], [-3.6645, 40.4302], [-3.6645, 40.4299]]]
    }
  }
]
```

If a light meter starts measuring the illuminance of that area, there is data about a site, and it becomes example 19.

### 18. The site is also an element of an inventory

The city keeps its pedestrian crossings in its road inventory, with a type of its own, here `Crosswalk`, because Smart
Data Models has no model for them. A camera counts the pedestrians on one of them. The counts describe what happens on
the crossing, so they go in a series with the zone of the crossing (rule R4):

```json
[
  {
    "id": "urn:ngsi-ld:Crosswalk:INV-2041",
    "type": "Crosswalk"
  },
  {
    "id": "urn:ngsi-ld:ServiceZone:crossing-2027",
    "type": "ServiceZone",
    "name": "Crossing in front of the library",
    "refAsset": {"object": "urn:ngsi-ld:Crosswalk:INV-2041"}
  },
  {
    "id": "urn:ngsi-ld:ItemFlowObserved:crossing-people",
    "type": "ItemFlowObserved",
    "itemType": "people",
    "intensity": {"value": 84, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:camera-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:crossing-2027"}
  }
]
```

- What describes the crossing itself, such as the state of its paint, goes in the `Crosswalk`.
- `refAsset` is an additional attribute, not part of the model.
- If the crossing is widened, it is still the same crossing in the inventory, and its counts go to a new zone, as when
  a sidewalk is widened ([example 11](#11-the-site-is-redefined)).

## The two entities together

The most common case, a site that coincides with the point, and a device that is replaced.

### 19. A camera on a streetlight counts on a crossing

The most common case. The camera is in one place and the data is about another, a few metres away.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:streetlight-base",
    "type": "ServicePoint",
    "hasAsset": {"object": "urn:ngsi-ld:Streetlight:0001"},
    "hasDevice": {"object": "urn:ngsi-ld:Device:camera-1"}
  },
  {
    "id": "urn:ngsi-ld:ServiceZone:crossing",
    "type": "ServiceZone",
    "name": "Crossing in front of the library"
  },
  {
    "id": "urn:ngsi-ld:ItemFlowObserved:crossing-people",
    "type": "ItemFlowObserved",
    "itemType": "people",
    "intensity": {"value": 84, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:camera-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:crossing"}
  }
]
```

- The streetlight and the camera are at the same point, each one in its relationship. The camera is not in
  `Streetlight.refDevice`, because it neither monitors it nor moves with it.
- What the camera sees is `Camera.observationSpace`, which is usually larger than the crossing.

### 20. The site coincides with the point

A presence sensor counts the people waiting at a bus shelter. The shelter is small, so it is at once the place the
operator goes to and the site of the data. There are still two entities for the same place: the point, with its
position, and the zone, with the polygon of the waiting area.

```json
[
  {
    "id": "urn:ngsi-ld:ServicePoint:shelter",
    "type": "ServicePoint",
    "hasDevice": {"object": "urn:ngsi-ld:Device:presence-1"}
  },
  {
    "id": "urn:ngsi-ld:ServiceZone:waiting-area",
    "type": "ServiceZone",
    "name": "Waiting area of the bus stop"
  },
  {
    "id": "urn:ngsi-ld:ZoneOccupancyObserved:waiting-area",
    "type": "ZoneOccupancyObserved",
    "occupancyCount": {"value": 6, "observedAt": "2027-03-01T10:15:00Z"},
    "refDevice": {"object": "urn:ngsi-ld:Device:presence-1"},
    "refServiceZone": {"object": "urn:ngsi-ld:ServiceZone:waiting-area"}
  }
]
```

- If the sensor is moved to a pole across the street, only the points change: the series still refers to the zone.

### 21. The device is replaced

The camera of example 19 is replaced by a lidar of another company. The following table shows what is written and
where.

| What is written | Where |
|---|---|
| `ServicePoint.hasDevice` becomes `lidar-1`, with the date of the replacement in `observedAt` | In the point, updating the attribute. Its history keeps `camera-1`, with its dates |
| A new series, with `refDevice` `lidar-1` and `refServiceZone` the same crossing | A new entity. The series of the camera is kept, and receives no more values |
| Nothing | In the zone |

`observedAt` is, in NGSI-LD, the moment an attribute became valid. In a relationship such as `ServicePoint.hasDevice`,
it is the date of the work in the street, which may be earlier than the date it was registered. With it, the history
answers what was installed on a given day.

All the data of the crossing, from the two devices, is read through the `refServiceZone` of the series, and chained as
the [overview](OVERVIEW.md#61-the-data-goes-on-even-if-the-devices-change) explains.

If the company installs another camera of the same model instead of a lidar, what is written is the same: the point
changes, and the new camera opens its series on the same crossing. If the camera is the same one and only its software
is updated, neither the point nor the series changes.
