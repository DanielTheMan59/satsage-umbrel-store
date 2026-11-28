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

SatSage needs **electrs** on the Umbrel. Electrs depends on **Bitcoin Core**, so both have to be installed. The manifest depends on `electrs`; Bitcoin Core's RPC settings come through that dependency. Connection fields are filled in by Umbrel and locked in the app.

## Switching stores

`daniel-satsage` is a different app identity from `satsage` in another store, with its own data directory. Wallet xpubs are not copied across. Re-enter them after switching stores.

## Updates

After reviewing a new SatSage release, bump `version` in `daniel-satsage/umbrel-app.yml` and set `image` in `daniel-satsage/docker-compose.yml` to the new tag **and** manifest-list digest in the same commit. Umbrel offers an update only when `version` changes, and it runs new code only when the image reference changes with it. Do not publish a floating tag or `:latest`.
