# Port OS index

An index for Port OS: an MCP cloud API that lets you connect AI to devices.

Connect AI such as Claude, Muse and ChatGPT directly to device providers such as Roborock, Ring, Sonos and many more. Use it directly from your chat agent or CLI.

<!-- Generated from index.json by scripts/render.mjs. Do not edit by hand. -->

## Port OS

| Name | Description |
| --- | --- |
| [portos](https://github.com/portpowered/portos) | The Port OS home repository: what Port OS is and how to get started. Star it to follow the project. |
| [port-os-smart-home-cloud-mcp](https://github.com/portpowered/port-os-smart-home-cloud-mcp) | What the Port OS smart home cloud MCP server does, which AI clients it works with, and one page per device provider such as Roborock MCP and Philips Hue MCP. |
| [portos-cli](https://github.com/portpowered/portos-cli) | The port command line interface: list and control your devices, take snapshots, record clips with sound, and sign in with a device code from machines without a browser. Run it with `npx @portpowered/cli`, or use the release binaries for Linux, macOS and Windows. |
| [support](https://github.com/portpowered/support) | Report a problem with Port OS. Agents are welcome to file issues too. |
| [Website](https://portoperatingsystem.com) | Connect your devices and AI clients. |
| [Documentation](https://portoperatingsystem.com/docs/) | Guides, concepts and the capability reference. |
| [Resources](https://portoperatingsystem.com/docs/resources/) | Every public Port OS repository, app, library, package, schema and agent skill. |
| [HTTP API reference](https://portoperatingsystem.com/api/) | Every Port OS REST operation, with examples. |
| [MCP server](https://api.portoperatingsystem.com/mcp) | Streamable HTTP MCP endpoint for AI clients (OAuth sign-in required). |
| [llms.txt](https://portoperatingsystem.com/llms.txt) | Machine-readable entry point for agents. |

## SDKs and CLI

| Name | Description |
| --- | --- |
| [SDK guide](https://portoperatingsystem.com/docs/sdks/) | Install an SDK, authenticate (token, refresh, PKCE, device code, DPoP), configure retries and test your integration in Go, TypeScript, Python, Rust, Swift or Kotlin. |
| [portos-go](https://github.com/portpowered/portos-go) | The official Go SDK (`go get github.com/portpowered/portos-go`). |
| [portos-js](https://github.com/portpowered/portos-js) | The official TypeScript and JavaScript SDK (`npm install @portpowered/portos`). |
| [portos-python](https://github.com/portpowered/portos-python) | The official Python SDK (`pip install portos`). |
| [portos (Rust)](https://github.com/portpowered/portos-rs/tree/main/crates/portos) | The official Rust SDK, published to crates.io as `portos` (`cargo add portos`). |
| [portos-swift](https://github.com/portpowered/portos-swift) | The official Swift SDK for iOS, macOS and Linux (Swift Package Manager, product `PortOS`). |
| [portos-kotlin](https://github.com/portpowered/portos-kotlin) | The official Kotlin SDK for Android and the JVM (JitPack `com.github.portpowered:portos-kotlin`; Maven Central coming). |
| [portos-sdkgen](https://github.com/portpowered/portos-sdkgen) | The generator that builds every SDK from the published reference data. |
| [CLI guide](https://portoperatingsystem.com/docs/cli/) | Install the port CLI from npm, sign in, print a token for scripts with `port auth token`, and every command. |
| [@portpowered/cli](https://www.npmjs.com/package/@portpowered/cli) | The CLI on npm (`npx @portpowered/cli` or `npm install -g @portpowered/cli`). |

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

## Libraries

| Name | Description |
| --- | --- |
| [portos-rs](https://github.com/portpowered/portos-rs) | Shared Rust client crates for Port OS: types, OAuth sign-in and the device gateway. |
| [portos-ui-rust](https://github.com/portpowered/portos-ui-rust) | The Port OS design tokens as a dependency-free Rust crate: colors, the Manrope type scale, spacing, radii, borders, shadows and breakpoints, plus the same values as CSS custom properties. |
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

## Apps

| Name | Description |
| --- | --- |
| [portos-desktop](https://github.com/portpowered/portos-desktop) | Port OS Desktop: one `portos` program for Windows, macOS and Linux that shares your computer and the devices on your network with Port OS and your AI, and runs a local MCP server. Setup: https://portoperatingsystem.com/docs/guides/devices/how-to-set-up-port-os-desktop/ |
| [portos-echo](https://github.com/portpowered/portos-echo) | ChatGPT on an Amazon Echo Show 8 (2nd gen) in place of Alexa, with your smart home through Port OS. Guide: https://portoperatingsystem.com/blog/how-to-put-chatgpt-on-an-echo-show/ |
| [portos-android-tv](https://github.com/portpowered/portos-android-tv) | The Port OS app for Android TV and Google TV: install it and the TV becomes a Port OS device that AI can play media on, control and read. |
| [Android TV APK](https://github.com/portpowered/portos-android-tv/releases/latest/download/portos-android-tv.apk) | The newest signed APK from the latest release. Setup: https://portoperatingsystem.com/docs/guides/devices/how-to-connect-android-tv/ |

## Contributing

Add or update an entry in `index.json`, run `node scripts/render.mjs`, and commit both files. CI fails when `README.md` is out of date or a link is broken.
