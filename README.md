![Bitwarden for Switchblade — search field and the first logins, with GitHub selected](previews/cover.png)

# Bitwarden Vault for Switchblade

An independent macOS extension to search logins, copy one-time codes, generate passwords and share files with Bitwarden Send.

Type `bw` in Switchblade. Press <kbd>Return</kbd> to open a login, <kbd>⌘ K</kbd> for actions or <kbd>⌘ R</kbd> to sync.

## Install

Requires macOS 15+ on Apple Silicon, [Switchblade](https://anoma.ly/switchblade/) in Applications and the Homebrew packages `bitwarden-cli` and `node`.

**[1.0.0 preview](https://github.com/mocki-toki/switchblade-bitwarden/releases/tag/v1.0.0)** · Ad-hoc signed, without Apple notarization. [Verify the download](GUIDE.md#verify-the-download).

```sh
curl -fsSL --proto '=https' https://github.com/mocki-toki/switchblade-bitwarden/releases/download/v1.0.0/install.sh | sh
```

The installer adds the extension and its local helper. [Install missing dependencies](GUIDE.md#install-or-update).

## Shortcuts

`bwotp` Authenticator · `bwgen` Generate password · `bwnew` Create login · `bwlock` Lock vault

[All 11 commands](GUIDE.md#commands) · [Privacy and security](GUIDE.md#integration-and-limits) · [Uninstall](GUIDE.md#uninstall)
