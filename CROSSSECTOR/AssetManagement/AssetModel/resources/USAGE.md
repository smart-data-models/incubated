# AssetModel: purpose, usage and design rationale

The schema says what each attribute is. This note explains what `AssetModel` is for, how it is meant to be used with
the other Smart Data Models and why it is designed this way.

## 1. What it is for

A platform that deploys and maintains thousands of devices and other assets, from several manufacturers and firmware
versions, needs to know which product variants it accepts. An `AssetModel` is the record a platform keeps for each
**product variant (model and firmware)** that it has evaluated: it fits in the platform, physically where that
matters, and the platform knows how to integrate its data.

| Use | How |
|---|---|
| **Catalogue** of the variants accepted by the platform, for every kind of asset at once | `GET /entities?type=AssetModel&q=homologationStatus=="active"` |
| **Registration check**: an asset can only be registered if its variant is accepted | The model it points to is an `AssetModel` with `homologationStatus` `active`, and the reported firmware is in `supportedFirmware` |
| **Provisioning of the IoT agent** | `dataMapping` is translated into the configuration of the platform's agent, e.g. a FIWARE IoT Agent config group |
| **Data validation** | `measurementRange` detects wrong values, `reportingPeriodMax` detects silent devices, and `supportedFirmware` detects units with a firmware that was not evaluated (a different batch) |
| **Replacements and new firmware** | A firmware that changes the integration is a new variant (`…:v2`, with `refPreviousVersion` pointing to `…:v1`). Updating a device is changing the model it points to |

It is not specific to a city: any NGSI-LD platform (a city, an industrial site, a utility) with its own IoT agents can
use it. Each platform keeps its own `AssetModel` entities, because the homologation records what that platform has
evaluated. The integration, though, can be shared: a manufacturer or a community may publish a reference variant,
which each platform adopts with its own homologation and cites with `source`, so that every platform integrates the
device the same way and its data can be compared across platforms. It is not always possible: a gateway that wraps
the messages, another version of a target model or attributes of the platform's own change the `dataMapping`, and
the reference is then a starting point.

## 2. How to use it: multi-typing, not `refAssetModel`

A variant in the catalogue **is** a product model and **is** an entry of the platform's catalogue, so it is one entity
with both types (NGSI-LD multi-typing, ETSI TS 104 175, clause 5.2.3, formerly clause 4.16 of ETSI GS CIM 009):

```json
{"id": "urn:ngsi-ld:AssetModel:ExampleCo:TH100:v2", "type": ["DeviceModel", "AssetModel"],
 "brandName": "ExampleCo", "modelName": "TH100", "homologationStatus": "active", "dataMapping": {"...": "..."}}
```

Assets keep pointing to their model with the relationship they already have:

| Asset | Relationship | Model entity |
|---|---|---|
| `Device` | `refDeviceModel` | `["DeviceModel", "AssetModel"]` |
| `Streetlight` | `refStreetlightModel` | `["StreetlightModel", "AssetModel"]` |
| `WasteContainer` | `refWasteContainerModel` | `["WasteContainerModel", "AssetModel"]` |
| `Vehicle` | `refVehicleModel` | `["VehicleModel", "AssetModel"]` |

That is why there is no `refAssetModel`: an application that only knows `DeviceModel` still finds and understands the
model, and one that knows `AssetModel` gets the rest. A query by any of the types, or by `id`, returns the whole
entity, with the attributes of both types.

Things to take into account:

- **The product model schema must accept an array of types.** Today most of them only accept their own name. For
  `DeviceModel` this is proposed in
  [smart-data-models/dataModel.Device#41](https://github.com/smart-data-models/dataModel.Device/pull/41).
  `StreetlightModel`, `WasteContainerModel`, `VehicleModel` and the other product models need the same change before
  they are used with `AssetModel`; #41 shows how.
- **Create the entity with both types from the start.** Not every broker indexes a type added afterwards.
- **Both types share the attribute names**, so each name must keep a single meaning. For instance, `category` in
  `DeviceModel` is the kind of device (sensor, actuator, meter...), while the services of the platform that use the
  variant (environment, lighting, waste...) are another thing, recorded in `serviceCategory`.
- **What belongs to the product stays in the product model**: brand, model, certifications, working life,
  maintenance. `AssetModel` only adds what depends on the platform.

## 3. Why it is not split into `xModel` + `DataIntegration` + `Homologation`

Separate entities for the integration and the homologation, linked to the product model, were considered and
discarded:

- **The unit is the variant.** A variant is homologated once in a platform: once it passes, nobody repeats the work.
  Its integration is 1:1 with it, because a firmware that changes the integration is another variant. Separate
  entities would always be related 1:1:1.
- **Consistency has a cost.** Three entities and two relationships per variant, written by the same actor at the same
  time, have to be kept consistent, and NGSI-LD batch operations report success or failure per entity, not for the
  whole batch. Reading them back costs more too: the registration check and the catalogue would have to follow the
  relationships (Linked Entity Retrieval or a query on linked entities, ETSI TS 104 175, clause 7.7) instead of
  reading one entity.
- **History does not need extra entities.** The platform keeps the history of its entities, whether through the
  NGSI-LD temporal API or in its own historical database, so the changes of `homologationStatus` and of the other
  attributes can be queried there.
- **A type is what an entity is, permanently.** Being homologated can be lost (suspended, withdrawn, expired), so it is
  an attribute, not a type such as `HomologatedAsset`. Types such as `DataIntegration` or `IntegrationProfile` would
  name facets of the entity: multi-typing is not a way to attach attributes, it replaces subtyping (clause 5.2.3).

When splitting does pay off: if a platform shares one product sheet with other platforms, or needs several
homologations or integrations of the same variant alive at the same time. Then `AssetModel` can be a separate entity
with a relationship to the product model, with the same attributes.

## 4. `dataMapping`: standard vocabularies, no addresses

`dataMapping` describes **what the variant sends and how to read it**, never where: broker addresses, topics, paths
and API keys belong to each deployment. It has two parts: `source` (how messages arrive) and `mappings` (where each
value comes from, how it is converted and which Smart Data Models attribute it feeds).

Where a standard already names something, it is reused:

| What | Standard |
|---|---|
| Protocol names (`http`, `mqtt`, `coap`, `modbus+tcp`) and Modbus terms (`modv:entity`, `modv:address`, `modv:type`) | W3C Web of Things, protocol binding templates |
| Link to the manufacturer's device description (`thingModel`) and selectors by affordance (`tdAffordance`) | W3C WoT Thing Model and Thing Description |
| Message format (`contentType`) | IANA media types (`application/json`, `application/senml+json`...) |
| LwM2M resources (`3303/0/5700`), resource instances (`3434/2/3/1`) and SenML records | OMA LwM2M object model, RFC 8428 (SenML) |
| Paths inside a JSON message | JSONPath (RFC 9535), JSON Pointer (RFC 6901) |
| Units | UN/CEFACT common codes (`CEL`, `C62`...), as in the rest of Smart Data Models |

A WoT Thing Description is not used as it is because its forms carry the address of each interaction (`href`), which
belongs to the deployment, and because there is no WoT binding for LwM2M.

The main examples of this data model use MQTT with JSON messages. Variants for other protocols, each one a different
product, are in the same folder:

| Example | Protocol and message | What it shows |
|---|---|---|
| [`example.json`](../examples/example.json) | MQTT: `{"t": 22.5, "h": 61, "status": "ERR", "ts": "2026-12-10T08:15:00Z"}` | Plain JSON, a percentage turned into a fraction and a `valueMap` |
| [`example-http.json`](../examples/example-http.json) | HTTP: `{"data": {"temp_f": 70.7}, "readings": [{"k": "pm10", "v": 18}], "ts": "2026-12-10T09:15:00+01:00"}` | Nested JSON, °F to °C, a JSONPath filter and a time zone |
| [`example-coap.json`](../examples/example-coap.json) | CoAP, SenML: `[{"bn": "/3303/0/", "bt": 1765354500, "n": "5700", "v": 21.4}, ...]` | LwM2M resources and the time of the SenML records |
| [`example-modbus.json`](../examples/example-modbus.json) | Modbus TCP: holding registers read by the platform | A 32-bit float and a 32-bit unsigned integer, with the time of reception |

The LwM2M selectors also serve when a gateway relays the data over MQTT: `protocol` is then `mqtt`, `contentType`
`application/json`, and `envelope` names the wrapper that the gateway adds.

**Devices that write several entities of the same type.** A device may write one entity of a type per channel: a
traffic radar, one `TrafficFlowObserved` per lane; a people counter, one `ItemFlowObserved` per counting line, direction
and class. How many channels a device has, and which entity each one feeds, depends on how each device is installed
and configured, not on the variant. So `dataMapping` only marks those mappings with `perInstance`, and uses a wildcard
where the number of channels varies: `3434/*/5700` for every instance of an LwM2M object, `3434/*/3/*` also for every
instance of a multiple resource, or `$.lanes[*].count` in JSON. The platform decides, for each device, which entity
receives each value from where the value is in the message: for instance, by adding the object instance to the entity
identifier, or with a table of outputs kept in the device, from which it configures its agent.

Each platform translates `dataMapping` into its own agent. Translating it into FIWARE IoT Agent JSON config groups
(HTTP and MQTT, with JEXL expressions) has been checked end to end against an NGSI-LD broker. One detail for whoever
writes such a translation: a text that is not a number must leave the attribute unwritten, not turn into a number
through the conversion.

`dataMapping` and `measurementRange` are `JsonProperty` (NGSI-LD API 1.8 or later), so that the broker stores them
verbatim. Stored as a plain `Property`, their nested values would be processed as JSON-LD and could come back changed.

## 5. Identifiers

`urn:ngsi-ld:AssetModel:<Manufacturer>:<Model>:v<N>`, where `v<N>` numbers the variants of the product in the
platform. It is not the firmware version: firmware versions that do not change the integration share a variant
(`supportedFirmware` is a list).

## 6. From homologation to data

1. **A manufacturer offers a product.** The platform's laboratory tests a variant (model and firmware): physical fit,
   communications and data.
2. **The laboratory registers the variant** as one entity `["DeviceModel", "AssetModel"]`: the product sheet, the
   `dataMapping`, `measurementRange`, the reporting periods, `supportedFirmware`, and the homologation
   (`homologationStatus` `active`, `dateHomologated`, `homologatedBy`, `homologationReport`).
3. **The platform configures its IoT agent** from `dataMapping`, once per variant: every device of the variant shares
   that configuration (e.g. a config group).
4. **A device is registered** with `refDeviceModel` pointing to the variant. The platform accepts it only if the
   variant is an `AssetModel` with an active homologation and, once the device reports its firmware, if that firmware
   is in `supportedFirmware`.
5. **Data arrives.** The agent writes the Smart Data Models entities (`WeatherObserved`...). The platform checks the
   values against `measurementRange` and the time between messages against `reportingPeriodMin` and
   `reportingPeriodMax`.
6. **A new firmware is released.** If it does not change the integration, it is added to `supportedFirmware`. If it
   does, the laboratory registers a new variant (`…:v2`, with `refPreviousVersion` pointing to `…:v1`), and each
   updated device changes its `refDeviceModel`.
7. **A problem shows up** (a faulty batch, a failed check). `homologationStatus` becomes `suspended`: no new
   registrations, and the devices already installed can be listed and reviewed. `withdrawn` and `expired` work the
   same way.

## 7. Common queries (NGSI-LD API)

| Question | Query (URL-encode the `q` parameter) |
|---|---|
| Which variants does the platform accept? | `GET /ngsi-ld/v1/entities?type=AssetModel&q=homologationStatus=="active"` |
| Which streetlight models does it accept? | `GET /ngsi-ld/v1/entities?type=StreetlightModel&q=homologationStatus=="active"` |
| Can this device be registered? | `GET /ngsi-ld/v1/entities/{refDeviceModel}?attrs=homologationStatus,supportedFirmware`: its `type` includes `AssetModel` and its status is `active` |
| Which devices use a variant (e.g. after a suspension)? | `GET /ngsi-ld/v1/entities?type=Device&q=refDeviceModel=="urn:ngsi-ld:AssetModel:ExampleCo:TH100:v1"` |
| Which variant replaces this one? | `GET /ngsi-ld/v1/entities?type=AssetModel&q=refPreviousVersion=="urn:ngsi-ld:AssetModel:ExampleCo:TH100:v1"` |
| How has its homologation changed? | `GET /ngsi-ld/v1/temporal/entities/{id}?attrs=homologationStatus`, if the platform offers the temporal API |
