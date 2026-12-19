# StatusBar Plugin Template

Template for building [StatusBar](https://github.com/hytfjwr/StatusBar) plugins.

## Quick Start

1. Click **"Use this template"** on GitHub to create your plugin repository
2. Clone your new repo
3. Customize the plugin (see below)
4. `make dev` to build and install locally for testing

## Customization

1. **Makefile** — Update these variables at the top:
   - `PLUGIN_NAME` — Your Swift module name (e.g. `WeatherPlugin`)
   - `PLUGIN_ID` — Reverse-domain identifier (e.g. `com.example.weather`)
   - `VERSION` — Semver version string

2. **Package.swift** — Rename the product, target, and module to match `PLUGIN_NAME`

3. **Sources/** — Rename the `MyPlugin` directory to match your module name, then update the source files

4. **Plugin struct** — Update `PluginManifest` id/name and add your widgets

## Make Targets

| Target | Description |
|--------|-------------|
| `make build` | Release build via SPM |
| `make bundle` | Build + create `.statusplugin` bundle |
| `make package` | Bundle + create `.statusplugin.zip` |
| `make dev` | Bundle + install to `~/.config/statusbar/plugins/` |
| `make clean` | Remove build artifacts |

## Development Workflow

```bash
# Edit code, then:
make dev
# Plugin is installed locally — restart StatusBar or use Dev Mode to load
```

## Releasing

Releases are fully automated via GitHub Actions:

1. Go to **Actions → Release** in your GitHub repository
2. Click **"Run workflow"** and select a bump type (`patch` / `minor` / `major`)
3. The workflow automatically calculates the next version, builds, packages, creates a git tag, and publishes a GitHub Release

### Signing

`make bundle` signs `plugin.dylib` ad hoc by default (`SIGN_IDENTITY ?= -` in the Makefile).

The release workflow signs it with a certificate when the repository has two Actions secrets:

- `SIGNING_CERTIFICATE_P12_BASE64` — the base64 of a `.p12` holding the signing identity
- `SIGNING_CERTIFICATE_PASSWORD` — the password of that `.p12`

The workflow imports the identity into a temporary keychain, accepts it only if its SHA-1 matches `SIGNING_CERTIFICATE_SHA1` in `release.yml`, checks the signature in the packaged zip, and deletes the keychain at the end. Without the secrets, the release is signed ad hoc and the run shows a notice.

Official plugins (plugins by hytfjwr) are signed with the "StatusBar Self-Signed" certificate, the one StatusBar itself is signed with. StatusBar is introducing a check of official plugins against this certificate. If you sign your own plugin, set `SIGNING_CERTIFICATE_SHA1` and `SIGNING_CERTIFICATE_NAME` in `release.yml` to your certificate's SHA-1 and common name.

## Requirements

- macOS 26+
- Swift 6.2 / Xcode 26 beta
- [StatusBarKit](https://github.com/hytfjwr/StatusBarKit) 1.0.0+
