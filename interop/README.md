# CulpeoStream Interoperability Fixtures

This directory contains conformance test fixtures for CulpeoStream implementations. All compliant implementations MUST produce and accept the messages defined here.

## Structure

```
interop/
  fixtures/          # Canonical text representations of individual frames
  scenarios/         # Multi-turn message sequences as NDJSON
  README.md          # This file
```

## Fixture Format

### Frame fixtures (`fixtures/*.txt`)

Each `.txt` file contains the UTF-8 text representation of a single control frame (as it would appear inside a WebSocket text message). Lines are separated by `\r\n`. A blank line (bare `\r\n`) terminates the header block. The body follows as a single JSON object.

Binary (media) frame fixtures are stored as two files:
- `<name>.headers.txt` — the header block (same format as above, body omitted)
- `<name>.body.bin` — the raw binary payload

### Scenario fixtures (`scenarios/*.ndjson`)

Each `.ndjson` file describes a complete interaction sequence. Each line is a JSON object:

```json
{"direction": "client|server", "transport": "text|binary", "frame": "<fixture-name>"}
```

`frame` references a file in `fixtures/` (without extension). For binary frames, both `.headers.txt` and `.body.bin` must be present.

## Conformance Requirements

An implementation MUST:

1. **Accept** every fixture in `fixtures/` without error when received.
2. **Produce** frames structurally equivalent to the relevant fixture when the described scenario is executed (header names are case-insensitive; JSON object key order is unspecified; whitespace in JSON values is insignificant).
3. **Complete** each scenario in `scenarios/` successfully (no unexpected `culpeo.close` or dropped connection).

Implementations SHOULD run all scenarios as part of their CI suite using a loopback connection between client and server roles.
