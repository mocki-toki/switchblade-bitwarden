![Bitwarden for Switchblade — search field and the first logins, with GitHub selected](previews/cover.png)

# Bitwarden Vault for Switchblade

Use Bitwarden passwords, Send, and one-time codes right in Switchblade.

Type `bw` in Switchblade. Press <kbd>Enter</kbd> to open a login, <kbd>⌘ K</kbd> for actions or <kbd>⌘ R</kbd> to sync. Use <kbd>Ctrl</kbd> on Linux and Windows.

## Install

**[1.1.0 preview](https://github.com/mocki-toki/switchblade-bitwarden/releases/tag/v1.1.0)** · Requires [Switchblade](https://anoma.ly/switchblade/), Node.js 22+ and the official Bitwarden CLI. [Check requirements and verify the download](GUIDE.md#install-or-update).

**macOS 15+ (Apple Silicon) and Linux x64** · The macOS helper is ad-hoc signed and has no Apple notarization.

```sh
curl -fsSL --proto '=https' https://github.com/mocki-toki/switchblade-bitwarden/releases/download/v1.1.0/install.sh | sh
```

**Windows 11 x64 (experimental)** · Unsigned and untested on Windows. Run in Command Prompt:

```bat
curl.exe -fsSL --proto "=https" https://github.com/mocki-toki/switchblade-bitwarden/releases/download/v1.1.0/install.cjs | node -
```

Each installer adds the extension and its local helper. Use a test account during the preview.

## Shortcuts

`bwotp` Authenticator · `bwgen` Generate password · `bwnew` Create login · `bwlock` Lock vault

[All 11 commands](GUIDE.md#commands) · [Privacy and security](GUIDE.md#integration-and-limits) · [Uninstall](GUIDE.md#uninstall)
