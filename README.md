# LiveRadio

Archived LiveRadio application bundle containing a packaged APK and a zipped Gradle/Java project.

[Product page](https://whoisegor.ru/live-radio/)

## Repository contents

- `liveradio.apk` — historical packaged application.
- `live-radio.zip` — Gradle/Java project archive.
- License and supporting metadata.

## Working with the source archive

Extract `live-radio.zip`, inspect the Gradle configuration, and use the bundled wrapper from inside the extracted project:

```bash
./gradlew test
./gradlew build
```

On Windows, use `gradlew.bat`.

## Security

Treat the APK and ZIP as historical binary artifacts. Verify them before execution and do not assume current platform compatibility.

## Status

Archived application release, not an actively maintained production deployment.
