# Tech Stack and Architecture Recommendations

## Core Decisions

### Language / Runtime: TypeScript (Node.js)

- JSON is the native format across all layers (ChirpStack events, HA discovery, templates) — no serialization cost.
- Mature MQTT client (`mqtt` npm package) with clean async API.
- Easy YAML templating (js-yaml or yaml package).
- Runs well in a lightweight Alpine container.

### MQTT: Single Subscriber Pattern

The bridge is a **pure subscriber** — it receives event data and publishes discovery/state payloads. It never needs to publish into the ChirpStack event topic (that direction is for downlink commands, which this bridge doesn't handle in the MVP).

### Device Templates: File-based YAML

Templates are loaded from a YAML file at startup, indexed by `dev_eui`. No database needed for this scope.

### Configuration: ENV + Single YAML

Two configs:
- `.env` for secrets (MQTT credentials) — injected at runtime.
- `bridge.yaml` for structural config (topics, which template file to load, prefix settings).

---

## High-level Architecture

```
┌─────────────────┐        MQTT         ┌──────────────────┐
│   ChirpStack    │ ──event/up─────────→│                  │
│    MQTT broker  │                      │                  │
│                 │                      │                  │
│                 │                      │                  │
│  device event   │ ←──state/config─────│  Home Assistant  │
│                 │                      │      MQTT broker │
└─────────────────┘                      └──────────────────┘
                                                  ↑
                                              MQTT
                                                  ↑
                                          ┌───────────┐
                                          │           │
                                          │  Bridge   │
                                          │  (MQTT    │
                                          │   client  │
                                          │   both)   │
                                          │           │
                                          └─────┬─────┘
                                                │
                                          YAML templates
                                          device-config.yaml
```

### Module Breakdown

```
src/
├── main.ts             # Entry point: wire everything together
├── config/
│   ├── bridge.ts       # Load bridge.yaml + merge with env vars
│   └── types.ts        # TypeScript interfaces for config
├── mqtt/
│   ├── chirpstack.ts   # Connect to ChirpStack MQTT, subscribe to events
│   ├── homeassistant.ts # Connect to / publish to HA MQTT
│   └── client.ts       # Shared MQTT client setup (reconnect logic)
├── templates/
│   ├── load.ts         # Read device-config.yaml, build dev_eui index
│   ├── matcher.ts      # Match incoming event's dev_eui to device config
│   └── types.ts        # TypeScript interfaces for template schema
├── bridge/
│   ├── handler.ts      # Core: when event arrives → lookup template → publish
│   ├── config-pub.ts   # Generate & publish MQTT discovery config payloads
│   └── state-pub.ts    # Generate & publish MQTT state payloads
├── utils/
│   └── logger.ts       # Structured logger (pino or winston)
└── types/
    ├── chirpstack.ts   # Full ChirpStack v4 event type
    └── homeassistant.ts # HA MQTT discovery config type
```

---

## Config Schema

```yaml
# bridge.yaml
chirpstack:
  mqtt:
    host: "localhost"
    port: 1883
    client_id: "home-bridge"
    topic_pattern: "application/{app_id}/device/+/event/up"
    
homeassistant:
  mqtt:
    host: "localhost"
    port: 1883
    client_id: "home-bridge"
    discovery_topic_prefix: "homeassistant"
    state_topic_prefix: "home-lorawan/device"

templates:
  file: "./device-config.yaml"

logging:
  level: "info"
  format: "json"
```

---

## Event Flow (Step by Step)

1. **Startup**
   - Load `bridge.yaml` → get MQTT endpoints + paths
   - Load `device-config.yaml` → index by `dev_eui` to a `Map<string, DeviceConfig>`

2. **Connect**
   - MQTT client A → ChirpStack broker, subscribe to event topic(s)
   - MQTT client B → Home Assistant broker, ready to publish

3. **Event arrives** (a LoRaWAN uplink)
   - Handler extracts `dev_eui` from `up.metadata.dev_eui`
   - Lookup in template map
   - For each matched endpoint:
     - Extract field value from `decoded_payload` (or skip if undefined)
     - Publish **state** to `home-lorawan/device/{dev_eui}/{field_name}`
     - Publish **config** to `homeassistant/{sensor_type}/{node}_{object}/config`
       - Only publish config once per entity (idempotent — HA ignores updates)

4. **Config publish dedup**
   - On startup, publish configs for all entities in the template
   - On reconnect, skip config publish (HA still has it) — or track what's been sent in memory

---

## MQTT Client Details

### ChirpStack Client
```typescript
const chirpstackClient = mqtt.connect('mqtt://localhost:1883', {
  username: 'bridge-user',          // from env: CHIRPSTACK_MQTT_USER
  password: process.env.CHIRPSTACK_MQTT_PASS,
  clientId: 'home-bridge',
  reconnectPeriod: 5000,            // auto-reconnect
});

chirpstackClient.subscribe(
  'application/home-lorawan/device/+/event/up',
  { qos: 0 }                       // qos 0 is fine — lost events are stale
);
```

### Home Assistant Client
```typescript
const haClient = mqtt.connect('mqtt://localhost:1883', {
  username: 'ha-bridge',            // from env: HA_MQTT_USER
  password: process.env.HA_MQTT_PASS,
  clientId: 'home-bridge',
  reconnectPeriod: 5000,
});
```

Both clients are created independently — if ChirpStack goes down we still publish to HA.

---

## Template Matching Logic

```typescript
// Inside device-config.yaml:
// devices → [ { dev_eui, name, manufacturer, endpoints: [...] } ]

// After loading:
const deviceIndex = new Map<string, DeviceEntry>();
for (const entry of yaml.devices) {
  deviceIndex.set(entry.dev_eui, entry);
}

// When event arrives:
function handleEvent(uplink: ChirpStackUplink) {
  const devEui = uplink.metadata.dev_eui;
  const device = deviceIndex.get(devEui);
  if (!device) return;                      // Unknown device — ignore

  for (const ep of device.endpoints) {
    const value = extractField(uplink.decoded_payload, ep.field);
    publishState(device, ep, value);
  }
}
```

---

## Deployment

### Docker Compose (minimal)
```yaml
version: "3.8"
services:
  chirpstack-homeassistant-bridge:
    build: .
    restart: unless-stopped
    env_file: .env
    volumes:
      - ./device-config.yaml:/app/device-config.yaml:ro
```

### Dockerfile
```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY src/ ./src/
USER node
CMD ["node", "src/main.ts"]
```

---

## What to Avoid in the MVP

- **gRPC to ChirpStack** — the bridge only needs MQTT events, not device creation/management.
- **WebSocket or polling** — MQTT pub/sub is the native integration mechanism.
- **Database** — templates are small and static. YAML files are sufficient.
- **Two-way downlink** — not in scope for the first version.
- **Web UI or dashboard** — the only UI is Home Assistant.

---

## MVP Scope

| Feature | Status |
|---|---|
| Subscribe to ChirpStack MQTT event topic | In scope |
| Load device templates from YAML | In scope |
| Publish HA MQTT discovery config | In scope |
| Publish HA MQTT state payloads | In scope |
| Config per endpoint field (temp, humidity, battery, motion) | In scope |
| Shared device block across entities | In scope |
| Auto-reconnect on MQTT disconnect | In scope |
| Logging (info level for events) | In scope |
| gRPC device creation from template | Out of scope |
| Downlink command support | Out of scope |
| Web dashboard for template editing | Out of scope |
| Hot-reload of device-config.yaml | Nice-to-have later |
| Multiple ChirpStack apps / multiple devices | In scope (multi-dev) |
