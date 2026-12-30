# Bitwarden Vault for Switchblade 1.1.0

[Overview](README.md) · [Commands](#commands) · [Keyboard and preferences](#keyboard-and-preferences) · [Build and verification](#build-and-verification)

Switchblade renders the search results, forms, action menus and detail panel. A local helper written in Blood runs the official Bitwarden CLI because the [WASM sandbox cannot launch `bw`](https://github.com/anomalyco/switchblade/issues/230). This independent project is unaffiliated with Bitwarden, Raycast and Switchblade. The [screenshots](previews/) use synthetic data.

## Install or update

Use the default [Switchblade](https://anoma.ly/switchblade/) profile and Node.js 22 or later. The helper needs the official Bitwarden CLI with its JavaScript entry point. Standalone `bw` executables are unsupported. Use a test account during the preview.

| Target | Requirements |
| --- | --- |
| macOS 15+, Apple Silicon | Switchblade in `/Applications` and the [Homebrew](https://brew.sh/) packages `node` and `bitwarden-cli` under `/opt/homebrew`. The helper is ad-hoc signed. Gatekeeper may block it because it has no Apple notarization. |
| Linux x86-64-v3 | glibc 2.38+, GTK 3, AT-SPI 2, logind, a systemd user manager and a graphical session with D-Bus. Put `switchblade` and `node` on PATH. Install `@bitwarden/cli` using npm. |
| Windows 11 x64 (x86-64-v3) | **Experimental.** The helper is unsigned and has not been run on Windows. Put `switchblade.exe` on PATH or in `%LOCALAPPDATA%\Programs\Switchblade`. Requires Node.js, npm `@bitwarden/cli`, Windows PowerShell and Task Scheduler. |

On Linux or Windows, use `npm install -g @bitwarden/cli` with a user-writable npm prefix. Run the [install command](README.md#install) as the logged-in user without administrator privileges. On macOS, if you already have Homebrew, you can install missing packages in the same step:

```sh
curl -fsSL --proto '=https' https://github.com/mocki-toki/switchblade-bitwarden/releases/download/v1.1.0/install.sh | sh -s -- --with-deps
```

Type `bw` in Switchblade to begin. To upgrade from the macOS 1.0.0 preview, finish any pending edits, run `bwlock`, then use the new install command. The installer restarts the helper and preserves the pairing key, encrypted preferences and metadata cache. Unlock again after updating.

## Verify the download

The one-line commands execute the download immediately. To inspect the installer first, download the script and its matching `.sha256` file from [the 1.1.0 release](https://github.com/mocki-toki/switchblade-bitwarden/releases/tag/v1.1.0). Run the following in the download directory:

**macOS and Linux**

```sh
# macOS
shasum -a 256 -c install.sh.sha256
# Linux
sha256sum -c install.sh.sha256
```

**Windows PowerShell**

```powershell
$expected = (Get-Content .\install.cjs.sha256 -Raw).Split(' ')[0]
if ((Get-FileHash .\install.cjs -Algorithm SHA256).Hash -ne $expected) { throw 'Checksum mismatch' }
```

The checksum detects corruption. For independent verification, compare the digest with a trusted copy from another channel. If you trust the download, run `sh install.sh --check` or `node install.cjs --check` to validate the pack and dependencies. Omit `--check` to install. Use `--licenses` to show the bundled notices. GitHub’s automatic source archives contain documentation and screenshots only.

## Uninstall

Run `bwlock` in Switchblade. If you also want to sign out of the CLI and clear the encrypted item cache and favorites, use `bwlogout` first. From the download directory, run `sh install.sh --uninstall` or `node install.cjs --uninstall`. This removes the extension, helper and startup registration. It preserves dependencies, the CLI profile, pairing and private settings. Removing the extension inside Switchblade alone leaves the helper installed.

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
- Use Ctrl in place of ⌘ for actions and refresh on Linux and Windows. In `bw`, open **Filter by Folder**, **Edit Item** or **Extension Preferences** from the action menu. The filter applies before pagination. Use the last row or the action menu to change pages. A star marks a favorite. Local favorites and their order are saved on this device. The Favorite checkbox in Edit Item changes the Bitwarden item itself.
- Select a field to copy, paste, reveal a masked value, open a website or toggle the detail panel. Reveals time out after 15 seconds. Protected items require confirmation. Leave secret fields blank in Edit Item to preserve them. Switchblade clears secret inputs on submission; re-enter any changed secrets after a validation error. The editor fetches the latest revision before saving and rejects conflicting changes. Existing SSH key material, passkeys, linked fields and unedited metadata are passed through to the CLI.
- Preferences control the primary item/code actions, quick generation, closing after copy, clipboard timeout, vault timeout, automatic sync, active-tab matching, encrypted cache, generator preview and optional server CA certificate. The default is **Show Details** for vault items and **Copy** for codes. Quick generation starts in **Copy** mode; use **Copy and Paste to Active App** to opt into automatic insertion.

## Integration and limits

- The helper uses the CLI account and its configured server. If signed out, enter the API client ID and secret and optionally a server URL and CA certificate. Unlock and reprompt replace earlier CLI sessions for this profile. The desktop app has its own lock state.
- The helper sends the master password to the CLI process through standard input. The session stays in memory. The default timeout is 15 minutes. The helper listens for screen lock and sleep notifications. After unlocking, cached item metadata for the same account can appear while sync runs in the background. A password-derived key protects cached metadata. Preferences and favorite IDs use a separate installation key. The cache excludes passwords, TOTP seeds, full card numbers, full URIs, notes, custom values and Send data.
- Clipboard entries expire after 30 seconds by default if unchanged. macOS uses the local pasteboard with concealed and transient markers. Linux uses GTK clipboard privacy hints, which some clipboard managers ignore. Windows requests exclusion from clipboard history and cloud sync. When direct insertion is unavailable, the helper temporarily copies the value and displays a notification. Insertion needs a compatible focused control and macOS Accessibility permission, Linux AT-SPI access or a native Windows Edit control.
- Switchblade controls row layout and keyboard shortcuts. It flattens section headings, uses system symbols, and provides no inline search dropdown, date picker or file picker to this plugin. Use ⌘K for filters, absolute paths or `~/` for files, and ISO 8601 for custom dates. Text areas support multiple lines with Shift+Return. Forms and views have a 32 KiB transport budget. Long previews can be abbreviated; copy retrieves the full field. The CLI may require Premium for file Sends. File preview and download are separate accesses. The receiver honors the CLI's trusted-domain checks; interactive email verification is unsupported. Re-enter a protected Send's password to edit it, or remove protection explicitly.
- Saving and destructive actions use an acknowledgment before dispatch. Dismissing the view before the acknowledgment cancels dispatch. Once Bitwarden has accepted a write, closing the launcher cannot undo it. Verify the vault before retrying an interrupted operation.

## Local service

The installer registers a per-user launchd job on macOS, a systemd user unit on Linux or a logon task on Windows. The helper listens on `127.0.0.1:54783`. The WASM guest can only send HTTP requests to this address. Payloads use ChaCha20-Poly1305, one-time challenges and request-bound responses.

The pairing file is `~/.local/share/switchblade/plugin-bitwarden.secrets`. Encrypted settings and metadata live in `~/.local/share/switchblade/bitwarden-state/`. On Windows, `~` means your user profile. Keep these files private. Processes that can read them are inside the trust boundary. Switchblade's **Reset Plugin Data** can remove the key needed to read the encrypted settings.

## Build and verification

The helper uses Blood 0.0.26 with native OS adapters. The Rust WASM guest handles events, timers and encrypted communication using Switchblade schema 2 and plugin ABI 1. The installer selects the helper for your platform and generates a pairing key locally on first install.

Switchblade 0.1.17 validated all 11 commands on macOS and Linux. Both targets passed the Wasmtime integration suite with a synthetic vault. CLI checks used Bitwarden CLI 2026.10.0.

- **macOS:** Tested the HTTPS installer, launchd, upgrades, rollback and removal in an isolated profile. Verified compatibility with encrypted preferences and cached metadata from 1.0.0.
- **Linux:** Tested installation, upgrades and removal in a container. Verified the unit with `systemd-analyze` and used a test controller to start the service. Checked GTK/X11 clipboard privacy hints and clearing on a simulated D-Bus lock signal. Startup under a real systemd user session and Wayland remain unverified.
- **Windows:** Cross-compiled the helper and tested the Node.js input bridge and mocked task configuration. Windows installation, access controls, clipboard and locking remain unverified.

Real account changes, external Send transfers, direct text insertion and physical sleep and lock events still need testing.
