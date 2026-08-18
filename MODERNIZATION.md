# Live Radio — Recovery & Preservation Roadmap

The repository is currently an APK/ZIP distribution archive rather than a reproducible source-code project.

## 10 tasks

1. Record checksums, package metadata and signing certificate information for the historical APK.
2. Unpack `live-radio.zip` in a recovery branch and identify the original web/app source tree.
3. Recover build tooling, dependency manifests and Android/PWA packaging configuration if present.
4. Inspect the APK for target SDK, permissions, embedded endpoints and network security assumptions before recommending installation.
5. Verify the provenance and usage rights of radio streams, station metadata, logos and artwork.
6. Remove or replace dead/insecure HTTP stream endpoints in any revived build.
7. Add a reproducible build path so a new APK can be generated from source and compared with release artifacts.
8. Add playback loading, buffering, stream-unavailable and reconnect states to a modernized version.
9. Capture screenshots/video of the historical interface for portfolio preservation before redesign work.
10. Position this as a historical radio-app shipping artifact unless source recovery establishes a maintainable engineering case.

## Portfolio value

Useful evidence of packaged mobile/web experimentation, but engineering claims should stay limited until source and build provenance are recovered.