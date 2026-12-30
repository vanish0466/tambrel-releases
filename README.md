# Tambrel Releases

This repository publishes Windows installer builds for **Tambrel** alongside their SHA-256 checksums and Ed25519-signed `latest.json` update manifests for the in-app updater.

Tambrel's source code is private. Windows installers are currently Authenticode-unsigned; verify downloads against `latest.json.sig` (checked automatically by Tambrel's in-app updater) or `SHA256SUMS.txt`.