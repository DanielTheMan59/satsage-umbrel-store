# Daniel's SatSage Umbrel store

Community App Store for [umbrelOS](https://umbrel.com/) that installs SatSage 1.0.2. The app id is `daniel-satsage`.

## Source

Derived from [Juniormind1/SatSage](https://github.com/Juniormind1/SatSage) `main` at commit [`946a65a9a6f75868c9c97aba573a359dd4c93646`](https://github.com/Juniormind1/SatSage/commit/946a65a9a6f75868c9c97aba573a359dd4c93646) with `scripts/build_umbrel_community_store daniel`.

The only container image is:

```text
ghcr.io/juniormind1/satsage:1.0.2@sha256:55751593db34591f5225da0c77d9b378a64267e4cee496015b2d2ce31805914a
```

That digest is the GHCR manifest list for tag `1.0.2` (`linux/amd64` and `linux/arm64`). Tag `v1.0.2` in the source repo still points at image `1.0.1` and is not used here.

## Add this store

In Umbrel, open **App Store → Community App Stores** and add:

```text
https://github.com/DanielTheMan59/satsage-umbrel-store
```

umbrelOS reads the default branch (`main`) only.

SatSage needs the official **Fulcrum** app on the Umbrel (app id `fulcrum`). Fulcrum depends on **Bitcoin Core**, so both have to be installed. The manifest depends on `fulcrum`. Umbrel fills in Fulcrum's address from `APP_FULCRUM_NODE_IP` and `APP_FULCRUM_NODE_PORT` (plaintext TCP **50002**, no TLS). Electrs is not used.

Wait until Fulcrum has finished indexing before you apply the SatSage update. Umbrel offers the update as soon as the Fulcrum app is installed; it does not wait for the index. Until that index is complete, wallet scans cannot succeed.

The app id stays `daniel-satsage`, so an update keeps wallets and xpubs already stored in this app. Electrs can be uninstalled afterwards if no other app needs it.

## Switching stores

`daniel-satsage` is a different app identity from `satsage` in another store, with its own data directory. Wallet xpubs are not copied across. Re-enter them after switching stores.

## Updates

Umbrel offers an update only when `version` in `daniel-satsage/umbrel-app.yml` changes. A new SatSage program also needs a new image tag and manifest-list digest in `daniel-satsage/docker-compose.yml` in the same commit. A wiring change, such as pointing at Fulcrum, is applied when Umbrel recreates the container, even if the image digest stays the same. Do not publish a floating tag or `:latest`.
