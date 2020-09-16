# Bluetooth LE GAP manufacturer data definitions

LE Pebbles provide extra data in the GAP (Generic Access Profile) used to advertise the device for pairing etc. alongside the standard fields

[GAP entry type definitions](https://www.bluetooth.com/specifications/assigned-numbers/generic-access-profile/)

| Offset (relative to start of GAP entry) | Definition        | Size | Sample Data                                                                                         |
|-----------------------------------------|-------------------|------|-----------------------------------------------------------------------------------------------------|
| 0x00                                    | GAP Entry Length  | 0x01 | 0x16                                                                                                |
| 0x01                                    | GAP Entry Type    | 0x01 | 0xFF (See [here](https://www.bluetooth.com/specifications/assigned-numbers/generic-access-profile/)) |
| 0x02                                    | Vendor            | 0x02 | 0x5401 (340 - Pebble Technology)                                                                    |
| 0x03                                    | Payload type      | 0x01 | 0x00                                                                                                |
| 0x04                                    | Serial number     | 0x0C | 0x43353034343436413332454E                                                                          |
| 0x05 (Start of "Extended info")         | Hardware platform | 0x01 | 0x0E                                                                                                |
| 0x06                                    | Color             | 0x01 | 0x18                                                                                                |
| 0x07                                    | Major             | 0x01 | 0x04                                                                                                |
| 0x08                                    | Minor             | 0x01 | 0x03                                                                                                |
| 0x09                                    | Patch             | 0x01 | 0x00                                                                                                |
| 0x09                                    | Flags             | 0x01 | 0x00                                                                                                |

### Flags

The last byte contains flags, only two are currently known of:

| Binary mask | Definition  |
|-------------|-------------|
| 0b00000001  | Running PRF |
| 0b00000010  | First use   |