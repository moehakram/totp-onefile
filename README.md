# totp-onefile

A tiny, offline 2FA code generator in a single HTML file. No libraries, no server, no install.

## Features

- TOTP codes (SHA-1, 6 digits, 30 seconds)
- Tap a code to copy it
- Load and save `otpauth://` lists as `.txt`
- Save your accounts, encrypted, inside the HTML file itself
- **Start over** button in vault files opens an empty list without touching the saved file
- Light and dark mode, mobile friendly

## Quick start

1. Open `index.html` in your browser.
2. Enter a Base32 secret and tap **Add account**.
3. Open **otpauth:// URL list**, set a password, and tap **Save encrypted HTML**.
4. Next time, open the newest `totp-onefile-vault-YYYYMMDD-HHMM.html` and unlock it.

Changed your accounts? Save again and use the newest file.

Moving a vault to a newer version of the app: unlock it, **Save .txt**, load that file into the new `index.html`, save an encrypted copy, then delete the `.txt`.

The app version and the vault’s save time are shown at the bottom of the page.

## Security

- Vaults use AES-256-GCM with a PBKDF2-SHA-256 key (600,000 iterations).
- Use a long password. It cannot be recovered.
- Exported `.txt` files are **not** encrypted.
- Never commit your vault or secret lists to Git.
- This is a personal project and has not been independently audited.

## Built with

Plain HTML, CSS, JavaScript, and the Web Crypto API, following RFC 4648, 4226, and 6238.

## License

[MIT](LICENSE) © 2026 [moehakram](https://github.com/moehakram/totp-onefile)
