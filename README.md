# ESPHome Gimdow BLE

External ESPHome component for direct local BLE control of supported Gimdow/Tuya smart locks.

## Supported lock profiles

| `model` | Tested/product profile | Protocol |
|---|---|---|
| `a1_pro_max` | Gimdow A1 PRO MAX / `rlyxv7pe` | Tuya BLE v3, service `0x1910` |
| `a1_ultra` | Gimdow/Raykube A1 Ultra / `hc7n0urm` | TuyaOS FD50 / V4 |

The `model` option is **required** so a firmware update cannot silently switch a lock to a different protocol implementation.

Both supported profiles have now been tested directly with this ESPHome component on real hardware. A1 PRO MAX and A1 Ultra were verified for BLE connection, lock, unlock, beep volume control, and battery status reporting.

## Versioning

The `main` branch contains the latest tested stable component. New features and fixes are developed in separate test branches and merged into `main` only after validation. Numbered releases provide a reproducible version and a rollback path.

- `v1.0.0` — original A1 PRO MAX-only component; no `model` option.
- `v2.0.0` — required `model` option and support for A1 PRO MAX + A1 Ultra.
- `v2.1.0` — adds battery level/critical diagnostics from DP9, fixes A1 Ultra on-demand BLE connections when `auto_connect: false`, and is hardware-verified on A1 Ultra for lock, unlock, beep volume, and battery status.
- `v2.2.0` — supports ESP-IDF 6.x (ESPHome 2026.12) via PSA Crypto, while preserving the Mbed TLS backend on ESP-IDF 5.x. Hardware tested on A1 PRO MAX and A1 Ultra.
- `main` — latest tested stable version (currently equivalent to v2.2.0).

### Recommended: stable branch

```yaml
external_components:
  - source: github://prokudin07/gimdow_ble@main
    components: [ gimdow_ble ]
```

ESPHome fetches changes according to its external-component refresh interval. Updating the repository does not flash your ESP32 automatically; changes take effect after compiling and installing new firmware.

### Fixed version / rollback

For a production lock where reproducible builds are more important than tracking stable updates, pin a numbered release:

```yaml
external_components:
  - source: github://prokudin07/gimdow_ble@v2.1.0
    components: [ gimdow_ble ]
```

If an existing device still uses the original configuration without the `model` option, keep using `@v1.0.0` until you are ready to migrate.

Use test branches and `refresh: 0s` only when deliberately testing changes. Do not deploy experimental firmware on a lock without a reliable alternative way to enter.

### ESPHome compatibility

Starting with v2.2.0, the component automatically selects PSA Crypto on ESP-IDF 6.x and the existing Mbed TLS backend on ESP-IDF 5.x. No lock configuration changes are required when upgrading from v2.1.0. The build issue reported in [issue #2](https://github.com/prokudin07/gimdow_ble/issues/2) is fixed. ESPHome 2026.12.0 builds were verified on `esp32dev` and `wt32-eth01`; ESPHome 2026.12.3 was independently confirmed on WT32-ETH01 with A1 PRO MAX.

## A1 PRO MAX example

```yaml
substitutions:
  # Replace these values with the ones from your own lock.
  gimdow_local_key: "YOUR_LOCAL_KEY"
  gimdow_mac: "AA:BB:CC:DD:EE:FF"
  gimdow_uuid: "YOUR_TUYA_UUID"
  gimdow_device_id: "YOUR_TUYA_DEVICE_ID"

esp32_ble_tracker:

ble_client:
  - mac_address: ${gimdow_mac}
    id: gimdow_ble_client
    auto_connect: false

external_components:
  - source: github://prokudin07/gimdow_ble@main
    components: [ gimdow_ble ]

lock:
  - platform: gimdow_ble
    name: Gimdow
    id: gimdow

    model: a1_pro_max

    ble_client_id: gimdow_ble_client

    local_key: ${gimdow_local_key}
    uuid: ${gimdow_uuid}
    tuya_device_id: ${gimdow_device_id}

    # Optional authoritative physical bolt sensor.
    # ON = UNLOCKED, OFF = LOCKED.
    # state_sensor: Lock_sensor
```

### A1 PRO MAX protocol

- Service: `0x1910`
- Notify: `0x2B10`
- Write: `0x2B11`
- Unlock: DP6 = true
- Lock: DP46 = true
- State fallback: DP47, true = unlocked, false = locked

## A1 Ultra example

A1 Ultra requires one additional device-specific value, `ble_unlock_check`, for remote unlock.

```yaml
substitutions:
  # Replace these values with the ones from your own lock.
  gimdow_local_key: "YOUR_LOCAL_KEY"
  gimdow_mac: "AA:BB:CC:DD:EE:FF"
  gimdow_uuid: "YOUR_TUYA_UUID"
  gimdow_device_id: "YOUR_TUYA_DEVICE_ID"
  gimdow_ble_unlock_check: "YOUR_BLE_UNLOCK_CHECK"

esp32_ble_tracker:

ble_client:
  - mac_address: ${gimdow_mac}
    id: gimdow_ble_client
    auto_connect: false

external_components:
  - source: github://prokudin07/gimdow_ble@main
    components: [ gimdow_ble ]

lock:
  - platform: gimdow_ble
    name: Gimdow Ultra
    id: gimdow_ultra

    model: a1_ultra

    ble_client_id: gimdow_ble_client

    local_key: ${gimdow_local_key}
    uuid: ${gimdow_uuid}
    tuya_device_id: ${gimdow_device_id}
    ble_unlock_check: ${gimdow_ble_unlock_check}

    # Optional authoritative physical bolt sensor.
    # ON = UNLOCKED, OFF = LOCKED.
    # state_sensor: Lock_sensor
```

If `model: a1_ultra` is selected without `ble_unlock_check`, ESPHome configuration validation fails intentionally.

For A1 Ultra, keep `auto_connect: false`. The component explicitly uses the lock's RANDOM BLE address type before on-demand connections, avoiding GATT `status=133` failures seen when ESPHome otherwise keeps the default PUBLIC address type.

### A1 Ultra protocol

- Product profile observed: `hc7n0urm`
- Service: `0000fd50-0000-1000-8000-00805f9b34fb`
- Write: `00000001-0000-1001-8001-00805f9b07d0`
- Notify: `00000002-0000-1001-8001-00805f9b07d0`
- DEVICE_INFO payload: `00 f3`
- DEVICE_INFO packet marker: `0x20`
- DEVICE_INFO is sent in one larger ATT write after MTU negotiation
- V4 command: `FUN_SENDER_DPS_V4 = 0x0027`
- Lock: `manual_lock` / DP46 in V4 framing
- Unlock: V4 payload built from the device-specific `ble_unlock_check`

## Required Tuya values

The common parameters are:

| ESPHome option | What it is | Where to get it |
|---|---|---|
| `mac_address` / `gimdow_mac` | BLE MAC address | Tuya Smart / Smart Life device information |
| `tuya_device_id` | Tuya device ID | Shown as **Virtual ID** in the app |
| `uuid` | Tuya BLE UUID | Tuya Cloud/OpenAPI device information |
| `local_key` | Local Tuya encryption key | Tuya Cloud/OpenAPI or TinyTuya |
| `ble_unlock_check` | A1 Ultra unlock check payload | Tuya Cloud/OpenAPI device status, code `ble_unlock_check` |

### MAC and Virtual ID from the mobile app

Open the lock in **Tuya Smart / Smart Life** and open its device information page.

Look for:

- **MAC** — use as the ESPHome BLE address.
- **Virtual ID** — use as `tuya_device_id`.

![Tuya Smart / Smart Life device information showing Virtual ID and MAC](images/tuya-device-info.svg)

Example:

```text
Virtual ID: bf59ffwdyww949lh
MAC:        DC:23:4E:D1:FC:AD
```

These are examples only. Use the values from your own lock.

### UUID and local_key

Link the Tuya Smart / Smart Life account to a Tuya IoT Cloud project, find the device by its Virtual ID / Device ID, and read the device information through Tuya Cloud/OpenAPI.

TinyTuya can also retrieve the common Tuya device credentials:

```bash
python3 -m venv venv
source venv/bin/activate
pip install tinytuya
python -m tinytuya wizard
```

### A1 Ultra: ble_unlock_check

For A1 Ultra, query the device status through Tuya IoT OpenAPI and find the status item:

```json
{
  "code": "ble_unlock_check",
  "value": "BASE64_DEVICE_SPECIFIC_VALUE"
}
```

Use the complete raw base64 string from `value`:

```yaml
gimdow_ble_unlock_check: "BASE64_DEVICE_SPECIFIC_VALUE"
```

This value is device-specific. Without it, the A1 Ultra remote-unlock payload cannot be built.

## Secrets

Do not publish a real `local_key` or `ble_unlock_check` in a public repository.

Recommended:

```yaml
# secrets.yaml
gimdow_local_key: "YOUR_REAL_LOCAL_KEY"
gimdow_ble_unlock_check: "YOUR_REAL_BLE_UNLOCK_CHECK"
```

Then reference those values from the device configuration.

## Lock configuration selects

Both supported profiles expose the Tuya DP31 beep-volume configuration datapoint:

- DP31 — beep volume: `mute`, `low`, `normal`, `high`

Enable them as optional ESPHome select entities:

```yaml
lock:
  - platform: gimdow_ble
    name: Gimdow
    id: gimdow

    model: a1_pro_max
    ble_client_id: gimdow_ble_client
    local_key: ${gimdow_local_key}
    uuid: ${gimdow_uuid}
    tuya_device_id: ${gimdow_device_id}

    beep_volume:
      name: "Gimdow Beep Volume"
```

For A1 PRO MAX this is sent as a Tuya BLE v3 enum write. For A1 Ultra it uses the FD50/V4 command framing.

The last known beep-volume value is stored in ESPHome preferences and restored immediately after an ESP reboot. The component also performs one BLE connection shortly after startup so DP31 can be refreshed from the lock when the lock reports its current configuration.

## Battery diagnostics

Both supported jtmspro lock profiles expose Tuya DP9 as a battery-state enum.

The component exposes two optional entities:

```yaml
lock:
  - platform: gimdow_ble
    name: Gimdow
    id: gimdow

    model: a1_pro_max
    ble_client_id: gimdow_ble_client
    local_key: ${gimdow_local_key}
    uuid: ${gimdow_uuid}
    tuya_device_id: ${gimdow_device_id}

    battery_level:
      name: "Gimdow Battery Level"

    battery_critical:
      name: "Gimdow Battery Critical"
```

DP9 mapping:

| Raw DP9 code | `battery_level` | `battery_critical` |
|---:|---|---|
| 0 | `high` | `false` |
| 1 | `normal` | `false` |
| 2 | `low` | `false` |
| 3 | `low` | `true` |

`battery_critical` is a binary sensor. `true` means critical battery level (raw DP9 code 3).

## BLE connection mode

If the original physical BLE remote must also be able to connect, use:

```yaml
auto_connect: false
```

The component connects on demand for a Home Assistant lock/unlock command.

If ESP32 is the only BLE controller and minimum latency matters, `auto_connect: true` may be used, but a persistent ESP32 connection can prevent another BLE remote from connecting.

## Optional physical state sensor

If `state_sensor` is configured, that sensor is authoritative:

- sensor ON = unlocked
- sensor OFF = locked

Protocol-reported state and optimistic state changes do not overwrite the external physical state.

## Credits / protocol reference

The A1 Ultra / `hc7n0urm` FD50 implementation was derived from the reverse-engineered and physically verified protocol work in the ShonP40/Tuya-BLE project, especially its Raykube A1 Ultra FD50 documentation and implementation.
