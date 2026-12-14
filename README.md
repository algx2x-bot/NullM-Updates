# NullM Android updates

This public repository hosts the signed Android APK releases and the small `latest.json` update manifest. The game source remains in the private `RE_NullM` repository.

NullM checks this feed when the app opens, downloads a newer APK, verifies its SHA-256 checksum, and asks Android to install it. Future releases are published by the private repository's build workflow.
