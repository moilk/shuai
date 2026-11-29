# Installing on an iPad

Build Shuai from source on a Mac, then use Xcode to sign and install it on your iPad.
A free Apple Account can use Xcode's Personal Team for installation.
[Apple Personal Team requirements](https://developer.apple.com/help/account/basics/about-your-developer-account/)

## Requirements

| Item | Notes |
|---|---|
| Mac with Xcode | Xcode with the iOS 26 SDK or newer. If `xcode-select -p` points at the Command Line Tools, set `DEVELOPER_DIR` to Xcode's `Contents/Developer` directory. |
| iPad on iPadOS 18 or newer | The app targets iPad only (deployment target 18.0). |
| Rust (rustup, stable) | `rustup target add aarch64-apple-ios aarch64-apple-ios-sim aarch64-apple-darwin x86_64-unknown-linux-musl aarch64-unknown-linux-musl` |
| XcodeGen | `brew install xcodegen` |
| zig + cargo-zigbuild | Cross-compile the server-side `shuai-agent`: `brew install zig` and `cargo install cargo-zigbuild --locked` |
| Apple Account | Sign in under **Xcode → Settings → Apple Accounts**. |

## Build

From the repository root:

```sh
# 1. Cross-compile shuai-agent (static Linux musl binaries, x86_64 + aarch64).
#    Output: apple/App/Resources/agent/ (gitignored), bundled into the app.
scripts/build-agent.sh

# 2. Build the Rust core as ShuaiCoreFFI.xcframework and generate the Swift bindings.
scripts/build-xcframework.sh

# 3. Generate the Xcode project (the .xcodeproj is generated and never committed).
cd apple/App && xcodegen generate
open Shuai.xcodeproj
```

> **Never install or distribute an xcframework built with `SHUAI_FFI_TESTKIT=1`.** That mode
> compiles an in-process SSH server with hard-coded credentials into the library for tests. A
> normal `scripts/build-xcframework.sh` run ends with `scripts/check-no-testkit.sh`, which fails if
> the test server is present. To replace a testkit build, run the script again without the
> variable.

Release builds fail when `apple/App/Resources/agent/shuai-agent-*` is missing (a pre-build check
in `project.yml`). Debug builds only warn, but the app then cannot enable AI integration on a host.

## Configure signing (once)

Signing lives in two xcconfig files, never in the generated project:

- `apple/App/Signing.xcconfig` sets the project defaults.
- `apple/App/Local.xcconfig` contains your development team and app identifier. XcodeGen reads it
  through `Signing.xcconfig` whenever it regenerates the project.

1. Copy the template:
   ```sh
   cp apple/App/Local.xcconfig.example apple/App/Local.xcconfig
   ```
2. Edit `apple/App/Local.xcconfig`:
   - `DEVELOPMENT_TEAM` is your Team ID in Xcode.
   - `SHUAI_BUNDLE_ID` is a unique identifier for your team, such as `io.github.<your-name>.shuai`.
     Keep the same identifier when updating an existing installation.
   - Keep `CODE_SIGNING_ALLOWED = YES`.
3. Regenerate: `cd apple/App && xcodegen generate`, open `Shuai.xcodeproj` and check that the
   Signing section shows your team without errors.

## Prepare the iPad

1. Connect the iPad (USB or the same network) and select it as the run destination in Xcode.
2. Enable **Developer Mode**: Settings > Privacy & Security > Developer Mode, then restart and
   confirm. The option appears only after the iPad has been connected to Xcode once.
3. Run (⌘R) to install and launch. If iPadOS asks you to trust the developer, go to
   **Settings → General → VPN & Device Management** and follow the trust prompts.
4. Open Shuai from the Home Screen.

Continue with [Getting started](getting-started.md).

## Update or renew signing

- **Update the code.** Sync your checkout, rebuild the Linux agents and the Rust XCFramework, then
  regenerate the Xcode project. Select the same iPad and run again.
- **Renew signing.** A Personal Team provisioning profile expires after seven days. Run the project
  again in Xcode to renew the profile and reinstall the app. You can reuse the built agents and
  XCFramework if their inputs are unchanged.
- **Preserve your setup.** Install over the existing copy with the same signing team and bundle
  identifier to keep access to your hosts, settings and SSH keys.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Keychain error `-34018` (errSecMissingEntitlement) | The app is unsigned. For a device, set `DEVELOPMENT_TEAM` and `CODE_SIGNING_ALLOWED = YES` in `Local.xcconfig`, then `xcodegen generate`. Simulator builds are ad-hoc signed by `project.yml` and need nothing. |
| "Failed to register bundle identifier" / "No profiles for 'io.github.moilk.shuai' were found" | Set a unique `SHUAI_BUNDLE_ID` in `Local.xcconfig`, check `DEVELOPMENT_TEAM`, regenerate. |
| "Untrusted Developer", the app does not open | Settings > General > VPN & Device Management > trust your developer certificate. |
| Xcode does not list the iPad / asks for Developer Mode | Connect it, tap "Trust This Computer", enable Developer Mode and restart. |
| The app quits immediately after a week | The profile expired: run from Xcode again. |
| Build error `Bundled agent binaries missing` | Run `scripts/build-agent.sh` (needs zig and cargo-zigbuild). |
| Missing `ShuaiCoreFFI` module or generated bindings | Run `scripts/build-xcframework.sh` (outputs `apple/ShuaiKit/ShuaiCoreFFI.xcframework`, gitignored). |
| Command-line errors mentioning CommandLineTools | Set `DEVELOPER_DIR` to your Xcode.app's `Contents/Developer`, or switch with `sudo xcode-select -s <path to Xcode.app>/Contents/Developer`. |
