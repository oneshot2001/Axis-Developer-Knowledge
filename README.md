# Axis Developer Knowledge Base

Reference notes for working with Axis Communications devices: VAPIX requests, ACAP development,
and where the official documentation lives. The files are plain Markdown that an AI agent or a
person can load.

## Status

Version 1.1.0 (2026-12-06) is a correction pass. Version 1.0.0 listed paths that returned 404
on the test camera, names that returned no hits in a search of Axis's public GitHub
organization, and limits with no source. `CHANGELOG.md` has a summary.

| File | Checked against |
|------|-----------------|
| `axis-vapix.md` | Read-only HTTP and RTSP requests to one camera (AXIS Q6325-LE, AXIS OS 12.9.57) and Axis's VAPIX documentation, 2026-12-06 |
| `axis-acap.md` | Axis's ACAP documentation and Axis's public GitHub repositories, 2026-12-06. Nothing was built or installed. |
| `axis-resources.md` | Every link returned HTTP 200 on 2026-12-06, with redirects followed |

One camera on one firmware is a thin sample. A line marked "Camera" says what that device did.
Check your own.

## Files

```
README.md
CLAUDE.md                  Instructions for an AI agent that loads these files
axis-resources.md          Index of official and community sources
axis-vapix.md              VAPIX requests, with what one camera answered
axis-acap.md               ACAP: SDK, architectures, APIs, build and install
CHANGELOG.md
LICENSE
.gitignore
```

## Use

With Claude Code, put these files in a project and keep `CLAUDE.md` at its root. With another
agent, point it at the files. `axis-vapix.md` and `axis-acap.md` label camera
observations, Axis documentation and GitHub results as Camera, Docs and GitHub. Any other source
is named in the text.

## Official sources

| Resource | URL |
|----------|-----|
| VAPIX documentation | https://developer.axis.com/vapix/ |
| ACAP documentation | https://developer.axis.com/acap/ |
| Axis on GitHub | https://github.com/AxisCommunications |
| For developers | https://www.axis.com/en-us/for-developers |
| Product Selector | https://www.axis.com/en-us/support/tools/product-selector |
| Developer news | https://www.axis.com/en-us/for-developers/news |

## Community

| Resource | URL | What it is |
|----------|-----|------------|
| pandosme (Fred Juhlin) | https://github.com/pandosme | ACAP demo applications and Node-RED nodes |

## License

MIT.

## Maintained by

[oneshot2001](https://github.com/oneshot2001), for the AxisX project.
