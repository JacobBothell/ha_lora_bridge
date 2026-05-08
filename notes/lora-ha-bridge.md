# LoRaWAN → Home Assistant Bridge

## ChirpStack v4 Uplink Event JSON

ChirpStack v4 ships uplink events via its integration profile (typically MQTT) to the topic `application/{application_id}/device/{dev_eui}/event/up`.

Here is the full payload structure for a **TTI KP004-EXT occupancy sensor** with LoRaWAN Class A:

```json
{
  "up": {
    "metadata": {
      "dev_eui": "0173a32000018c0b",
      "dev_addr": "26010abc",
      "port": 10,
      "sku": "TTI-KP004-EXT",
      "created_at": "2024-12-24T10:00:00Z"
    },
    "frm_payload": "AwHw/gM=",
    "rx_info_list": [
      {
        "metadata": {
          "rssi": -65,
          "snr": 7.0,
          "gateway_ids": {
            "gateway_eui": "70b3d50d0001a3a4"
          }
        },
        "name": "gateway-01",
        "location": { "latitude": 40.7128, "longitude": -74.0060 }
      }
    ],
    "tx_info": {
      "frequency": 902300000,
      "data_rate": { "lora": { "bandwidth": 125000, "spreading_factor": 7 } }
    },
    "device": {
      "dev_eui": "0173a32000018c0b",
      "name": "motion-sensor-hallway",
      "application_ids": { "application_id": "home-lorawan" }
    },
    "decoded_payload": {
      "battery": 98,
      "motion": true,
      "temperature": 21.3,
      "humidity": 45.2
    },
    "tags": { "device_name": "motion-sensor-hallway" }
  }
}
```

### TTI KP004-EXT field mapping

| Field | Type | Sensor Meaning |
|---|---|---|
| `battery` | int (0-100) | Battery % |
| `motion` | bool | Occupancy: true = present, false = vacant |
| `temperature` | float (°C) | Ambient temperature |
| `humidity` | float (%) | Relative humidity |
| `firmware.major` | int | Firmware version (minor) |

---

## Device Template (YAML)

```yaml
devices:
  - dev_eui: "0173a32000018c0b"
    name: "Hallway Motion Sensor"
    device_class: "occupancy"
    manufacturer: "TTI"
    model: "KP004-EXT"
    hw_version: "1.0"
    endpoints:
      - field: "motion"
        entity_type: "binary_sensor"
        name: "Occupancy"
        state_topic_postfix: "occupancy"
        value_template: "{{ value_json.motion }}"
        payload_on: true
        payload_off: false
        device_class: "occupancy"
      - field: "battery"
        entity_type: "sensor"
        name: "Battery"
        state_topic_postfix: "battery"
        unit_of_measurement: "%"
        device_class: "battery"
        value_template: "{{ value_json.battery }}"
      - field: "temperature"
        entity_type: "sensor"
        name: "Temperature"
        state_topic_postfix: "temperature"
        unit_of_measurement: "°C"
        device_class: "temperature"
        value_template: "{{ value_json.temperature }}"
        state_class: "measurement"
      - field: "humidity"
        entity_type: "sensor"
        name: "Humidity"
        state_topic_postfix: "humidity"
        unit_of_measurement: "%"
        device_class: "humidity"
        value_template: "{{ value_json.humidity }}"
        state_class: "measurement"
```

---

## Generated MQTT Discovery Payloads (from template)

Given the template above, the bridge publishes:

### 3a. Occupancy Binary Sensor -- discovery `config`

**Topic:** `homeassistant/binary_sensor/home-lorawan-motion-sensor-hallway-occupancy/config`

**Payload:**
```json
{
  "name": "Hallway Motion Sensor Occupancy",
  "device": {
    "name": "Hallway Motion Sensor",
    "mf": "TTI",
    "mdl": "KP004-EXT",
    "sw_version": "1.0.0",
    "hw_version": "1.0",
    "identifiers": ["0173a32000018c0b"],
    "connections": [["mac", "0173a32000018c0b"]]
  },
  "state_topic": "home-lorawan/device/0173a32000018c0b/occupancy",
  "payload_on": true,
  "payload_off": false,
  "device_class": "occupancy",
  "unique_id": "home-lorawan_0173a32000018c0b_occupancy",
  "object_id": "home-lorawan_motion_sensor_hallway_occupancy"
}
```

### 3b. Occupancy Binary Sensor -- state

**Topic:** `home-lorawan/device/0173a32000018c0b/occupancy`

**Payload:** `true`

### 3c. Battery Sensor -- discovery `config`

**Topic:** `homeassistant/sensor/home-lorawan-motion-sensor-hallway-battery/config`

**Payload:**
```json
{
  "name": "Hallway Motion Sensor Battery",
  "device": {
    "name": "Hallway Motion Sensor",
    "mf": "TTI",
    "mdl": "KP004-EXT",
    "sw_version": "1.0.0",
    "hw_version": "1.0",
    "identifiers": ["0173a32000018c0b"],
    "connections": [["mac", "0173a32000018c0b"]]
  },
  "state_topic": "home-lorawan/device/0173a32000018c0b/battery",
  "unit_of_measurement": "%",
  "device_class": "battery",
  "unique_id": "home-lorawan_0173a32000018c0b_battery",
  "value_template": "{{ value_json.battery }}"
}
```

### 3d. Battery Sensor -- state

**Topic:** `home-lorawan/device/0173a32000018c0b/battery`

**Payload:** `98`

### 3e. Temperature Sensor -- discovery `config`

**Topic:** `homeassistant/sensor/home-lorawan-motion-sensor-hallway-temperature/config`

**Payload:**
```json
{
  "name": "Hallway Motion Sensor Temperature",
  "device": {
    "name": "Hallway Motion Sensor",
    "mf": "TTI",
    "mdl": "KP004-EXT",
    "sw_version": "1.0.0",
    "hw_version": "1.0",
    "identifiers": ["0173a32000018c0b"],
    "connections": [["mac", "0173a32000018c0b"]]
  },
  "state_topic": "home-lorawan/device/0173a32000018c0b/temperature",
  "unit_of_measurement": "°C",
  "device_class": "temperature",
  "state_class": "measurement",
  "unique_id": "home-lorawan_0173a32000018c0b_temperature",
  "value_template": "{{ value_json.temperature }}"
}
```

### 3f. Humidity Sensor -- discovery `config`

**Topic:** `homeassistant/sensor/home-lorawan-motion-sensor-hallway-humidity/config`

**Payload:**
```json
{
  "name": "Hallway Motion Sensor Humidity",
  "device": {
    "name": "Hallway Motion Sensor",
    "mf": "TTI",
    "mdl": "KP004-EXT",
    "sw_version": "1.0.0",
    "hw_version": "1.0",
    "identifiers": ["0173a32000018c0b"],
    "connections": [["mac", "0173a32000018c0b"]]
  },
  "state_topic": "home-lorawan/device/0173a32000018c0b/humidity",
  "unit_of_measurement": "%",
  "device_class": "humidity",
  "state_class": "measurement",
  "unique_id": "home-lorawan_0173a32000018c0b_humidity",
  "value_template": "{{ value_json.humidity }}"
}
```

---

## Translation Chain

```
ChirpStack v4 MQTT event
  → topic: application/{app_id}/device/{dev_eui}/event/up
  ↓
Bridge subscribes on MQTT broker, extracts decoded_payload
  ↓
Templates match dev_eui → look up device config
  ↓
For each endpoint field, publish TWO MQTT topics:
  - config:  homeassistant/{sensor_type}/{node_id}/{object_id}/config
    (JSON doc with entity config -- sets up entity in HA)
  - state:   home-lorawan/device/{dev_eui}/{field_name}
    (the raw/templated value)
  ↓
HA MQTT integration auto-discovers entities
  ↓
All entities share one device block (identifiers + connections)
```

---

## ChirpStack v4 API Key Authentication

All REST API requests use an API key via the `X-API-Key` header.

The API key is assigned to an organization, a network server, or a user.
The key has permissions (`api_keys`) with an `object_id` and a list of `scopes`:

```json
{
  "id": "0193f653-86a6-72a1-bd39-d0a03b06d816",
  "name": "home-bridge",
  "api_key": "abc123DEF456ghi789JKL012mno345PQR",
  "organization_id": "0193f650-0000-0000-0000-000000000000",
  "scopes": [
    "api_keys:read",
    "api_keys:write",
    "organizations:read",
    "organizations:write",
    "applications:read",
    "applications:write",
    "device-profiles:read",
    "device-profiles:write",
    "integration-profiles:read",
    "integration-profiles:write"
  ]
}
```

---

## ChirpStack v4 Docker Stack Overview

A typical ChirpStack v4 stack (docker-compose) includes:

| Service | Role |
|---|---|
| `chirpstack` | Main app (API, event router, session management) |
| `chirpstack-gateway-bridge` | Forward gateway packets to ChirpStack |
| `mosquitto` | Internal MQTT broker |
| `postgresql` | Metadata storage |
| `redis` | Event cache & rate limiting |
| `chirpstack-network-server` | Network server (MAC commands, downlink) |
| `chirpstack-application-server` | Application server (device profiles, integration) |
| `chirpstack-gateway-configuration-server` | Static config for gateways |

The MQTT broker for events is internal Mosquitto. To connect a bridge as an external MQTT client, you need to:

1. Create an MQTT client user in ChirpStack v4 (via `chirpstack` config or CLI)
2. Enable the MQTT backend in the integration profile
3. Publish or subscribe to the right topic patterns

---

## MQTT Topic Patterns

| Direction | Pattern |
|---|---|
| Subscribe | `application/{application_id}/device/{dev_eui}/event/#` |
| Subscribe | `application/{application_id}/device/{dev_eui}/status/#` |
| Subscribe | `application/{application_id}/device/{dev_eui}/command/down/req` |
| Publish | `homeassistant/binary_sensor/{node}_{object}/config` |
| Publish | `homeassistant/sensor/{node}_{object}/config` |
| Publish | `home-lorawan/device/{dev_eui}/{field}` |

---

## LoRaWAN-to-Bridge Comparison

| Feature | ChirpStack v4 | TTN v3 |
|---|---|---|
| Up topic | `application/{id}/device/{dev}/event/up` | `v3/{app}/devices/{dev}/down/convert` |
| Device profile | `device_profiles` API | `device_profiles` API |
| Integration | MQTT/Kafka/HTTP | MQTT/Kafka/HTTP |
| MQTT broker | Built-in (Mosquitto) | External / built-in |
| Decoded payload | JSON (if decoder set) | JSON (if decoder set) |
| gRPC API | Full admin over gRPC | gRPC REST |

---

## Device Template YAML

The full template from above, ready to use:

```yaml
devices:
  - dev_eui: "0173a32000018c0b"
    name: "Hallway Motion Sensor"
    device_class: "occupancy"
    manufacturer: "TTI"
    model: "KP004-EXT"
    hw_version: "1.0"
    endpoints:
      - field: "motion"
        entity_type: "binary_sensor"
        name: "Occupancy"
        state_topic_postfix: "occupancy"
        value_template: "{{ value_json.motion }}"
        payload_on: true
        payload_off: false
        device_class: "occupancy"
      - field: "battery"
        entity_type: "sensor"
        name: "Battery"
        state_topic_postfix: "battery"
        unit_of_measurement: "%"
        device_class: "battery"
        value_template: "{{ value_json.battery }}"
      - field: "temperature"
        entity_type: "sensor"
        name: "Temperature"
        state_topic_postfix: "temperature"
        unit_of_measurement: "°C"
        device_class: "temperature"
        value_template: "{{ value_json.temperature }}"
        state_class: "measurement"
      - field: "humidity"
        entity_type: "sensor"
        name: "Humidity"
        state_topic_postfix: "humidity"
        unit_of_measurement: "%"
        device_class: "humidity"
        value_template: "{{ value_json.humidity }}"
        state_class: "measurement"
```
