# kiosk-files-blood

SHA-256 / FNV manifest for kiosk file sets (new tool) — blood edition.

> **Honest scope.** Upstream: ventoy/KioskFiles contains only a LICENSE file: no code, no files, no description. There is nothing upstream to adopt or port, and this repository does not pretend otherwise.
> This is original clean-room code written for this repository. It does
> **not** reproduce any upstream KioskFiles behaviour, because none is published. If upstream publishes files/spec, this should be revisited.

## What it does

It can build and verify a manifest of a kiosk file set so a deployed machine can be proven to match the approved set (Rust: SHA-256 with changed/missing/extra detection; Blood: FNV-1a 32-bit change detection).

## Usage

```
kiosk-files-blood manifest <dir> [out-file] | verify <dir> <manifest-file> (Rust) | checksum <file> (Blood)
kiosk-files-blood --version
```

## Build and test

Blood 0.0.26 (early pre-alpha language), single `main.blood`.

```
blood check . && blood test . && blood build . --release -o kiosk-files-blood
```

## Licence

GPL-3.0-or-later. See `LICENSE`. Not affiliated with the Ventoy project;
file formats and command layouts follow public documentation.
AI-generated, human-reviewed.
