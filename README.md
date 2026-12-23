# acasa for Android

The Android companion app: your drive, uploads, server health, alerts and apps, at home and away.

> **Not started.** This repository holds no code yet, only its rules and checks. Work starts in step 6 of the [build order](https://github.com/acasaorg/acasa/blob/main/docs/architecture/build-order.md).

## What is planned

- Pairing with a QR code that carries the fingerprint of the server's own certificate
- Automatic switching between the home network and the remote address
- Browsing and searching drives and folders, with media previews
- Background uploads, "Save to acasa" in the Share Sheet, and a place in the Android file picker (`DocumentsProvider`)
- Trash, offline pinned files and expiring share links
- Read-only server and disk health, an alerts inbox, optional UnifiedPush alerts and an app launcher

Administration stays in the web interface, which works on phones. The app will be written in Kotlin with Jetpack Compose.

## Commands

Install [mise](https://mise.jdx.dev), then:

```bash
mise install
make check   # workflows, links and leaked secrets
```

## Contributing

Read the [contribution guide](https://github.com/acasaorg/.github/blob/main/CONTRIBUTING.md). All docs are in [docs/README.md](docs/README.md).

## Licence

[Apache-2.0](LICENSE)
