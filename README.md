# Port OS index

An index for Port OS: an MCP cloud API that lets you connect AI to devices.

Connect AI such as Claude, Muse and ChatGPT directly to device providers such as Roborock, Ring, Sonos and many more. Use it directly from your chat agent or CLI.

<!-- Generated from index.json by scripts/render.mjs. Do not edit by hand. -->

## Port OS

| Name | Description |
| --- | --- |
| [portos](https://github.com/portpowered/portos) | The Port OS home repository: what Port OS is and how to get started. Star it to follow the project. |
| [port-os-smart-home-cloud-mcp](https://github.com/portpowered/port-os-smart-home-cloud-mcp) | What the Port OS smart home cloud MCP server does, which AI clients it works with, and one page per device provider such as Roborock MCP and Philips Hue MCP. |
| [portos-cli](https://github.com/portpowered/portos-cli) | The port command line interface: list and control your devices, take snapshots, record clips with sound, and sign in with a device code from machines without a browser. Release binaries for Linux, macOS and Windows. |
| [Website](https://portoperatingsystem.com) | Connect your devices and AI clients. |
| [Documentation](https://portoperatingsystem.com/docs/) | Guides, concepts and the capability reference. |
| [External resources](https://portoperatingsystem.com/docs/reference/external-resources/) | Libraries, repositories, packages, skills and endpoints built against Port OS. |
| [HTTP API reference](https://portoperatingsystem.com/api/) | Every Port OS REST operation, with examples. |
| [MCP server](https://api.portoperatingsystem.com/mcp) | Streamable HTTP MCP endpoint for AI clients (OAuth sign-in required). |
| [llms.txt](https://portoperatingsystem.com/llms.txt) | Machine-readable entry point for agents. |

## Plugins and skills

| Name | Description |
| --- | --- |
| [portos-plugin](https://github.com/portpowered/portos-plugin) | The Port OS plugin for Claude: the hosted MCP connection plus skills. Install with `/plugin install portos --marketplace portpowered/portos-plugin`. |
| [portos-plugin-releases](https://github.com/portpowered/portos-plugin-releases) | The same plugin for Codex, ChatGPT and VS Code, and the release ZIPs for every host. Both plugin repositories are published together from one source commit, so they always carry the same skills and connection. |
| [portos-docs](https://github.com/portpowered/portos-docs) | Customer guides and agent skills; the source for the docs site and the plugin skills. |

## Reference data

| Name | Description |
| --- | --- |
| [portos-reference-data](https://github.com/portpowered/portos-reference-data) | Public OpenAPI schema, capability catalog and agent documentation release assets. |
| [@portpowered/reference-data](https://www.npmjs.com/package/@portpowered/reference-data) | The reference data as an npm package (`npm i @portpowered/reference-data@next`). |
| [github.com/portpowered/portos-reference-data](https://pkg.go.dev/github.com/portpowered/portos-reference-data) | The same reference data as a Go module. |

## Device integration libraries

| Name | Description |
| --- | --- |
| [go-alexa](https://github.com/portpowered/go-alexa) | Unofficial Go wrapper for Alexa APIs. |
| [go-august-lock](https://github.com/portpowered/go-august-lock) | Go client for the unofficial August and Yale lock APIs. |
| [go-google-nest-sdm](https://github.com/portpowered/go-google-nest-sdm) | Go client for Google Nest Smart Device Management. |
| [go-icloud](https://github.com/portpowered/go-icloud) | Go library for iCloud files, photos and Find My. |
| [go-philips](https://github.com/portpowered/go-philips) | Go client for Philips lighting APIs. |
| [go-ring](https://github.com/portpowered/go-ring) | Go library for Ring doorbells: auth, video streams and controls. |
| [go-roborock](https://github.com/portpowered/go-roborock) | Go client for Roborock vacuums. |
| [go-sonos](https://github.com/portpowered/go-sonos) | Go client for Sonos APIs. |
| [go-tile](https://github.com/portpowered/go-tile) | Go client for the unofficial Tile API. |
| [go-tplink](https://github.com/portpowered/go-tplink) | Go library for TP-Link cloud APIs. |
| [go-tuya](https://github.com/portpowered/go-tuya) | Go library for Tuya devices. |
| [go-third-party-template](https://github.com/portpowered/go-third-party-template) | Template for new Go wrappers of third-party APIs. |

## Device apps

| Name | Description |
| --- | --- |
| [portos-android-tv](https://github.com/portpowered/portos-android-tv) | The Port OS app for Android TV and Google TV: install it and the TV becomes a Port OS device that AI can play media on, control and read. |
| [Android TV APK](https://github.com/portpowered/portos-android-tv/releases/latest/download/portos-android-tv.apk) | The newest signed APK from the latest release. Setup: https://portoperatingsystem.com/docs/user-guides/android-tv/ |

## Developer tooling

| Name | Description |
| --- | --- |
| [openapi-linter](https://github.com/portpowered/openapi-linter) | OpenAPI linting with YAML rule packs and Go check APIs. |
| [markdown-linter](https://github.com/portpowered/markdown-linter) | Configurable Markdown linting with rule packs and a Go extension API. |
| [api-docs-website-github-action](https://github.com/portpowered/api-docs-website-github-action) | GitHub Action that turns an OpenAPI or AsyncAPI document into a static site. |
| [portos-ui-rust](https://github.com/portpowered/portos-ui-rust) | The Port OS design tokens as a dependency-free Rust crate: colors, the Manrope type scale, spacing, radii, borders, shadows and breakpoints, plus the same values as CSS custom properties. |
| [cask](https://github.com/portpowered/cask) | Homebrew casks. |

## Contributing

Add or update an entry in `index.json`, run `node scripts/render.mjs`, and commit both files. CI fails when `README.md` is out of date or a link is broken.
