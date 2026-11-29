# Roadmap

## Current status

Shuai for iPad is available through [source installation](user/installation.md).
[Getting started](user/getting-started.md) covers the current app.

Automated tests cover the core, SSH integration and iPad UI. The
[device QA checklist](development/device-qa-checklist.md) tracks physical iPad coverage for input
methods, hardware keyboards, scrolling, Stage Manager, reconnection and notifications.

## v1.x

- Image paste: upload the image to the server and insert its path.
- SFTP file browser (and SFTP-based uploads).
- Secure Enclave keys.
- iCloud sync of host profiles.
- Customizable keyboard shortcuts in Settings.
- ⌘. sends Esc.

## v2

- APNs relay with Live Activities and lock-screen approvals.
- Clean-room, MIT-licensed mosh-compatible transport in Rust ([ADR 0004](adr/0004-mit-license-no-mosh.md)).
- Native `tmux -CC` splits with per-pane views ([ADR 0006](adr/0006-tmux-control-side-channel.md)).
- Android app (Jetpack Compose on the same Rust core, libghostty-vt renderer).
