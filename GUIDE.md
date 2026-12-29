# Bitwarden Vault for Switchblade 1.0.0

[Overview](README.md) · [Commands](#commands) · [Keyboard and preferences](#keyboard-and-preferences) · [Build and verification](#build-and-verification)

This independent macOS extension uses Switchblade schema 2 and plugin ABI 1. Switchblade draws every view, including forms, action menus, search results and the detail panel. The included windowless Swift service invokes the official Bitwarden CLI. This project is unaffiliated with Bitwarden, Raycast and Switchblade. The screenshots in [previews](previews/) use a separate profile with synthetic data.

## Install or update

Use macOS 15+ on Apple Silicon and [Switchblade](https://anoma.ly/switchblade/) in `/Applications` with its default profile. The extension runs the official `bitwarden-cli` through a local helper because Switchblade’s WASM sandbox cannot launch `bw`. Tested with Switchblade 0.1.9 and Bitwarden CLI 2026.10.0.

Run the [install command](README.md#install) as the logged-in user, without `sudo`. The helper needs the [Homebrew](https://brew.sh/) packages `bitwarden-cli` and `node` under `/opt/homebrew`. If you already have Homebrew, you can install missing packages in the same step:

```sh
curl -fsSL --proto '=https' https://github.com/mocki-toki/switchblade-bitwarden/releases/download/v1.0.0/install.sh | sh -s -- --with-deps
```

The installer never installs Homebrew or Switchblade. Use `--check` instead to validate the build and dependencies without installing. Type `bw` in Switchblade to begin. For updates, use the command from the new release. Updates preserve pairing and preferences. A running helper finishes its session before launchd starts the replacement.

## Verify the download

This preview uses ad-hoc signatures and has no Apple notarization. Gatekeeper may block it. Tests used a synthetic vault. Use a test account while evaluating the preview.

The one-line command runs the downloaded script immediately. To inspect it first, download `install.sh` and `install.sh.sha256` from [the 1.0.0 release](https://github.com/mocki-toki/switchblade-bitwarden/releases/tag/v1.0.0). In the download directory, run:

```sh
shasum -a 256 -c install.sh.sha256 && sh install.sh --check
```

The checksum detects corruption. For independent verification, compare the SHA-256 digest with a trusted copy from another channel. If the check passes and you trust the release, run `sh install.sh`. The script contains the complete installer, including the extension and helper. GitHub’s automatically generated source archives contain the documentation and screenshots only.

## Uninstall

Run `bwlock` in Switchblade, then run `sh install.sh --uninstall` from the folder containing the downloaded installer. This removes the pack, helper and LaunchAgent. It leaves Homebrew packages, the CLI profile and the extension's private data (`~/.local/share/switchblade/plugin-bitwarden.secrets` and `~/.local/share/switchblade/bitwarden-state/`) intact. Removing the pack inside Switchblade alone leaves the helper installed.

## Commands

| Keyword | Command | What it does |
| --- | --- | --- |
| `bw` | Search Bitwarden Vault | Search across folders, logins, cards, identities, secure notes and SSH keys. Return opens fields by default. |
| `bwotp` | Bitwarden Authenticator | Show current codes and time remaining. Matching browser hosts appear first when Switchblade can read the active tab. |
| `bwgen` | Generate Bitwarden Password | Customize a password or passphrase, preview it, regenerate with ⌘R or copy with Return. |
| `bwquick` | Generate Bitwarden Password (Quick) | Use the saved options. Tab lets you override the password length for one run. |
| `bwfolder` | Create Bitwarden Folder | Add a personal folder. |
| `bwnew` | Create Bitwarden Login | Enter a password or generate one from ⌘K. Use Shift+Return for additional website URIs. |
| `bwlock` | Lock Bitwarden Vault | Clear the extension session and its temporary clipboard entry and lock the CLI profile. |
| `bwlogout` | Logout of Bitwarden | Confirm sign-out from the CLI profile. This clears the extension cache and local favorites. |
| `bwsend` | Create Bitwarden Send | Share text or a file. Set expiration, deletion, access limits, password, visibility and private notes. |
| `bwsends` | Search Bitwarden Sends | Filter, copy or paste links, edit, remove a password or delete a Send. |
| `bwreceive` | Receive Bitwarden Send | Enter the complete Send URL and optional password in protected fields. Read text or choose a download directory. |

## Keyboard and preferences

- Return uses the action in the footer. ⌘K lists other actions for the selected row and the vault. ⌘R syncs vault, code and Send lists. Escape goes back or dismisses the command. In forms use Tab or ↑/↓ to move, ←/→ to choose an option and Space to toggle a checkbox. ⌘Delete clears the current input.
- In `bw`, choose **Filter by Folder**, **Edit Item** or **Extension Preferences** from ⌘K. The filter applies before pagination. Use the last row or ⌘K to change pages. A star marks a favorite. Local favorites and order are saved on this Mac; the Favorite checkbox in Edit Item changes the Bitwarden item itself.
- Select a field to copy, paste, reveal a masked value, open a website or toggle the detail panel. Reveals time out after 15 seconds. Protected items require confirmation. Leave secret fields blank in Edit Item to preserve them. Switchblade clears secret inputs on submission; re-enter any changed secrets after a validation error. The editor fetches the latest revision before saving and rejects conflicting changes. Existing SSH key material, passkeys, linked fields and unedited metadata are passed through to the CLI.
- Preferences control the primary item/code actions, quick generation, closing after copy, clipboard timeout, vault timeout, automatic sync, active-tab matching, encrypted cache, generator preview and optional server CA certificate. The default is **Show Details** for vault items and **Copy** for codes. Quick generation starts in **Copy** mode; use **Copy and Paste to Active App** to opt into automatic insertion.

## Integration and limits

- The service uses the Homebrew CLI at `/opt/homebrew/bin/bw`, its current account and its configured server. If signed out, enter the API client ID and secret and optionally a server URL and CA certificate. API credentials are used for that login only. Unlock and reprompt replace earlier CLI sessions for this profile. The desktop app has its own lock state.
- The master password goes to the CLI through standard input. The session stays in memory. The default timeout is 15 minutes; Mac lock, sleep and user switching clear the session. Cached item metadata is authenticated and encrypted with a password-derived key and is used only after a successful unlock for the same account. Preferences and favorite IDs use a separate installation key. The cache excludes passwords, TOTP seeds, full card numbers, full URIs, notes, custom values and Send data.
- Clipboard writes are concealed, transient and local to this Mac. They expire after 30 seconds by default if unchanged. Paste requires Accessibility permission for the local service and a focused field supporting selected-text insertion. If the original app is no longer active or insertion is unavailable, the value is copied temporarily and a message explains the fallback. No simulated keystrokes or permission prompts are used.
- Switchblade controls row layout and keyboard shortcuts. It flattens section headings, uses system symbols, and provides no inline search dropdown, date picker or file picker to this plugin. Use ⌘K for filters, absolute paths or `~/` for files, and ISO 8601 for custom dates. Text areas support multiple lines with Shift+Return. Forms and views have a 32 KiB transport budget. Long previews can be abbreviated; copy retrieves the full field. The CLI may require Premium for file Sends. File preview and download are separate accesses. The receiver honors the CLI's trusted-domain checks; interactive email verification is unsupported. Re-enter a protected Send's password to edit it, or remove protection explicitly.
- Saving and destructive actions use an acknowledgment before dispatch. Dismissing the view before the acknowledgment cancels dispatch. Once Bitwarden has accepted a write, closing the launcher cannot undo it. Verify the vault before retrying an interrupted operation.

## Local service

`local.simon.switchblade.bitwarden` is a per-user launchd job activated at `127.0.0.1:54783`. The WASM guest is restricted to that HTTP destination. Payloads use ChaCha20-Poly1305, one-time challenges and request-bound responses. The private pairing file is `~/.local/share/switchblade/plugin-bitwarden.secrets` (0600). Processes able to read this account's private files are inside the trust boundary. Switchblade's Reset Plugin Data also removes the pairing file; reprovision and restart the service after a reset.

## Build and verification

The following steps require the separate development source tree. Use Swift, Python 3.9+, rustup stable with `wasm32-unknown-unknown` and the Rust documentation component. Run `zsh build.sh /absolute/path/to/output` and `python3 release.py /absolute/path/to/output /absolute/path/to/releases`. The build checks both executable signatures and validates `pack/` with `switchblade ext validate`. Packaging produces a ZIP with third-party notices, a self-contained `install.sh` embedding that ZIP, and separate SHA-256 files for both artifacts. Only the installer generates a pairing key.

For isolated tests, use a separate directory and a Python environment with `wasmtime` and `cbor2`:

```sh
zsh build.sh /absolute/path/to/fixture fixture
python3 tests/installer.py /absolute/path/to/fixture
```

The test starts a temporary loopback HTTPS server, pipes the fixture installer through `curl` to `sh`, checks installation, updates, rollback and removal, and runs `test_plugin.py`. The test service uses port 54784, its own pairing file, a synthetic CLI and a named pasteboard. Browser opening and Accessibility insertion are simulated in this build. Production accounts and the general pasteboard are excluded from the test suite.
