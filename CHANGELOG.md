# CHANGELOG

All notable changes to the Axis Developer Knowledge Base are documented here.

Format: `[version] - date — description`

---

## [1.1.0] - 2026-12-06 — Correction pass

Version 1.0.0 stated things with no source. This release checks `axis-vapix.md` against one
camera (AXIS Q6325-LE, AXIS OS 12.9.57, read-only requests over HTTP and RTSP) and Axis's
documentation, checks `axis-acap.md` against Axis's documentation and public GitHub
repositories, and removes what could not be sourced. This is a summary. The REMOVED section at
the end of each of those two files has the detail.

### Corrected
- `basicdeviceinfo.cgi` is a JSON POST. A GET returned HTTP 200 with an error body. The firmware
  field is `Version`, not `FirmwareVersion`.
- The authentication page describes Basic and Digest. No mention of bearer tokens was found on
  it. "VAPIX 4.0" was not found on the VAPIX pages read.
- Event paths in the documentation: `/vapix/services` (SOAP),
  `/vapix/ws-data-stream?sources=events` (WebSocket) and the MQTT event bridge. On the camera,
  the requests sent to `/axis-cgi/eventnotification.cgi` (with and without `?action=getlist`)
  and to `/vapix/ws-notifications` returned 404.
- The documented `applications/control.cgi` actions are `start`, `stop`, `restart`, `remove`.
  `status` and `log` are not among them. The documented upload field is `file`.
- The ACAP documentation is at developer.axis.com/acap. Its version history lists ACAP 13.
- The SDK image tag format is `<image-version>-<architecture>-<container-distribution>`. The
  page names no `latest` tag.
- `acap-runtime` (gRPC) and `acap-computer-vision-sdk` are archived on GitHub.
- On the camera, `ptz.cgi?query=limits` reported a tilt range of -90 to 20. Version 1.0.0 gave
  -90 to 90.

### Removed
- Two function names and a constant from the C samples, and one command from a shell sample,
  that return no hits in a code search of Axis's public GitHub organization:
  `acap_runtime_request_inference_async`, `acap_memory_register_pressure_callback`,
  `AX_EVENT_TOPIC_MOTION_ALARM`, `acap-sdk-utils`. The samples went with them.
- `/axis-cgi/analytics.cgi` (GET returned 404 on the camera)
- RAM, storage, TOPS, model size, application count and connection limits per chip generation
- Vision Transformer support claims
- DLPU scheduling rules, memory watchdog rules, the firmware compatibility matrix, the 60 second
  event subscription lifetime, the NDAA statement in `axis-vapix.md`
- `axisx-voice-patterns.md` and `competitive-context.md`: sales notes, which this repository no
  longer covers
- Slash commands in `CLAUDE.md` that this repository never contained
- The folder paths (`api/`, `development/`, `intelligence/`, `resources/`) that never existed.
  The files are in the repository root.

---

## [1.0.0] - 2026-02-17 — Initial Release

This repository's commit history starts at version 1.1.0. Version 1.0.0 is not in it.

### Added
- `README.md` — Project overview, usage guide, official resource index
- `CLAUDE.md` — AI agent context and consumption instructions
- `axis-resources.md` — Index of official and community resources
- `axis-vapix.md` — VAPIX API patterns, authentication methods, endpoint map, gotchas
- `axis-acap.md` — ACAP development notes
- `axisx-voice-patterns.md` — Integrator query decoder, vague word translations, common scenarios
- `competitive-context.md` — Competitive positioning vs Hikvision/Dahua, Avigilon, Genetec, Bosch

---

## UPCOMING

### Planned
- [ ] `axis-scene-metadata.md` — Dedicated Scene Metadata integration guide
- [ ] `axisx-faq.md` — The 50 most common integrator questions with answers
- [ ] `axis-acap-app-catalog.md` — Curated ACAP third-party app catalog by use case
- [ ] `axis-vapix-cookbook.md` — Complete working code examples for common VAPIX workflows
- [ ] Automated monitoring: overnight agent watching Axis developer news, GitHub, pandosme
- [ ] Query accuracy scoring: test suite of real integrator questions with ground truth answers
