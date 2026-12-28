# Still Wallet extension

[Still Wallet](https://stillwallet.net/) as a browser extension for Chrome, Brave, Edge and other Chromium browsers. Same wallet and same look as the site, opened from your toolbar.

Every file of the wallet is inside the extension, so no code gets loaded from a website when you open it. Balances, prices and swaps still go through the stillwallet.net server like on the site. No sign up, no tracking.

It is the same wallet as the site, so it comes with Ledger, Trezor and BitBox02 hardware wallets, a test run of each transaction before you sign on Ethereum and other EVM networks, a recovery phrase encrypted with Argon2id and AES-256-GCM, Tor mode, swaps and WalletConnect. Builds are reproducible (see [Check the zip](#check-the-zip)) and the code is open source under MIT.

Website: [stillwallet.net](https://stillwallet.net/)

## Install

1. Download `still-wallet-extension-<version>.zip` from the [latest release](https://github.com/vewler/Still-Wallet-Extension/releases/latest).
2. Unzip it and keep the folder somewhere it can stay. The browser loads the wallet from that folder.
3. Open `chrome://extensions` (Brave: `brave://extensions`, Edge: `edge://extensions`).
4. Turn on **Developer mode**.
5. Click **Load unpacked** and pick the unzipped folder.
6. Pin Still Wallet from the puzzle icon in the toolbar.

Click the icon to open the wallet. The arrows button at the top opens it in a full tab.

## Update

A new version comes out every time the wallet on stillwallet.net changes, so both stay the same. Download the new zip, replace the files in your folder with the new ones and press the reload button on Still Wallet in the extensions page. Your wallet stays.

## Good to know

- The extension keeps its own wallet. A wallet from stillwallet.net doesn't show up here by itself, import it with your recovery phrase.
- Removing the extension deletes the wallet stored in it. Have your recovery phrase written down first.
- It asks for one permission: talking to stillwallet.net.

## Check the zip

The zip is built from the [Still Wallet source](https://github.com/vewler/Still-Wallet) with `npm ci` and `npm run build:extension`. Each release lists its `SOURCE_DATE_EPOCH` and SHA-256. The sound files aren't in the public source because their license doesn't allow it, so you only get the exact same zip if you add them in `src/sounds` and build the same version with that `SOURCE_DATE_EPOCH` set.

## Contact

Bugs and ideas: DM @vewler on Discord or open an issue here.

## License

MIT
