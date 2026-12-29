# CouchTube

CouchTube is a controller-first YouTube desktop client designed for the living room. Its interface is built around a television-style browsing experience, gamepad navigation, and keyboard controls, with Linux Mint as the primary desktop target.

## What CouchTube is

CouchTube brings a couch-friendly interface to desktop video browsing. It is designed for use with a controller from across the room, while remaining usable with a mouse and keyboard.

## Features

- Controller navigation with a gamepad, including directional focus and confirm/back actions.
- A television-inspired interface with large, readable navigation and video cards.
- YouTube video search, playback, subscriptions, playlists, and local history.
- Privacy-conscious browsing with local data storage.
- Linux desktop packaging, with Linux Mint as the primary target.
- Keyboard and mouse support alongside controller input.

## Downloads

CouchTube releases and installable builds are published on the [GitHub Releases page](https://github.com/CherriSlime/CouchTube/releases).

Linux packages are the primary distribution target. Available formats depend on the published release.

## Building from source

CouchTube uses Electron, Vue, and pnpm.

```bash
pnpm install
pnpm run dev
```

To create a Linux release build, use the repository's build scripts:

```bash
pnpm run pack
pnpm run build-release:x64
```

## Contributing and bug reports

Please use the [CouchTube issue tracker](https://github.com/CherriSlime/CouchTube/issues) for bug reports and feature requests. Pull requests are welcome.

## License and notices

CouchTube is distributed under the GNU Affero General Public License, version 3 or later (AGPL-3.0-or-later). See [LICENSE](LICENSE) for the full license text.

CouchTube contains code and dependencies from other open-source projects. Their existing copyright notices and license terms remain applicable. CouchTube is an independently maintained fork and is not an official product of any upstream project.
