# axis-resources.md
# Where to find Axis developer information
# Checked 2026-12-06

## PURPOSE

Where to look before writing Axis code or answering a product question. Every link below
returned HTTP 200 on 2026-12-06, with redirects followed. A description says only what was
seen on the page. Where a page was not read past its title, the entry says so.

**Rule: look it up. Do not write an endpoint, a function name or a spec from memory.**

---

## OFFICIAL DOCUMENTATION

### VAPIX
**URL:** https://developer.axis.com/vapix/

Pages used in `axis-vapix.md`:

| Topic | Page |
|-------|------|
| Authentication | https://developer.axis.com/vapix/authentication/ |
| Basic device information | https://developer.axis.com/vapix/network-video/basic-device-information/ |
| API discovery | https://developer.axis.com/vapix/network-video/api-discovery-service/ |
| Parameters | https://developer.axis.com/vapix/network-video/parameter-management/ |
| Video streaming | https://developer.axis.com/vapix/network-video/video-streaming/ |
| PTZ | https://developer.axis.com/vapix/network-video/pantiltzoom-api/ |
| Events and actions | https://developer.axis.com/vapix/network-video/event-and-action-services/ |
| Events over WebSocket | https://developer.axis.com/vapix/network-video/event-streaming-over-websocket/ |
| MQTT event bridge | https://developer.axis.com/vapix/network-video/mqtt-event-bridge/ |
| Applications | https://developer.axis.com/vapix/applications/application-api/ |

### ACAP
**URL:** https://developer.axis.com/acap/

This is the ACAP 13 documentation. The site also carries sets for ACAP 12, 4 and 3. The old
address https://axiscommunications.github.io/acap-documentation/ redirects here.

Pages used in `axis-acap.md`:

| Topic | Page |
|-------|------|
| Supported APIs | https://developer.axis.com/acap/api/ |
| Devices and compatibility | https://developer.axis.com/acap/reference/axis-devices-and-compatibility/ |
| Version history | https://developer.axis.com/acap/reference/version-history/ |
| Release notes | https://developer.axis.com/acap/release-notes/ |
| RAM baseline | https://developer.axis.com/acap/reference/resource-management/ram-baseline/ |

### AXIS Scene Metadata
**URL:** https://developer.axis.com/analytics/axis-scene-metadata/

Title seen: "AXIS Scene Metadata | Axis developer documentation". The content was not reviewed.

---

## AXIS.COM PAGES

Titles as seen, with a trailing "| Axis Communications" dropped. Content not reviewed unless noted.

| Page | URL | Title seen |
|------|-----|------------|
| For developers | https://www.axis.com/en-us/for-developers | Axis for Developers |
| ACAP overview | https://www.axis.com/en-us/for-developers/acap | AXIS Camera Application Platform (ACAP) |
| Scene metadata | https://www.axis.com/en-us/for-developers/scene-metadata-integration | Consuming AXIS Scene Metadata |
| Developer news | https://www.axis.com/en-us/for-developers/news | Development news |
| AXIS OS 13 changes | https://www.axis.com/en-us/for-developers/news/AXIS-OS-13-breaking-changes | AXIS OS 13 breaking changes |
| Product Selector | https://www.axis.com/en-us/support/tools/product-selector | Product selector |
| Device software | https://www.axis.com/en-us/support/device-software | Download device software |
| Hardening guide | https://help.axis.com/en-us/axis-os-hardening-guide | AXIS OS \| Hardening guide \| Technical Documentation |

**Product figures:** do not state a product's memory or compute from memory. Version 1.0.0 of
this repository did, and the figures had no source. The Product Selector page loads, but its
fields were not reviewed in this pass.

**Virtual Loan Tool:** https://www.axis.com/partner_pages/adp_virtual_loan_tool/common#/home
loads a page titled "Create or log-in to you account | Axis Communications". It was not
reviewed.

---

## GITHUB

### Axis Communications
**URL:** https://github.com/AxisCommunications

| Repository | State on 2026-12-06 |
|------------|---------------------|
| `acap-native-sdk` | not archived, last push 2026-12-04 |
| `acap-native-sdk-examples` | not archived, last push 2026-12-04. Advice: start here for code. |
| `acap-computer-vision-sdk-examples` | not archived |
| `acap-computer-vision-sdk` | archived, last push 2024-10-25 |
| `acap-runtime` | archived |
| `acap-documentation` | archived. The old documentation address redirects to developer.axis.com/acap. |

### pandosme
**URL:** https://github.com/pandosme

Public repositories by Fred Juhlin. Descriptions are the ones GitHub shows.

| Repository | Description on GitHub | Last push |
|------------|-----------------------|-----------|
| `make_acap` | "A collection of demo ACAP that utilize various services in Axis Cameras. These can be used as a base for your ACAP." | 2026-03-17 |
| `DetectX` | "Run Custom models in Axis camera" | 2026-11-09 |
| `Timelapse2` | "Updated Timelapse ACAP for Axis OS11 and Axis OS 12" | 2026-08-08 |
| `node-red-contrib-axis-com` | none | 2025-02-21 |
| `node-red-axis-discovery` | "Discovers Axis devices with SSD (UpnP) and Bonjour." | 2021-03-23 |
| `privateCA` | "A docker-compose repository that provides a local private Certificate Authority (CA) using standard OpenSSL with a Node-Red interface wrapper." | 2024-02-23 |

These repositories are outside the AxisCommunications organization. Advice: check a
repository's license before you reuse its code, and check the official examples first.

---

## QUICK REFERENCE

| I need to... | Go to |
|--------------|-------|
| Write a VAPIX request | developer.axis.com/vapix/ and `axis-vapix.md` |
| Write ACAP C code | developer.axis.com/acap/ and `axis-acap.md` |
| Find an ACAP code example | github.com/AxisCommunications/acap-native-sdk-examples |
| Find community ACAP examples | github.com/pandosme |
| Check a camera's chip and architecture | the device: `basicdeviceinfo.cgi` (`axis-vapix.md`) |
| Check for breaking changes | axis.com/en-us/for-developers/news |
| Read about Scene Metadata | developer.axis.com/analytics/axis-scene-metadata/ |
| Get device software | axis.com/en-us/support/device-software |

---

## MONITORING TARGETS

Sources an AxisX overnight agent should watch for changes:

1. https://www.axis.com/en-us/for-developers/news
2. https://github.com/AxisCommunications
3. https://github.com/pandosme
4. https://developer.axis.com/acap/release-notes/
5. https://www.axis.com/en-us/support/device-software

When something changes, open an issue in this repository that says what changed and which file
it affects.
