# Live Radio — Android APK Distribution Archive

Historical Live Radio distribution repository containing a prebuilt Android APK and a ZIP archive associated with the web / app build.

Live project reference from the old README:

```text
https://whoisegor.ru/live-radio/
```

This checkout is **not a source-code repository in its current state**. There is no root `package.json`, Gradle project, Android source tree, or unpacked web application. The repository currently contains distribution artifacts rather than a reproducible application build.

## Repository contents

```text
liveradio.apk     prebuilt Android application package
live-radio.zip    archived project / distribution bundle
LICENSE           GPL-3.0 license text
README.md
```

## APK

`liveradio.apk` is a prebuilt binary artifact of approximately 5 MB.

Because the Android source project is not present in the visible repository tree, this repository alone cannot establish:

- the exact Android framework / build tool used;
- package / application ID;
- target SDK;
- signing configuration;
- permissions;
- source code corresponding to the binary;
- reproducible-build steps;
- provenance of bundled radio streams or media assets.

For portfolio purposes, describe this as a historical packaged radio-app artifact rather than a currently maintainable Android codebase.

## ZIP archive

`live-radio.zip` is retained as an additional archive artifact.

The repository does not unpack its contents into version-controlled source files, so normal Git review cannot trace individual source changes inside the ZIP.

If this project is worth preserving as an engineering case, extract the actual source into a dedicated repository / directory and commit text source files directly rather than treating ZIP as the canonical source.

## Reproducibility gap

A polished application repository should ideally contain:

```text
source code
build configuration
lockfiles / dependency definitions
assets
README setup
CI / release workflow
```

so another developer can build the APK from source and compare it with the published artifact.

The current repository does not provide that path.

## Android binary safety

Before asking anyone to install a historical APK:

- verify its package identity;
- inspect requested permissions;
- confirm signing certificate / fingerprint;
- verify the binary has not been modified;
- document the source / build version;
- avoid distributing obsolete binaries that depend on insecure HTTP endpoints or abandoned third-party services.

## Radio / media rights

A packaged radio player can depend on third-party streams, station metadata, logos, and audio content. Technical availability of a stream does not automatically grant redistribution rights.

Verify stream / station usage terms separately from the repository's software license.

## Relationship to later radio projects

This historical artifact belongs to the broader radio / audio exploration that later includes projects such as:

- `radioplayer` — React single-stream player + sleep timer;
- `RadioStop` — AI-enriched radio-player experiment;
- `radiostopplay` — stream-health / failover experiment;
- `VibeFlow` — server-backed radio / library architecture.

For portfolio use, present this repository as an early packaged Android iteration rather than a separate flagship product.

## Current status

**Historical binary / archive repository.** It preserves a Live Radio APK and ZIP bundle, but not the unpacked source needed for normal maintenance or reproducible builds.

## License

The repository contains the **GNU General Public License v3 (GPL-3.0)** text. Ensure the distributed APK / ZIP and corresponding source availability satisfy the GPL obligations that apply to the actual program and included code.