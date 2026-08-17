# Completion plan

1. Classify `liveradio` accurately: the current branch contains README/license plus a ZIP archive and a prebuilt Android APK, but no visible unpacked source tree. It cannot presently be reviewed or maintained as source code.
2. Establish provenance for `live-radio.zip` and `liveradio.apk`: project/version, build date, original source repository/toolchain and whether the APK was built from the ZIP contents. Do not claim reproducible Android engineering until that relationship is verified.
3. Inspect the ZIP in a controlled local workflow before deciding whether source should be imported into the repository. Preserve archive hashes and original files so provenance is not lost.
4. Treat the APK as an untrusted historical binary until verified: calculate/document checksum, signing certificate/package/version and scan/analyze it before recommending installation. README should not casually instruct users to sideload an unverifiable binary.
5. Determine radio-stream/catalog provenance and licensing from source/archive. A player UI does not itself grant redistribution/streaming rights; document that station availability and rights belong to their respective providers.
6. If recoverable source exists, create a separate modernization branch with documented Android/Gradle/SDK versions rather than editing generated/binary artifacts directly.
7. For any revived player, implement resilient audio lifecycle: foreground/background playback rules, interruptions, reconnect/timeouts, stream format errors, metadata absence and explicit stop controls.
8. Add privacy/security review for network requests, cleartext HTTP streams, analytics/permissions and external links before distributing a new build. Request only permissions actually required for playback.
9. Once source is verified, add reproducible build instructions and basic playback/catalog tests; until then, completion means truthful archival documentation, not fabricated CI/build claims.
10. Rewrite README as archival release documentation: what files exist, binary/source provenance, verification hashes, supported/unknown platform details, licensing/security caveats and whether the project is safe/reproducible to build or install.
