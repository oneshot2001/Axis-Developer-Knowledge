# axis-acap.md
# ACAP notes for AxisX
# Checked 2026-12-06

## PURPOSE

What an agent needs before it writes ACAP code: which SDK, which architecture, which APIs are
listed, and how an official example builds. Labels used in this file:

- **Docs**: read on developer.axis.com on 2026-12-06. The page is named.
- **GitHub**: read from Axis's public GitHub organization on 2026-12-06.
- **Camera**: one AXIS Q6325-LE on AXIS OS 12.9.57, see `axis-vapix.md`.

Nothing in this file was built or installed on a device. The reference is
https://developer.axis.com/acap/. The old address
https://axiscommunications.github.io/acap-documentation/ redirects there.

Version 1.0.0 of this file used names that returned no hits in a search of Axis's public GitHub
organization, and limits with no source. REMOVED IN 1.1.0 at the end lists what was cut.
`CHANGELOG.md` has a summary.

---

## VERSIONS

**Docs** (https://developer.axis.com/acap/reference/version-history/): ACAP 13, released 2026,
Active track. ACAP 12, released 2024, LTS track.

**Docs** (https://developer.axis.com/acap/): the sidebar lists documentation sets for ACAP 12, 4
and 3.

**Docs** (https://developer.axis.com/acap/release-notes/): the page lists 13.0, 13.0 Alpha and
13.0 Preview.

**Docs** (https://developer.axis.com/acap/reference/axis-devices-and-compatibility/): a row of
the compatibility table reads `13.0 | 13.0.0 | 13.0.114`. The newest SDK version named on that
page is 13.0.0. It also has 13.0.0-preview and 13.0.0-alpha rows.

Version 1.0.0 called "ACAP 12.8 (February 2026)" current. The version history page lists no 12.8.

---

## SDK

**Docs** (same compatibility page): the image is `axisecp/acap-native-sdk`. The tag format is
`<image-version>-<architecture>-<container-distribution>`, and the page's example is
`axisecp/acap-native-sdk:13.0.0-aarch64-ubuntu26.04`. The page names no `latest` tag. Version
1.0.0 showed `docker pull axisecp/acap-native-sdk:latest`.

**GitHub:**

| Repository | State on 2026-12-06 |
|------------|---------------------|
| `acap-native-sdk` | not archived, last push 2026-12-04 |
| `acap-native-sdk-examples` | not archived, last push 2026-12-04 |
| `acap-computer-vision-sdk-examples` | not archived, last push 2026-12-01 |
| `acap-computer-vision-sdk` | **archived**, last push 2024-10-25 |
| `acap-runtime` ("A gRPC service providing APIs for extended ACAP development") | **archived** |
| `acap-documentation` | **archived**, last push 2025-02-06 |

**Docs** (https://developer.axis.com/acap/api/): the words "ACAP Runtime" and "gRPC" do not
appear in the text of the supported APIs page as served on 2026-12-06. Version 1.0.0 ranked
integration methods "by AxisX use case" and put the ACAP Runtime gRPC API first, as primary for
video and inference.

---

## ARCHITECTURES

**Docs** (https://developer.axis.com/acap/reference/axis-devices-and-compatibility/):

| Chip | Architecture |
|------|--------------|
| ARTPEC-6 | armv7hf |
| ARTPEC-7 | armv7hf |
| ARTPEC-8 | aarch64 |
| ARTPEC-9 | aarch64 |
| CV25 | aarch64 |
| i.MX 6SoloX | armv7hf |

**Camera:** `basicdeviceinfo.cgi` returned `Soc` = `Axis Artpec-9` and `Architecture` =
`aarch64`, which matches the ARTPEC-9 row. Advice: read both from the device.

---

## APIS

**Docs** (https://developer.axis.com/acap/api/, the page's "Axis APIs" group):

- Edge Storage APIs (Axstorage), Recording Notify, Recording Search, Recording Playback
- Event API (Axevent)
- License Key API
- Certificate set management API (Certificate1)
- Machine learning API (Larod)
- Device Data Hub API
- Overlay APIs: Axoverlay 2, Axoverlay API (Legacy), Bounding Box API
- Parameter API
- Serial port API
- Video capture API (VDO)
- PTZ Control WS API

**Docs** (same page): "The following APIs have been deprecated since AXIS OS 12.11": HTTP API,
Pan tilt zoom API, Audio API and Axoverlay API. The page names a replacement for each: reverse
proxy or FastCGI-based web servers, the PTZ Control WS API or VAPIX Pan/tilt/zoom API, Pipewire,
and the Axoverlay 2 API.

**GitHub** (code search across the AxisCommunications organization, number of hits):

| Name | What it was in version 1.0.0 | Hits |
|------|------------------------------|------|
| `acap_runtime_request_inference_async` | function in a C sample | 0 |
| `acap_memory_register_pressure_callback` | function in a C sample | 0 |
| `AX_EVENT_TOPIC_MOTION_ALARM` | constant in a C sample | 0 |
| `acap-sdk-utils` | command in a shell sample | 0 |
| `ax_event_handler_subscribe` | not in version 1.0.0 | 11 |
| `larodRunJob` | not in version 1.0.0 | 12 |

A search with no hits does not prove a name exists nowhere. The samples that used the four
names with no hits are gone.

**GitHub** (`acap-native-sdk-examples`): `ax_event_handler_subscribe` appears in
`axevent/subscribe_to_event/app/subscribe_to_event.c` and `larodRunJob` in
`vdo-larod/app/model.c`. Advice: read those files for how they are called, and do not write an
ACAP call from memory.

Example directories in that repository include `hello-world`, `axevent`, `axparameter`,
`axstorage`, `axoverlay`, `axoverlay2`, `bounding-box`, `vdostream`, `vdo-larod`,
`object-detection`, `object-detection-yolov5`, `licensekey`, `device-data-hub`,
`ptz-control-ws-api`, `vapix` and `web-server`.

---

## RESOURCES ON THE DEVICE

**Docs** (https://developer.axis.com/acap/reference/resource-management/ram-baseline/): "Starting
with AXIS OS 13, Axis reserves a defined baseline of RAM for ACAP applications on supported
network cameras." The page's scope is cameras with 2 GB of RAM, an ARTPEC-8 or ARTPEC-9 SoC and
a single image sensor with a resolution between 2 and 8 megapixels. Its table:

| Resolution | Axis Cloud Connect | Not cloud connected |
|------------|--------------------|---------------------|
| 2-5 Megapixels | 200 MB | 300 MB |
| 8 Megapixels | 120 MB | 220 MB |

The page calls this "a collective baseline for all running ACAP applications".

Advice: open the page before you quote these.

**Docs** (https://developer.axis.com/vapix/applications/application-api/): the "Too many
applications are running" error carries the note "This limitation was removed in AXIS OS 12.6".

Version 1.0.0 gave these with no source: about 256 MB and 512 MB of RAM for ACAP, a maximum of 4
and 6 concurrent applications, 1.2 and 4.0 TOPS, model size ceilings, connection limits, "no
swap", a DLPU priority order with a 100 ms yield rule, and Vision Transformer support on
ARTPEC-9. A TOPS figure for ARTPEC-8 or ARTPEC-9 was not found on the pages read. The Product
Selector page loads (https://www.axis.com/en-us/support/tools/product-selector), but its fields
were not reviewed.

---

## BUILD AND INSTALL

**GitHub** (`acap-native-sdk-examples/hello-world/README.md`, lines 60 and 66). `<APP_IMAGE>` is
copied as the README writes it, as the argument to `--tag`. Replace it with an image name
before you run these lines.

```text
docker build --platform=linux/amd64 --build-arg ARCH=aarch64 --tag <APP_IMAGE> .
docker cp $(docker create --platform=linux/amd64 <APP_IMAGE>):/opt/app ./build
```

The README names the packages `hello_world_1_0_0_aarch64.eap` and
`hello_world_1_0_0_armv7hf.eap`, and installs through the device's web interface (Add app, then
Install).

To install over VAPIX, see APPLICATIONS in `axis-vapix.md`. Upload, start and stop were not run.

Version 1.0.0 showed `docker run ... axisecp/acap-native-sdk:latest make` for building and
`control.cgi?action=log` for reading logs. The hello-world README builds with `docker build`,
and `log` is not among the documented `control.cgi` actions.

---

## AXISX NOTES

Working rules for AxisX. They are advice, not sourced facts.

### "Can this camera run X?"

1. Read `Soc` and `Architecture` from the device.
2. Take compute and memory for the product from Axis's product documentation.
3. Check the RAM baseline page for the device class.
4. Do not quote TOPS, application counts or memory from memory.

### Before writing ACAP C code

1. Start from the official example for that API.
2. Confirm each function you call appears in the SDK headers or the examples.
3. Build with the example's Dockerfile.
4. Run it on a device before you say it works.

### Edge to cloud

Carried over from version 1.0.0. Not checked in this pass.

```
Camera (ACAP application: light metadata extraction)
    ↓ MQTT or a device event
AxisX cloud (reasoning and synthesis)
    ↓
Integrator voice interface
```

---

## COMMUNITY CODE

See GITHUB in `axis-resources.md`.

---

## REMOVED IN 1.1.0

- The two functions and the constant with no hits, and the C samples that used them
- `acap-sdk-utils`, the command with no hits
- ACAP Runtime gRPC as the primary integration method
- "ACAP 12.8 is current"
- RAM, storage, TOPS, model size, application count and connection limits per chip
- Vision Transformer support claims
- The DLPU scheduling rules, the memory watchdog rules and "no swap"
- `docker pull axisecp/acap-native-sdk:latest`, `control.cgi?action=status` and `action=log`
