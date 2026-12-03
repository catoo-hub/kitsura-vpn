<div align="center">

  ![Kitsura VPN Background](./src-tauri/images/background.png)

  <h1>
    <img src="./src-tauri/icons/icon.png" alt="Kitsura VPN" width="64" />
    Kitsura VPN
  </h1>

  <p>
    <strong>A desktop proxy client built with Rust & <a href="https://github.com/tauri-apps/tauri">Tauri</a></strong><br>
    Fork of <a href="https://github.com/clash-verge-rev/clash-verge-rev">Clash Verge Rev</a>
  </p>

  <p>
    <a href="https://github.com/catoo-hub/kitsura-vpn/releases">
      <img src="https://img.shields.io/github/v/release/catoo-hub/kitsura-vpn?style=for-the-badge&logo=github" alt="Latest Release">
    </a>
    <a href="https://github.com/catoo-hub/kitsura-vpn/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/catoo-hub/kitsura-vpn?style=for-the-badge" alt="License">
    </a>
    <a href="https://github.com/catoo-hub/kitsura-vpn/stargazers">
      <img src="https://img.shields.io/github/stars/catoo-hub/kitsura-vpn?style=for-the-badge&logo=star" alt="Stars">
    </a>
  </p>

</div>

[English](README.md) · [Русский](README-RU.md)

## About

Kitsura VPN is a desktop proxy client derived from [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev). It combines a React / TypeScript interface, a Rust / Tauri 2 desktop layer, and the [Mihomo](https://github.com/MetaCubeX/mihomo) proxy core.

This repository contains the Kitsura adaptation of that upstream work. Features inherited from Clash Verge Rev and Mihomo should not be read as original Kitsura implementations. The upstream acknowledgements and GPL license remain applicable.

## Features

- Profile and subscription management, proxy selection, and rule editing.
- System proxy integration and TUN mode through the proxy core and service integration.
- Light/dark themes, translated UI, and configuration editing with Monaco.
- WebDAV backup and synchronization.

## Installation and status

Download an artifact for your platform from [releases](https://github.com/catoo-hub/kitsura-vpn/releases). Windows is the primary target. The source also contains Linux and macOS integration; the presence of that code is not a guarantee of working packages or tested support on every platform and architecture.

You need your own proxy configuration or subscription. No service credentials are bundled.

## Development

Use **Node.js 22** (as in the release workflow), **pnpm 9.13.2** (`packageManager`), a current stable **Rust** toolchain, and the native dependencies for Tauri 2 on your OS. See [CONTRIBUTING.md](CONTRIBUTING.md) for platform prerequisites.

```sh
git clone https://github.com/catoo-hub/kitsura-vpn.git
cd kitsura-vpn
pnpm install --frozen-lockfile
pnpm run prebuild
pnpm dev
```

`prebuild` downloads the proxy cores and platform resources into generated directories; it needs network access and a working `rustc`. Review `scripts/prebuild.mjs` before using it in a restricted environment. `pnpm dev` launches the Tauri app; `pnpm run web:dev` starts only the Vite frontend.

Available checks and builds, as defined in `package.json`:

```sh
pnpm run web:build
pnpm run format:check
pnpm run clippy
pnpm build
```

`web:build` runs TypeScript checking and builds the frontend. `clippy` checks Rust; it needs the prepared native resources. `build` creates a desktop bundle for the host platform. Cross-compilation needs the appropriate target and native toolchain; there are no `build:windows`, `build:linux`, or `build:macos` scripts.

## Structure and configuration

- `src/`: React UI, state, translations, and calls to the desktop API.
- `src-tauri/src/`: Rust commands, profiles, proxy configuration, and service integration.
- `src-tauri/tauri.conf.json`: desktop build and bundle configuration.
- `scripts/`: resource preparation and release tooling.
- `.github/workflows/`: checks and packaging workflows.

Ordinary development does not require a repository `.env`. Signing and release automation use separate credentials; never commit signing keys, tokens, or real subscription URLs. Local `.env` variants are ignored.

## Acknowledgements and license

- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) and [Clash Verge](https://github.com/zzzgydi/clash-verge): upstream application.
- [Tauri](https://github.com/tauri-apps/tauri) and [Vite](https://github.com/vitejs/vite): desktop and frontend tooling.
- [Mihomo](https://github.com/MetaCubeX/mihomo) and [Clash](https://github.com/Dreamacro/clash): proxy technology.
- [Clash for Windows](https://github.com/Fndroid/clash_for_windows_pkg): upstream inspiration.

[GPL-3.0 license](LICENSE) · [Contributing](CONTRIBUTING.md) · [Telegram](https://t.me/kitsuravpn)
