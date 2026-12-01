---
sidebar_position: 7
title: HEMS Provider API
description: The endpoints a home energy management (HEMS) provider exposes so that epilot's HEMS experience can onboard, monitor and control devices through the Integration Hub
---

# HEMS Provider API

epilot ships a complete home energy management (HEMS) experience in the end-customer portal: end customers connect their wallbox, car, heat pump, battery, inverter or smart plug, see live power flows and historical energy data, manage electricity tariffs and control devices smartly (solar surplus charging, price-based control, target charging and schedules).

The HEMS experience does not talk to devices directly. It talks to a **HEMS provider**: a platform that already connects to device vendors and exposes their devices through one API. epilot connects that API through the [Integration Hub](/docs/integrations/integration-toolkit/overview).

This page describes the API we expect from a HEMS provider. If your platform offers these endpoints, energy suppliers on epilot can use your platform as the device layer behind epilot's HEMS experience, without any custom frontend work.

:::tip Who this page is for
Product and engineering teams at HEMS, device-cloud and energy-management platforms that want to become a HEMS provider on epilot. The endpoint list below is the reference contract that is live with our first HEMS provider.
:::

## How it works

```mermaid
flowchart LR
  A[End customer<br/>HEMS app in the<br/>epilot portal] -->|use case slug + payload| B[Customer Portal API]
  B --> C[Integration Hub<br/>HEMS connector integration]
  C -->|OAuth2 client credentials<br/>HTTPS + JSON| D[Your HEMS Provider API]
  D --> E[Device vendor clouds<br/>OCPP, push meters, ...]
```

1. The HEMS app in the portal calls a **use case** by its slug, for example `list_devices` or `execute_capability_on_off`.
2. The Integration Hub resolves the slug to an HTTP operation on your API, fills in path parameters, applies an optional request mapping, authenticates with your token endpoint and sends the request.
3. Your response is passed back to the app, optionally through a response mapping.

Each epilot portal user is linked to **one user in your platform**. The Integration Hub injects that `userId` into every request, so all end-customer endpoints are scoped to `/users/{userId}/...`.

:::info Slugs and shapes are the contract, paths are not
The use case slugs and the JSON shapes the HEMS app reads are fixed. Paths, query parameter names and field names on your side can differ: each use case can carry a [JSONata](https://jsonata.org) request and response mapping that translates between your API and the shapes on this page. The closer your API is to this page, the less mapping you maintain.
:::

## API conventions

| Topic | Recommendation |
|---|---|
| **Base URL** | One HTTPS base URL per environment, for example `https://api.example-hems.com/connect` |
| **Versioning** | Prefix all paths with a major version (`/v1/`). Add fields without breaking; put breaking changes behind a new prefix |
| **Authentication** | OAuth2 client credentials: epilot stores `client_id`, `client_secret`, `token_url` and `scope` in the integration and sends `Authorization: Bearer <token>` |
| **User scoping** | All end-customer endpoints live under `/v1/users/{userId}`. `userId` is the ID of the end customer in your platform |
| **Format** | JSON request and response bodies, `camelCase` field names |
| **Timestamps** | ISO 8601 in UTC, for example `2026-12-01T07:30:00.000Z` |
| **Units** | Power in watts (W), energy in watt-hours (Wh), state of charge in percent (0–100) |
| **Pagination** | List endpoints return `{ "data": [...], "cursor": "...", "size": 50, "total": 120, "hasMoreResults": true }` |
| **Errors** | Return a stable, machine-readable `errorCode` and a `traceId` in every error body. epilot branches on `errorCode`, not only on the HTTP status |
| **Rate limits** | Document your limits. Return `429` with a `Retry-After` header when a client exceeds them, and a distinct error (for example `502` with `vendorCommunicationError`) when a vendor cloud throttles or fails |
| **Capabilities over device types** | Describe what a device can do as a list of capabilities. epilot renders the UI from capabilities, not from hard-coded device models |

## Endpoint overview

**Required** endpoints are needed to onboard and control devices. **Recommended** endpoints unlock the energy dashboard, tariffs and smart control features. **Optional** endpoints enable additional features.

### Vendors and connections

| Use case slug | Method | Recommended path | Level |
|---|---|---|---|
| [`get_vendors`](#list-vendors) | `GET` | `/v1/users/{userId}/vendors?category={category}` | Required |
| [`get_vendor`](#get-a-vendor) | `GET` | `/v1/users/{userId}/vendors/{vendorId}` | Optional |
| [`get_connection_options`](#get-connection-options) | `GET` | `/v1/users/{userId}/vendors/{vendorId}/connection-options` | Required |
| [`establish_connection`](#establish-a-connection) | `POST` | `/v1/users/{userId}/vendors/{vendorId}/connections` | Required |
| [`get_vendor_connections`](#list-connections) | `GET` | `/v1/users/{userId}/vendors/connections?vendorId={vendorId}` | Required |
| [`create_connection_session`](#hosted-connection-sessions) | `POST` | `/v1/users/{userId}/connections/sessions` | Optional |
| [`create_connection_repair_session`](#hosted-connection-sessions) | `POST` | `/v1/users/{userId}/connections/{connectionId}/sessions` | Optional |
| [`delete_connection`](#delete-a-connection) | `DELETE` | `/v1/users/{userId}/vendors/{vendorId}/connections/{connectionId}` | Required |

### Devices

| Use case slug | Method | Recommended path | Level |
|---|---|---|---|
| [`get_vendor_devices`](#discover-vendor-devices) | `GET` | `/v1/users/{userId}/vendors/{vendorId}/devices?connectionId={connectionId}` | Required |
| [`create_device`](#create-a-device) | `POST` | `/v1/users/{userId}/devices` | Required |
| [`list_devices`](#list-devices) | `GET` | `/v1/users/{userId}/devices` | Required |
| [`get_device`](#get-a-device) | `GET` | `/v1/users/{userId}/devices/{deviceId}` | Required |
| [`update_device`](#update-a-device) | `PATCH` | `/v1/users/{userId}/devices/{deviceId}` | Recommended |
| [`delete_device`](#delete-a-device) | `DELETE` | `/v1/users/{userId}/devices/{deviceId}?force={force}` | Required |

### Device control (capabilities)

| Use case slug | Method | Recommended path | Level |
|---|---|---|---|
| [`execute_capability`](#execute-a-capability) | `PUT` | `/v1/users/{userId}/devices/{deviceId}/{capability}` | Required |
| [`execute_capability_<name>`](#capability-reference) | `PUT` | `/v1/users/{userId}/devices/{deviceId}/<capability-name>` | Recommended |

### Energy data

| Use case slug | Method | Recommended path | Level |
|---|---|---|---|
| [`get_daily_energy_data`](#daily-energy-data) | `GET` | `/v1/users/{userId}/energy-data/daily?date={date}` | Recommended |
| [`get_consolidated_energy_data`](#consolidated-energy-data) | `GET` | `/v1/users/{userId}/energy-data/period?date={date}&period={period}` | Recommended |

### Electricity tariffs

| Use case slug | Method | Recommended path | Level |
|---|---|---|---|
| [`get_electricity_tariffs`](#list-tariffs) | `GET` | `/v1/users/{userId}/electricity-tariffs` | Recommended |
| [`create_electricity_tariff`](#create-a-tariff) | `POST` | `/v1/users/{userId}/electricity-tariffs` | Recommended |
| [`update_existing_tariff`](#update-a-tariff) | `PUT` | `/v1/users/{userId}/electricity-tariffs/{tariffId}` | Recommended |
| [`delete_tariff`](#delete-a-tariff) | `DELETE` | `/v1/users/{userId}/electricity-tariffs/{tariffId}` | Recommended |

### Home and solar forecast

| Use case slug | Method | Recommended path | Level |
|---|---|---|---|
| [`set_home_location`](#set-the-home-location) | `PUT` | `/v1/users/{userId}/home/location` | Optional |
| [`set_solar_forecast_enabled`](#enable-the-solar-forecast) | `PUT` | `/v1/users/{userId}/home/solar-forecast` | Optional |
| [`get_solar_forecast`](#get-the-solar-forecast) | `GET` | `/v1/users/{userId}/home/solar-forecast` | Optional |

---

## Device onboarding flow

Connecting a device is a two-step process: the end customer first connects their **vendor account** (a connection), then picks one or more **devices** from that account.

```mermaid
sequenceDiagram
  participant U as End customer (HEMS app)
  participant E as epilot Integration Hub
  participant P as HEMS provider
  U->>E: get_vendors
  E->>P: GET /v1/users/{userId}/vendors
  U->>E: get_connection_options (vendorId)
  E->>P: GET /vendors/{vendorId}/connection-options
  Note over U: Renders form fields or starts the vendor login
  U->>E: establish_connection (credentials or OAuth result)
  E->>P: POST /vendors/{vendorId}/connections
  P-->>E: connectionId
  U->>E: get_vendor_devices (vendorId, connectionId)
  E->>P: GET /vendors/{vendorId}/devices
  U->>E: create_device (modelId, externalId, connectionId)
  E->>P: POST /devices
  P-->>E: device with capabilities
  Note over E: epilot stores the device as an asset entity
```

The `flow` of a vendor tells the HEMS app how to connect it:

| `flow` | Meaning |
|---|---|
| `none` | No account needed, the device can be created right away |
| `form` | The customer enters credentials or identifiers in fields returned by `get_connection_options` |
| `oidc` | The customer logs in at the vendor with OAuth2 / OpenID Connect (authorization code with PKCE) |
| `oidcProxy` | Like `oidc`, but your platform runs the OAuth exchange and returns the result |
| `ocpp` | The customer points their wallbox to your OCPP endpoint, using the values from `get_connection_options` |
| `push` | The device or meter pushes data to your platform, using the values from `get_connection_options` |

---

## Vendors and connections

### List vendors

`get_vendors` · `GET /v1/users/{userId}/vendors?category={category}`

Returns the vendors the end customer can connect. `category` filters by [device category](#device-categories).

```json
{
  "data": [
    {
      "id": "3d9f6a4e-8b2c-4e7a-b1d5-9f3e7c2a4b8d",
      "name": "Example Wallbox Cloud",
      "identifier": "example-wallbox",
      "flow": "oidc",
      "requiresLegacyOnboarding": false,
      "maturity": "live"
    }
  ],
  "cursor": null,
  "size": 1,
  "total": 1,
  "hasMoreResults": false
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable vendor ID |
| `name` | string | Display name |
| `identifier` | string | Human-readable key, used for logos and analytics |
| `flow` | enum | [Onboarding flow](#device-onboarding-flow) |
| `maturity` | enum | `live`, `beta` or `planned` |

### Get a vendor

`get_vendor` · `GET /v1/users/{userId}/vendors/{vendorId}`

Returns a single vendor object with the same shape as an item of [List vendors](#list-vendors).

### Get connection options

`get_connection_options` · `GET /v1/users/{userId}/vendors/{vendorId}/connection-options`

Describes what the HEMS app needs to show to connect this vendor. Each option has a `type` and a `data` object. Populate only the fields that apply.

```json
{
  "data": [
    {
      "type": "text",
      "data": { "name": "serialNumber", "label": "Serial number", "placeholder": "e.g. 2104-0042", "required": true }
    },
    {
      "type": "secret",
      "data": { "name": "apiKey", "label": "API key", "required": true }
    },
    {
      "type": "oidc",
      "data": {
        "clientId": "epilot-hems",
        "discoveryUrl": "https://login.vendor.example/.well-known/openid-configuration",
        "redirectUrl": "https://portal.example.com/hems/callback",
        "scopes": ["openid", "offline_access"],
        "grantType": "authorization_code"
      }
    }
  ]
}
```

| `type` | Rendered as |
|---|---|
| `text` | Text input. `readonly: true` with a `value` shows a value to copy, for example an OCPP URL |
| `secret` | Password input |
| `login` | Link to a vendor login page (`url`, `redirect`) |
| `oidc` | OAuth2 / OIDC login (`clientId`, `discoveryUrl`, `redirectUrl`, `scopes`, `grantType`) |

Supported `data` fields: `name`, `label`, `description`, `placeholder`, `value`, `readonly`, `required`, `url`, `redirect`, `clientId`, `redirectUrl`, `discoveryUrl`, `scopes`, `grantType`.

### Establish a connection

`establish_connection` · `POST /v1/users/{userId}/vendors/{vendorId}/connections`

Creates a persistent connection between the end customer and the vendor account. The body carries the flow type and, in `data`, the values collected from the connection options, keyed by each option's `name`.

```json
{
  "vendorId": "3d9f6a4e-8b2c-4e7a-b1d5-9f3e7c2a4b8d",
  "type": "form",
  "data": {
    "serialNumber": "2104-0042",
    "apiKey": "••••••••"
  }
}
```

Response:

```json
{
  "connectionId": "c0a8017e-4f1b-4b8e-9d3a-2f6e5b7c8d90",
  "vendorId": "3d9f6a4e-8b2c-4e7a-b1d5-9f3e7c2a4b8d",
  "flowOptions": [{ "name": "ocppUrl", "data": "wss://ocpp.example-hems.com/2104-0042" }]
}
```

### List connections

`get_vendor_connections` · `GET /v1/users/{userId}/vendors/connections?vendorId={vendorId}`

Returns the usable connections of the end customer, optionally filtered by vendor, as a paginated list of connection objects (`connectionId`, `vendorId`, `flowOptions`). The HEMS app uses it to reuse an existing vendor account instead of asking the customer to log in again.

### Hosted connection sessions

`create_connection_session` · `POST /v1/users/{userId}/connections/sessions`
`create_connection_repair_session` · `POST /v1/users/{userId}/connections/{connectionId}/sessions`

If your platform has its own hosted connect UI, the HEMS app can open it in a popup instead of rendering the connection options itself. The repair variant re-authenticates an existing connection, for example after a vendor token expired.

Request:

```json
{
  "vendorId": "3d9f6a4e-8b2c-4e7a-b1d5-9f3e7c2a4b8d",
  "redirectUri": "https://portal.example.com/hems/connected",
  "popup": true,
  "language": "de"
}
```

Response:

```json
{
  "sessionId": "sess_8f2a",
  "connectUrl": "https://connect.example-hems.com/s/sess_8f2a"
}
```

Redirect to `redirectUri` when the customer finishes or cancels. `language` defaults to `de`.

### Delete a connection

`delete_connection` · `DELETE /v1/users/{userId}/vendors/{vendorId}/connections/{connectionId}`

Removes the vendor connection. Return `204 No Content` on success.

---

## Devices

### Discover vendor devices

`get_vendor_devices` · `GET /v1/users/{userId}/vendors/{vendorId}/devices?connectionId={connectionId}`

Lists the devices found in a connected vendor account that the customer can add.

```json
{
  "data": [
    {
      "name": "Garage wallbox",
      "text": "Pulsar Plus, SN 2104-0042",
      "externalId": "2104-0042",
      "available": true,
      "connectionId": "c0a8017e-4f1b-4b8e-9d3a-2f6e5b7c8d90",
      "model": { "id": "9a4d6c8e-f2b7-4e5a-83d1-7b6f9a4e2c9f", "name": "Pulsar Plus", "category": "wallbox" }
    }
  ]
}
```

`available: false` marks a device that is already added or cannot be added. epilot shows it disabled.

### Create a device

`create_device` · `POST /v1/users/{userId}/devices`

Registers a device for the end customer.

```json
{
  "name": "Garage wallbox",
  "externalId": "2104-0042",
  "modelId": "9a4d6c8e-f2b7-4e5a-83d1-7b6f9a4e2c9f",
  "connectionId": "c0a8017e-4f1b-4b8e-9d3a-2f6e5b7c8d90"
}
```

Returns the created [device](#device-object). epilot stores the device as an **asset** entity in the energy supplier's epilot organization, so it shows up in epilot 360 next to the customer's contracts and meters.

### List devices

`list_devices` · `GET /v1/users/{userId}/devices`

Returns a paginated list of the end customer's [devices](#device-object), including their capabilities. The HEMS dashboard is built from this call, so keep it fast and include current capability data.

### Get a device

`get_device` · `GET /v1/users/{userId}/devices/{deviceId}`

Returns a single [device](#device-object).

### Update a device

`update_device` · `PATCH /v1/users/{userId}/devices/{deviceId}`

```json
{ "name": "Garage wallbox" }
```

### Delete a device

`delete_device` · `DELETE /v1/users/{userId}/devices/{deviceId}?force={force}`

Removes the device. If resetting the device at the vendor fails, return `409 Conflict` with an `errorCode`. The HEMS app then asks the customer and retries with `force=true`, which must remove the device on your side regardless of the vendor result.

### Device object

```json
{
  "id": "5d8e2a71-1f46-4c9b-a3e8-6b0d4f9c2a17",
  "name": "Garage wallbox",
  "externalId": "2104-0042",
  "model": {
    "id": "9a4d6c8e-f2b7-4e5a-83d1-7b6f9a4e2c9f",
    "name": "Pulsar Plus",
    "category": "wallbox",
    "maturity": "live",
    "vendor": { "id": "3d9f6a4e-8b2c-4e7a-b1d5-9f3e7c2a4b8d", "name": "Example Wallbox Cloud" }
  },
  "capabilities": [
    { "name": "core", "data": { "connectivityStatus": "online", "lastUpdate": "2026-12-01T07:30:00.000Z" } },
    { "name": "on-off", "data": { "state": "on" } },
    { "name": "display-charging-state", "data": { "chargingState": "charging" } },
    { "name": "set-charging-power", "data": { "desiredAmperage": 16 }, "options": { "min": 6, "max": 32 } },
    {
      "name": "solar-optimization",
      "data": { "enabled": false },
      "interventions": [{ "id": "home-location-required" }]
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Device ID in your platform |
| `name` | string | Display name, editable by the customer |
| `externalId` | string | ID of the device at the vendor, for example a serial number |
| `model` | object | `id`, `name`, `category`, `maturity` and `vendor` (`id`, `name`) |
| `capabilities` | array | What the device can show and do. See [Capabilities](#capabilities) |

### Device categories

| `category` | Examples |
|---|---|
| `electricMeter` | Smart meter, inverter, grid meter |
| `powerStorage` | Home battery |
| `wallbox` | EV charger, OCPP wallbox |
| `car` | Electric vehicle |
| `heatPump` | Heat pump |
| `heatingRod` | Heating rod, PV heater |
| `switch` | Smart plug, relay |
| `dishwasher` | Connected household appliances |

---

## Capabilities

A capability is one thing a device can show or do. Every capability has:

| Field | Description |
|---|---|
| `name` | Kebab-case capability name, for example `on-off` |
| `data` | Current state of the capability |
| `options` | Allowed values and limits, for example `{ "min": 6, "max": 32 }` |
| `interventions` | Actions the customer has to take before the capability works. Each intervention has a stable `id` that epilot maps to a guided flow. See [Interventions](#interventions) |

epilot reads capabilities from `list_devices` and `get_device` and decides which widgets and controls to render. A device without a given capability does not get that control, so new device types work as soon as they report known capabilities.

### Execute a capability

`execute_capability` · `PUT /v1/users/{userId}/devices/{deviceId}/{capability}`

Changes the state of one capability. The body is the update data of that capability (see the table below). Return a `2xx` status once the change is accepted. If the vendor applies it asynchronously, the new state shows up in the next `get_device`; until then, the HEMS app keeps showing the requested state.

```http
PUT /v1/users/{userId}/devices/5d8e2a71-1f46-4c9b-a3e8-6b0d4f9c2a17/on-off
Content-Type: application/json

{ "state": "off" }
```

Each controllable capability also has its own use case `execute_capability_<name>` (snake case, for example `execute_capability_set_charge_limit`). It calls the same path with the capability name filled in and lets the integration map the body per capability.

### Interventions

Report an intervention on the capability it blocks. epilot has guided flows for these IDs and shows a generic hint for any other ID:

| Intervention `id` | Meaning |
|---|---|
| `home-location-required` | The home location is missing (needed for solar optimization and "at home" detection) |
| `connector-type-required` | The wallbox connector type is missing |
| `measurement-purpose-required` | It is unclear what a meter measures (household, PV, device) |
| `target-charging-setup-required` | Battery capacity or consumption is missing for target charging |
| `certificate-required` | A certificate must be installed on the device |
| `email-verification-required` | The customer must confirm their email at the vendor |
| `authentication-required` | The vendor login expired and must be renewed (see [repair sessions](#hosted-connection-sessions)) |
| `missing-scopes-required` | The vendor login lacks permissions and must be granted again |
| `approval-required` | The customer must approve access in the vendor app |
| `subscription-upgrade-required` | The feature needs a paid vendor subscription |

### Capability reference

#### Controllable capabilities

The use case slug of each capability is `execute_capability_` plus the capability name in snake case, for example `set-charge-limit` → `execute_capability_set_charge_limit`.

| Capability | Update body | Notes |
|---|---|---|
| `on-off` | `{ "state": "on" }` | Switch a device or charging on or off. `state`: `on` or `off` |
| `preferred-operating-mode` | `{ "mode": "smartControl" }` | The Smart / Manual choice shown to the customer. `mode`: `smartControl`, `manualControl` or `monitoring` |
| `smart-mode` | `{ "enabled": true }` | Master switch for all optimizations (surplus, price, target) |
| `charging-mode` | `{ "chargingMode": "clever" }` | Charging strategy of a wallbox or car. `chargingMode`: `clever`, `casual` or `chargeAlways` |
| `set-charge-limit` | `{ "chargeLimit": 90 }` | Maximum state of charge in % |
| `set-charging-power` | `{ "desiredAmperage": 16 }` | Charging current in A |
| `target-charging` | `{ "enabled": true, "targetSoC": 80 }` | Reach a state of charge by a time. Read data adds `executionTime`, `weekDays`, `type`, `targetDate`, `currentSoC`, `hasReachedTarget` |
| `target-control` | `{ "enabled", "startTime", "endTime", "targetRuntime", "weekDays", "type", "useSmartChargePlan", "sendPushNotification", "enableTargetControlLimit" }` | Run a device for a target runtime within a time window |
| `time-control` | `{ "schedules": [...] }` | Fixed on/off schedules. Read data adds `nextSchedule` |
| `solar-optimization` | `{ "enabled": true, "ratedCapacity": 3700, "sunShare": 50 }` | Run on solar surplus |
| `sun-share` | `{ "sunShare": 50 }` | Minimum share of solar power in % |
| `rated-capacity` | `{ "ratedCapacity": 3700 }` | Rated power of the device in W |
| `price-control` | `{ "enabled": true, "threshold": 25 }` | Run when the dynamic electricity price is below a threshold |
| `priority` | `{ "priority": 1 }` | Order in which devices get surplus power |
| `boost` | `{ "enabled": true }` | Override smart control and run at full power now |
| `battery-capacity` | `{ "batteryCapacity": 45000 }` | Usable battery capacity in Wh |
| `consumption` | `{ "consumption": 130 }` | Vehicle consumption in 0.1 kWh per 100 km (130 = 13 kWh/100 km) |
| `home-location` | `{ "street", "postalCode", "city", "latitude", "longitude" }` | Where the device is located, used to detect "at home" |

#### Read-only capabilities

| Capability | `data` | Shown as |
|---|---|---|
| `core` | `{ "connectivityStatus": "online", "lastUpdate": "..." }` | Online status on every device. `connectivityStatus`: `online`, `offline` or `connecting` |
| `is-main-device` | `{ "isMainDevice": true }` | Marks the meter or inverter that measures the household |
| `display-grid-power` | `{ "gridPower": -420 }` | Grid power in W. Positive = consumption from the grid, negative = feed-in |
| `display-solar-power` | `{ "solarPower": 5820 }` | PV production in W |
| `display-battery-state` | `{ "state": "charging", "chargingPower": 720 }` | Battery state and power in W |
| `display-soc` | `{ "soc": 72 }` | State of charge in % |
| `display-charging-state` | `{ "chargingState": "charging" }` | Wallbox or car charging state: `noCarConnected`, `awaitingStart`, `waitingOnCar`, `charging`, `completed`, `error`, `waitingForStatus` |
| `display-estimated-range` | `{ "range": 168 }` | Estimated range in km |
| `display-temperature` | `{ "temperature": 28 }` | Temperature in °C |
| `location-detection` | `{ "latitude", "longitude", "atHome": true }` | Whether a car is at home |

Use the capability names above where they fit, so devices work without extra mapping. Tell us about capabilities your platform offers beyond this list.

---

## Energy data

### Daily energy data

`get_daily_energy_data` · `GET /v1/users/{userId}/energy-data/daily?date=2026-12-01`

Returns one day in 5-minute intervals for the household and per device.

```json
{
  "date": "2026-12-01",
  "summary": {
    "gridConsumptionWh": 4210,
    "gridFeedInWh": 1830,
    "productionWh": 9650,
    "batteryChargedWh": 3100,
    "batteryDischargedWh": 2700,
    "costs": { "gridConsumptionCosts": 1.37, "gridFeedInRevenue": 0.15, "totalSavings": 2.91, "pvSavings": 2.48 }
  },
  "intervals": [
    {
      "timestamp": "2026-12-01T11:00:00.000Z",
      "gridConsumptionWatt": 0,
      "productionWatt": 5820,
      "batteryStateOfChargePercent": 72,
      "batteryChargingWatt": 720,
      "batteryDischargingWatt": 0,
      "devices": [{ "deviceId": "5d8e2a71-1f46-4c9b-a3e8-6b0d4f9c2a17", "name": "Garage wallbox", "category": "wallbox", "consumptionWh": 308 }]
    }
  ],
  "devices": [
    {
      "deviceId": "5d8e2a71-1f46-4c9b-a3e8-6b0d4f9c2a17",
      "name": "Garage wallbox",
      "category": "wallbox",
      "totalConsumptionWh": 11200,
      "costs": 1.12,
      "savings": 2.48,
      "activities": []
    }
  ]
}
```

### Consolidated energy data

`get_consolidated_energy_data` · `GET /v1/users/{userId}/energy-data/period?date=2026-12-01&period=monthly`

Aggregates for longer periods. `period` is `weekly`, `monthly` or `yearly`, and `date` is any day within the period.

```json
{
  "date": "2026-12-01",
  "period": "monthly",
  "summary": { "gridConsumptionWh": 152000, "gridFeedInWh": 48000, "productionWh": 210000, "batteryChargedWh": 61000, "batteryDischargedWh": 58000, "costs": { "gridConsumptionCosts": 49.35, "gridFeedInRevenue": 3.84, "totalSavings": 61.2, "pvSavings": 52.1 } },
  "consolidatedIntervals": [
    { "date": "2026-12-01", "gridConsumptionWh": 4210, "gridFeedInWh": 1830, "productionWh": 9650, "batteryChargedWh": 3100, "batteryDischargedWh": 2700, "costs": { "gridConsumptionCosts": 1.37, "gridFeedInRevenue": 0.15, "totalSavings": 2.91, "pvSavings": 2.48 } }
  ],
  "devices": []
}
```

---

## Electricity tariffs

Tariffs let your platform calculate costs and savings and run price-based control. Because the supplier's contracts live in epilot, tariffs can be kept in sync with the customer's actual contract.

### List tariffs

`get_electricity_tariffs` · `GET /v1/users/{userId}/electricity-tariffs`

```json
[
  { "id": "trf_1", "from": "2026-01-01T00:00:00.000Z", "to": null, "priceType": "fix", "type": "buy", "price": 32.47, "baseFee": 12.5, "gridFee": null, "bettingZone": null, "variablePriceComponents": null },
  { "id": "trf_2", "from": "2026-01-01T00:00:00.000Z", "to": null, "priceType": "fix", "type": "sell", "price": 8 }
]
```

| Field | Description |
|---|---|
| `from`, `to` | Validity period. `to: null` means open-ended |
| `type` | `buy` (consumption), `sell` (feed-in), `referenceBuy`, `referenceSell` (comparison tariffs for savings) |
| `priceType` | `fix` or `dynamic`. Dynamic tariffs follow the exchange price of the `bettingZone` (bidding zone, for example `DE-LU`) |
| `price` | Energy price in ct/kWh |
| `baseFee`, `gridFee` | Base fee and grid fee |
| `variablePriceComponents` | Additional price components with time-based rules, for example time-of-use network charges |

### Create a tariff

`create_electricity_tariff` · `POST /v1/users/{userId}/electricity-tariffs`

Body: a tariff object without `id`. `from`, `priceType` and `type` are required.

### Update a tariff

`update_existing_tariff` · `PUT /v1/users/{userId}/electricity-tariffs/{tariffId}`

Body: the full tariff object without `id`.

### Delete a tariff

`delete_tariff` · `DELETE /v1/users/{userId}/electricity-tariffs/{tariffId}`

---

## Home and solar forecast

### Set the home location

`set_home_location` · `PUT /v1/users/{userId}/home/location`

```json
{ "latitude": 52.52, "longitude": 13.405, "street": "Alexanderplatz 1", "postalCode": "10178", "city": "Berlin" }
```

`latitude` and `longitude` are required. The location is needed before a solar forecast can be generated.

### Enable the solar forecast

`set_solar_forecast_enabled` · `PUT /v1/users/{userId}/home/solar-forecast`

```json
{ "enabled": true }
```

### Get the solar forecast

`get_solar_forecast` · `GET /v1/users/{userId}/home/solar-forecast`

```json
{
  "enabled": true,
  "trainingDays": 14,
  "maxTrainingDays": 30,
  "sunrise": "2026-12-01T06:58:00.000Z",
  "sunset": "2026-12-01T15:02:00.000Z",
  "meanError": 0.08,
  "production": [{ "time": "2026-12-01T11:00:00.000Z", "value": 2.41 }],
  "forecastToday": [{ "time": "2026-12-01T11:00:00.000Z", "value": 2.6 }],
  "forecastTomorrow": [{ "time": "2026-12-02T11:00:00.000Z", "value": 2.2 }],
  "weatherToday": [{ "time": "2026-12-01T11:00:00.000Z", "clouds": 8 }],
  "weatherTomorrow": [{ "time": "2026-12-02T11:00:00.000Z", "clouds": 18 }]
}
```

Hourly points, values in kWh. `production` holds measured values so far (`null` for hours that have not happened yet). `trainingDays` and `meanError` tell the customer how accurate the forecast already is.

---

## Live data

The HEMS dashboard refreshes by calling `list_devices` and `get_device`, so the `display-*` capabilities must always carry the latest known values.

For a live power flow view with second-level updates, epilot can additionally consume a telemetry stream from your platform, for example through a Kafka-compatible event hub. Each event carries the device ID and the changed capability values. Contact us to agree on the stream format.

## Errors

```json
{
  "errorCode": "vendorCommunicationError",
  "message": "The vendor cloud did not respond.",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

| Status | When |
|---|---|
| `400` | Invalid request body or parameters |
| `401` / `403` | Invalid or expired client token |
| `404` | Unknown user, device, vendor, connection or tariff |
| `409` | Conflict, for example a device reset failed during delete |
| `429` | Rate limit exceeded |
| `502` | The vendor cloud failed or throttled the request |

Use the same `errorCode` values for the same problem across endpoints. epilot shows translated, customer-friendly messages per `errorCode` and includes the `traceId` in support requests.

## User lifecycle

Your platform owns the `userId` and stores it on the end customer's HEMS connection in epilot. Either create users on first use of an unknown `userId`, or offer a provisioning endpoint that epilot calls once when a portal user activates HEMS. Offer `DELETE /v1/users/{userId}` so a user and all their data can be removed, for example after a contract ends or on a GDPR request.

## Provider checklist

- [ ] OAuth2 client credentials token endpoint, separate credentials per environment
- [ ] All [required](#endpoint-overview) endpoints, scoped to `/v1/users/{userId}`
- [ ] Devices expose `capabilities[]` with `core` and the matching `display-*` capabilities
- [ ] `PUT /devices/{deviceId}/{capability}` for every controllable capability
- [ ] Interventions with stable `id`s for actions the customer must take
- [ ] Stable `errorCode` and `traceId` in all errors, `409` on delete conflicts
- [ ] Energy data and tariffs for the energy dashboard (recommended)
- [ ] An OpenAPI description of your API, so we can generate the Integration Hub use cases and types

## Become a HEMS provider

Send us your API documentation or OpenAPI file and a sandbox account. We set up a HEMS connector integration in the Integration Hub, map your endpoints to the use cases on this page and test the full onboarding and control flow in a demo portal with you.

Related pages:

- [Integration Toolkit overview](/docs/integrations/integration-toolkit/overview)
- [Integration Toolkit configuration](/docs/integrations/integration-toolkit/configuration)
- [Portal extensions](/docs/apps/components/portal-extension)
