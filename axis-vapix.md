# axis-vapix.md
# VAPIX notes for AxisX
# Checked 2026-12-06

## PURPOSE

Requests an agent can copy without guessing. Labels used in this file:

- **Camera**: what one AXIS Q6325-LE on AXIS OS 12.9.57 answered over HTTP and RTSP on 2026-12-06. Reads only.
- **Docs**: read on developer.axis.com on 2026-12-06. The page is named.
- **GitHub**: read from Axis's public GitHub organization on 2026-12-06.
- **Not run**: in the documentation, not tried on the camera.

A "Camera" line is one observation on one device. It says what that camera did, not what every
Axis device does. Advice: run a request on your own device before you rely on it. The reference
is https://developer.axis.com/vapix/.

Version 1.0.0 of this file listed paths that returned 404 on this camera and rules with no source.
REMOVED IN 1.1.0 at the end lists what was cut. `CHANGELOG.md` has a summary.

---

## AUTHENTICATION

**Docs** (https://developer.axis.com/vapix/authentication/): the page describes Basic and Digest
access authentication and pairs them with the transport:

| Transport | Scheme |
|-----------|--------|
| HTTP | Digest |
| HTTPS | Basic |
| RTSP | Digest |

**Camera:** a GET to `param.cgi` over HTTP with no credentials got `401` and one challenge,
`WWW-Authenticate: Digest`. HTTPS was not tried.

No mention of bearer tokens was found on the authentication page, and no "VAPIX 4.0" was found
on the VAPIX pages read for this pass. Version 1.0.0 described both and told agents to prefer bearer
tokens. Advice: use a scheme the authentication page names.

### curl, digest and `basicdeviceinfo.cgi`

**Camera** (curl 8.7.1):

| Request | Result |
|---------|--------|
| `curl --digest`, GET `param.cgi` | 200 |
| `curl --digest`, POST `basicdeviceinfo.cgi` (`getAllProperties`) | 401 |
| the same POST with `curl --anyauth` (read the advice below before you copy it) | 200 |
| empty POST to `basicdeviceinfo.cgi`, no credentials | 200, JSON error code 4000 |

What curl sent with `--digest`: a POST with `Content-Length: 0`, which the camera answered with
200. Then the POST with the body and no `Authorization` header, which the camera answered with
401.

What curl sent with `--anyauth`: the POST with the body, answered with 401 and a Digest
challenge. Then the same POST with an `Authorization: Digest` header, answered with 200.

So a 401 from `curl --digest` on this endpoint did not mean the password was wrong. The same
password worked with `--anyauth`.

curl's manual says `--anyauth` makes curl "use the most secure one the remote site claims to
support". Advice: `--anyauth` lets the server's reply decide the scheme. On a
network you do not control, use a client that only does Digest, such as the Python below.

This Python uses `urllib`'s digest handler. It was run against the camera together with the
block under AXISX PRE-FLIGHT, and the output is shown there:

```python
import json
import urllib.request


def device_info(base, user, password):
    """Return the camera's property list. base is like 'http://192.0.2.10'."""
    passwords = urllib.request.HTTPPasswordMgrWithDefaultRealm()
    passwords.add_password(None, base, user, password)
    opener = urllib.request.build_opener(urllib.request.HTTPDigestAuthHandler(passwords))
    body = json.dumps({"apiVersion": "1.0", "context": "c", "method": "getAllProperties"}).encode()
    request = urllib.request.Request(
        base + "/axis-cgi/basicdeviceinfo.cgi",
        data=body,
        headers={"Content-Type": "application/json"},
    )
    reply = json.load(opener.open(request, timeout=10))
    if "error" in reply:
        raise RuntimeError(reply["error"])
    return reply["data"]["propertyList"]
```

---

## DEVICE INFORMATION

**Docs** (https://developer.axis.com/vapix/network-video/basic-device-information/): an HTTP POST
with a JSON body to `/axis-cgi/basicdeviceinfo.cgi`. Methods: `getProperties`,
`getAllProperties`, `getAllUnrestrictedProperties`, `getSupportedVersions`.

**Camera:**

- A GET returned **HTTP 200** with an error in the body, with and without
  `Accept: application/json`:
  `{"apiVersion": "1.3", "error": {"code": 2002, "message": "HTTP request type not supported, Only POST supported"}}`
- `getAllProperties` returned `application/json` with the top-level keys `apiVersion`, `context`
  and `data`. `data.propertyList` held:
  `Architecture`, `Brand`, `BuildDate`, `HardwareID`, `ProdFullName`, `ProdNbr`, `ProdShortName`,
  `ProdType`, `ProdVariant`, `SerialNumber`, `Soc`, `SocSerialNumber`, `Version`, `WebURL`.
- Values: `ProdShortName` = `AXIS Q6325-LE`, `Version` = `12.9.57`, `Soc` = `Axis Artpec-9`,
  `Architecture` = `aarch64`.
- `getAllUnrestrictedProperties` was sent **with no credentials** and returned `Brand`,
  `BuildDate`, `HardwareID`, `ProdFullName`, `ProdNbr`, `ProdShortName`, `ProdType`,
  `ProdVariant`, `SerialNumber`, `Version`, `WebURL`. So a request with no credentials got
  the `ProdShortName`, `Version` and `SerialNumber` keys.
- `getSupportedVersions` returned `{"data": {"apiVersions": ["1.3"]}, "context": "c"}`.

`Version` was `12.9.57`, the same value `param.cgi` gave for `Properties.Firmware.Version`.
Version 1.0.0 used a GET, parsed XML and read a `FirmwareVersion` field. On this camera the GET
returned the error above, the POST returned JSON, and the property list had no key of that name.

---

## WHICH APIS A DEVICE HAS

**Docs** (https://developer.axis.com/vapix/network-video/api-discovery-service/): `getApiList`,
"Get a list of all public APIs available on the system."

**Camera:** POST `/axis-cgi/apidiscovery.cgi` with
`{"apiVersion": "1.0", "context": "c", "method": "getApiList"}` returned 74 entries. Entry
keys seen: `id`, `name`, `version`, `status` and `docLink`. The ids include `analytics-metadata-config`,
`api-discovery`, `application`, `audio-analytics`, `audio-device-control` and `basic-device-info`.

Advice: ask the device which APIs it has. Do not infer it from the firmware number.

---

## PARAMETERS

**Docs** (https://developer.axis.com/vapix/network-video/parameter-management/): the `group`
argument is described as `<group[.name]> [,<group[.name]>...]`, with the example
`param.cgi?action=list&group=Network`.

**Camera:** replies to `GET /axis-cgi/param.cgi?action=list&group=...`. The content type
was recorded for three of the six (`Properties.Firmware`, `Motion`, `NoSuchGroupXyz`) and was
`text/plain` each time.

| `group=` | Reply |
|----------|-------|
| `Properties.Firmware` | `root.Properties.Firmware.BuildDate=...`, `root.Properties.Firmware.BuildNumber=1`, `root.Properties.Firmware.Version=12.9.57` |
| `Properties.Image.Format` | `Properties.Image.Format=av1,jpeg,mjpeg,h264,h265` |
| `Properties.API.HTTP.Version` | `Properties.API.HTTP.Version=3` |
| `Network.eth0` | 5 lines, each starting `root.Network.eth0.` |
| `Motion` | HTTP 200 and the body `# Error: Error -1 getting param in group 'Motion'` |
| `NoSuchGroupXyz` | HTTP 200 and the body `# Error: Error -1 getting param in group 'NoSuchGroupXyz'` |

- The two multi-line replies had `root.` in front of each name. The two single-line parameter
  values (`Properties.API.HTTP.Version`, `Properties.Image.Format`) did not. Advice: strip a leading `root.` before you compare names.
- `Motion` and `NoSuchGroupXyz` both came back as HTTP 200 with an error line. Advice: read the
  body, not only the status.
- `Properties.Image.Format` returned `av1,jpeg,mjpeg,h264,h265`, and the RTSP requests below
  returned SDP naming H264, H265 and AV1. This pass has no source for what the parameter means.

---

## IMAGES AND VIDEO

**Docs** (https://developer.axis.com/vapix/network-video/video-streaming/):
`/axis-cgi/jpg/image.cgi` for a snapshot, `/axis-cgi/mjpg/video.cgi` for Motion JPEG, and
`rtsp://<servername>/axis-media/media.amp[?<parameter>=<value>...]` for RTSP.

**Camera:**

| Request | Result |
|---------|--------|
| `jpg/image.cgi` with no arguments | 200, `image/jpeg`, 1920x1080 |
| `jpg/image.cgi?resolution=640x360` | 200, `image/jpeg`, 640x360 |
| `jpg/image.cgi?Resolution=640x360` | 200, `image/jpeg`, **1920x1080** |
| `jpg/image.cgi?resolution=640x360&bogusparam=1` | 200, `image/jpeg`, 640x360 |
| `mjpg/video.cgi?resolution=320x180` | 200, `multipart/x-mixed-replace; boundary=myboundary` |
| RTSP `media.amp?videocodec=h264&resolution=320x180` | SDP `H264/90000` |
| RTSP `media.amp?videocodec=h265&resolution=320x180` | SDP `H265/90000` |
| RTSP `media.amp?videocodec=av1&resolution=320x180` | SDP `AV1/90000`, no `fmtp` line |

- `Resolution=` in the wrong case returned the same size as a request with no arguments, with a
  200. With `bogusparam=1` added, the status, media type and size were the same as without it.
  Advice: check what came back, not only the status.
- RTSP was run over TCP with digest login. The codec was chosen in the URL and no camera setting
  was changed.

---

## PTZ

**Docs** (https://developer.axis.com/vapix/network-video/pantiltzoom-api/):
`/axis-cgi/com/ptz.cgi`, "Control the PTZ movement." The page's example is
`ptz.cgi?rpan=10&camera=3`.

**Camera** (queries only, no move was sent; all three replies were `text/plain`):

| Request | Reply |
|---------|-------|
| `ptz.cgi?query=position` | one line each for `pan`, `tilt`, `zoom`, `focus`, `brightness`, `autofocus` |
| `ptz.cgi?query=limits` | `MinPan=-180`, `MaxPan=180`, `MinTilt=-90`, `MaxTilt=20`, `MinZoom=1`, `MaxZoom=9999`, and limits for iris, focus, field angle and brightness |
| `ptz.cgi?query=speed` | `speed=0` |

**Not confirmed:** `pan`, `tilt`, `zoom`, `rtilt`, `rzoom`, `continuouspantiltmove` and
`gotoserverpresetname`. Version 1.0.0 listed them. A summary of the documentation page named
them, but they were not read word for word and no move was run. Advice: read the PTZ API page
before you use them.

Version 1.0.0 gave tilt as -90 to 90. This camera reported -90 to 20. Advice: read
`query=limits` from the device before you send a position.

---

## EVENTS

**Docs:**

- SOAP event service at `http://<servername>/vapix/services`, with `GetEventInstances`
  (https://developer.axis.com/vapix/network-video/event-and-action-services/).
- WebSocket: `ws(s)://<device>/vapix/ws-data-stream?sources=events`. The page describes a session
  token from `GET /axis-cgi/wssession.cgi` that is "valid for 15 seconds"
  (https://developer.axis.com/vapix/network-video/event-streaming-over-websocket/).
- MQTT event bridge: "configure your Axis device to publish events to an external MQTT broker",
  with the CGI `/axis-cgi/mqtt/event.cgi`
  (https://developer.axis.com/vapix/network-video/mqtt-event-bridge/).

**Camera:**

| Request | Result |
|---------|--------|
| POST `/vapix/services`, SOAP `GetEventInstances` | 200, `application/soap+xml`, a `GetEventInstancesResponse` |
| GET `/vapix/services` | 405 |
| GET `/axis-cgi/eventnotification.cgi`, with and without `?action=getlist` | 404 |
| GET `/vapix/ws-notifications` | 404 |
| POST `/vapix/ws-notifications` with the same `GetEventInstances` body | 404 |

Version 1.0.0 gave `eventnotification.cgi` and `/vapix/ws-notifications` as the event endpoints. Its 60 second default
for the event subscription TTL was not found in the pages read. No subscription was opened in this pass, and the subscription
request version 1.0.0 described was not sent. The WebSocket and MQTT paths are **Not run**.

---

## APPLICATIONS (ACAP)

**Docs** (https://developer.axis.com/vapix/applications/application-api/):

- `/axis-cgi/applications/control.cgi` takes `action` = `start`, `stop`, `restart` or `remove`.
- `/axis-cgi/applications/upload.cgi` takes a multipart upload with the form field `file`.
- Error 9, "Too many applications are running", carries the note "This limitation was removed in
  AXIS OS 12.6".

**Camera:** `GET /axis-cgi/applications/list.cgi` returned `text/xml`: `<reply result="ok">`
holding 4 `<application>` elements. Attributes seen: `Name`, `ApplicationID`, `NiceName`,
`Vendor`, `VendorHomePage`, `Version`, `Status`, `License`, `LicenseName`,
`LicenseExpirationDate`, `ConfigurationPage`, `SignatureStatus`.

**Not run:** upload, start, stop, restart, remove.

Version 1.0.0 of this repository listed `action=status`, and its `axis-acap.md` also listed
`action=log` and showed an upload with the form field `packfil`. The documentation page lists neither
action and names the field `file`.

**GitHub:** `packfil` appears in Axis's public code, for example
`-F packfil=@Modbus_Prototype_<version>_<architecture>.eap` in `modbus-acap/README.md`. Neither
field name was tried here.

---

## SYSTEM LOG

**Camera:** `GET /axis-cgi/systemlog.cgi` and `GET /axis-cgi/admin/systemlog.cgi` both returned
200 and `text/plain`. Neither path was found in the documentation pages read. Version 1.0.0 said
the log includes DLPU load. That was not checked.

---

## AXISX PRE-FLIGHT

Advice: before an operation on a device, read what the device says about itself. This uses
`device_info` from AUTHENTICATION above. Run together against the camera, `preflight`
returned
`{'model': 'AXIS Q6325-LE', 'firmware': '12.9.57', 'soc': 'Axis Artpec-9', 'architecture': 'aarch64'}`.

```python
def preflight(base, user, password):
    properties = device_info(base, user, password)
    return {
        "model": properties["ProdShortName"],
        "firmware": properties["Version"],
        "soc": properties["Soc"],
        "architecture": properties["Architecture"],
    }
```

Advice: then ask `apidiscovery.cgi` which APIs the device has. Version 1.0.0 derived features
from the firmware major version and gave no source for the mapping.

---

## SECURITY

AXIS OS Hardening Guide: https://help.axis.com/en-us/axis-os-hardening-guide (the page loads; it
was not reviewed here).

The documentation pairs HTTPS with Basic. HTTPS was not tried in this pass.

---

## REMOVED IN 1.1.0

These were in version 1.0.0. This pass has no source for them, or the camera answered differently:

- Bearer tokens and "VAPIX 4.0"
- The rule that VAPIX responses are XML by default and JSON needs an Accept header
- `/axis-cgi/analytics.cgi` (GET returned 404)
- `/axis-cgi/eventnotification.cgi` and `/vapix/ws-notifications` (404 to the requests in EVENTS)
- The firmware compatibility matrix
- Connection limits per chip generation
- The 60 second event subscription lifetime
- The rules that some endpoints require HTTPS, that PTZ speed values are not normalized across
  product families, and that the metadata stream format changed between firmware 9.x and 10.x
- The NDAA statement
- The request wrapper and the event subscription class, which sent no subscription request
