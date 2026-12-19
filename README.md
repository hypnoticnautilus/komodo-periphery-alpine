# komodo-periphery-alpine

> [!WARNING]
> **This repository is no longer maintained.** Please use [nano9g/komodo-alpine](https://github.com/nano9g/komodo-alpine) instead, or feel free to fork this project if you wish to maintain it yourself.

Alpine Linux (`x86_64-linux-musl`) `.apk` packages and OpenRC service scripts for the [Komodo](https://github.com/moghtech/komodo) Periphery agent.

## Packages

Each release provides:

- `komodo-periphery-<version>-r0.apk` — installs `/usr/bin/periphery`
- `komodo-periphery-openrc-<version>-r0.apk` — installs `/etc/init.d/komodo-periphery` and `/etc/conf.d/komodo-periphery`
- `komodo-periphery-x86_64-linux-musl` — standalone binary if you prefer not to install via `apk`
- `*.rsa.pub` — `abuild` public signing key (place in `/etc/apk/keys/` to verify `.apk` signatures)

## Installing from Releases

1. Download `komodo-periphery-<version>-r0.apk` and `komodo-periphery-openrc-<version>-r0.apk` from the [Releases](https://github.com/hypnoticnautilus/komodo-periphery-alpine/releases) page.
2. Install the packages on your Alpine Linux `x86_64` host:

   ```sh
   apk add --allow-untrusted ./komodo-periphery-*.apk
   ```

   *(If you have the repository's `.rsa.pub` signing key in `/etc/apk/keys/`, you can omit `--allow-untrusted`.)*

3. Configure and start the OpenRC service:

   ```sh
   # Optional: edit /etc/conf.d/komodo-periphery to pass PERIPHERY_ARGS
   rc-update add komodo-periphery default
   rc-service komodo-periphery start
   ```

### Standalone Binary

If you don't want to install from `.apk`, download `komodo-periphery-x86_64-linux-musl` from the [Releases](https://github.com/hypnoticnautilus/komodo-periphery-alpine/releases) page, make it executable, and run it directly:

```sh
chmod +x komodo-periphery-x86_64-linux-musl
./komodo-periphery-x86_64-linux-musl
```

## Building a New Release

The [Alpine APK (x86_64-linux-musl)](.github/workflows/alpine-apk.yml) GitHub Actions workflow checks out a specific upstream `moghtech/komodo` tag, builds `komodo_periphery` in `rust:alpine`, packages it with `abuild`, verifies installation in `alpine:latest`, and publishes the `.apk` files to a GitHub Release.

### Via GitHub CLI

```sh
gh workflow run alpine-apk.yml --repo hypnoticnautilus/komodo-periphery-alpine -f tag=v2.3.4
```

### Via GitHub UI

1. Open **Actions** → **Alpine APK (x86_64-linux-musl)**.
2. Click **Run workflow**.
3. Enter the upstream `moghtech/komodo` tag (e.g. `v2.3.4`) and click **Run workflow**.

### Signing Keys (Optional)

If `ABUILD_PRIVATE_KEY` and `ABUILD_KEY_NAME` are configured in repository secrets, `abuild` signs the `.apk` packages with that key. Otherwise, an ephemeral key is generated for the run.
