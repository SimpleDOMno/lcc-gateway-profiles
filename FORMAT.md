# Profile format `lcc-gateway-profile/1`

```json
{
  "format": "lcc-gateway-profile/1",
  "name": "JK BMS - PYLON",
  "bms": "JK BMS, CAN protocol PYLON",
  "description": "...",
  "author": "",
  "bitrate_kbps": 500,
  "timeout_ms": 3000,
  "fields": [
    {"target": "dcl", "id": "0x351", "start_byte": 4, "length_bits": 16,
     "byte_order": "little", "signed": true, "abs": true, "scale": 0.1},
    {"target": "discharge_enable", "id": "0x35C", "start_byte": 0, "bit": 6, "length_bits": 1}
  ],
  "polls": [ {"id": "0x305", "period_ms": 1000, "data": "00 00 00 00 00 00 00 00"} ]
}
```

## Top level

| Key | Meaning |
|---|---|
| `format` | Always `lcc-gateway-profile/1` |
| `name` | Shown in the app; at most 24 characters are stored in the gateway |
| `bms`, `description` | Free text |
| `author` | Optional; only shared if the user fills it in |
| `bitrate_kbps` | 125, 250 or 500 (BMS bus speed on the gateway's can2 port) |
| `timeout_ms` | No valid BMS data for this long: limits fade to 0 A. 0 = use the gateway setting `bms_timeout_ms` |
| `fields` | Up to 24 values the gateway reads from the BMS frames |
| `polls` | Up to 4 request frames the gateway sends (request / reply BMS types) |

## Fields

| Key | Meaning |
|---|---|
| `target` | `dcl`, `ccl` (amps), `charge_enable`, `discharge_enable`, `alive` (the BMS is talking), `soc`, `voltage`, `current` (information only). At least one field must be `dcl`, `ccl` or `alive`. |
| `id` | CAN id as a string, for example `"0x351"` |
| `extended` | 29-bit id; automatic when the id is above 0x7FF |
| `start_byte` + `bit`, or `start_bit` | Position of the lowest bit of the value (bit 0 = lowest bit of byte 0) |
| `length_bits` | 1 to 32 |
| `byte_order` | `little` (Intel, any bit position) or `big` (Motorola, whole bytes only) |
| `signed` | Two's complement |
| `abs` | Use the magnitude (for BMS types that send limits as negative numbers) |
| `invert` | Logical NOT (for flags that mean "blocked" instead of "allowed") |
| `scale`, `offset` | value = raw x scale + offset; amps for `dcl` / `ccl` |

A field is used only if the received frame is long enough for it. Without `dcl` / `ccl` fields the gateway uses its
configured maxima while the BMS is talking (for example the Daly profile, which only reads the MOS states).

## Polls

| Key | Meaning |
|---|---|
| `id`, `extended` | CAN id of the request frame |
| `period_ms` | How often the gateway sends it |
| `data` | Payload bytes as hex, for example `"00 00 00 00 00 00 00 00"` |
