# OneTV Updates

This public repository hosts OneTV Windows x64 release packages and the update manifest used by the app. It does not contain OneTV source code.

The app checks `update.json` from the latest release over HTTPS, verifies the SHA-256 hash, and stages updates for installation after the app closes.
