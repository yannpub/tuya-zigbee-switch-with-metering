# Supported devices

Support new devices: [contribute/porting.md](/docs/contribute/porting.md)  

### Quick-picks
- **modules:** AVATTO, Aubess, iHseno
- **switches:** Moes 1-3gang (any design, except Star Feather)

### Careful with
- generic 1-gang modules - might not support OTA conversion
- BSEED switches - too many variants (can't know which you'll receive)

### Legend

| Symbol | Meaning  |                    |                     |                |                |           |          |
| :----: | -------- | ------------------ | ------------------- | -------------- | -------------- | --------- | -------- |
|   🚧️   | Status   | 🟩️ Fully supported | 🟨️ Mostly supported | 🟧️ In progress | 🟥️ Unsupported |           |          |
|   📦️   | Build    | ✔️ Available       | ❌️ Unavailable      |                |                |           |          |
|   💡️   | Category | 🇲️ Module          | 🇸️ Switch           | 🇴️ Outlet      | 🇵 Plug        | 🇷️ Remote | 🇧️ Board | 
|   ⚡️   | Power    | 🔌️ Mains           | 🔋️ Battery          | 🔱️ USB         |                |           |          |
|   📲️   | Install  | 🛜️ Wireless        | ➿️ By wire          | ❓️ Unknown     |                |           |          |
|   🏭️   | MCU      | `TL` Telink        | `SL` Silicon Labs   | `NXP` NXP      |                |           |          |
|   🅰   | Variant  | 🅰                  | 🅱                  | 🅲             | 🅳              | 🅴        | 🅵        |

<!-------------------------------------------------------------------
  `supported.md` is generated. 
  
  Do not edit it directly! Instead, edit:
  - `device_db.yaml`             - add or edit devices
  - `supported_devices.md.jinja` - update the template
  - `make_supported_devices.py`  - update generation script

  Generate with: `make tools/update_supported_devices`
-------------------------------------------------------------------->

> [!IMPORTANT]  
> Identify your device by **Zigbee Manufacturer** and linked threads/stores!  
> *Z2M pages are sometimes generic.*

### Device list

| 🚧 | 📦 | 💡 | ⚡️ | 📲 |  🏭  | Zb&nbsp;Manufacturer <br> Zb&nbsp;Model | Name <br> Z2M&nbsp;page&nbsp;🔗 | Store | Threads | Status |
| -- | -- | -- | -- | -- | :--: | :-------------------------------------- | :------------------------------ | ----: | ------: | :----- |
| 🟧 | ✔️ | 🇵 | 🔌 | 🛜 | **TL** | `_TZ3000_gvn91tmx` <br> `TS011F` | [Aubess PM plug](https://www.zigbee2mqtt.io/devices/TS011F_plug_1.html) | [`AlEx`](https://aliexpress.com/item/1005005958920309.html) | [`#334`](https://github.com/romasku/tuya-zigbee-switch/issues/334) | Power monitoring not implemented | 
| 🟩 | ✔️ | 🇵 | 🔌 | 🛜 | **TL** | `LELLKI` <br> `JZ-ZB-001` | [Lellki plug](https://www.zigbee2mqtt.io/devices/TS011F_plug_1.html) |   | [`#334`](https://github.com/romasku/tuya-zigbee-switch/issues/334) | Supported | 
| 🟧 | ✔️ | 🇵 | 🔌 | 🛜 | **TL** | `_TZ3000_ynmowqk2` <br> `TS011F` | [LIDL PM plug HG08673](https://www.zigbee2mqtt.io/devices/HG08673.html) |   |   | Power monitoring not implemented | 
| 🟧 | ✔️ | 🇵 | 🔌 | 🛜 | **TL** | `_TZ3000_okaz9tjs` <br> `TS011F` | [Elivco LSPA9](https://www.zigbee2mqtt.io/devices/LSPA9.html) |   | [`#334`](https://github.com/romasku/tuya-zigbee-switch/issues/334) | Power monitoring needs the BL0937 metering PR (#497) plus board-specific support, which is not yet merged | 

Data from [`device_db.yaml`](/device_db.yaml)
