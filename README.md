![NewYorkCoin Ledger App](assets/newyorkcoin-desktop-wallet-download-app-banner.png)

# NewYorkCoin Ledger App: Hardware Wallet Support for NYC

Install notes, supported devices and safety checks for the official NewYorkCoin (NYC) Ledger app. The downloads below are the companion NewYorkCoin desktop app.

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


## What this repository does

This repository is the official Ledger hardware wallet app resource for NewYorkCoin (NYC). It covers the app that runs on a Ledger device, together with install notes, the supported device list and the safety checks for storing NYC keys on a hardware wallet.

Hardware wallets keep the private keys inside the device and sign transactions only after you confirm them on the device screen. That makes the device a good fit for long-term NYC storage: the keys never sit in a file on a connected computer. The NewYorkCoin Ledger app brings the NewYorkCoin chain parameters to that flow, including the legacy `R` address prefix, the bech32 `nyc` prefix and the `newyorkcoin:` payment URI scheme used by the desktop wallet.

The companion NewYorkCoin Core Wallet, the desktop full-node wallet for Windows, macOS and Linux, handles balances, sync and ordinary sends. Pairing the hardware wallet with that client gives a setup where the desktop screen prepares the transaction and the device screen approves it.

## Who uses it

Long-term holders use the Ledger app to keep NYC keys offline on a device they control. They check the receive address on the device screen before sharing it, confirm the amount and fee on the device before approving a send, and keep the recovery phrase on paper in a safe place.

Readers who are new to NewYorkCoin start with the desktop wallet and the safety guides, then move to hardware storage once the amount justifies it. The wallet guides cover setup, backups and sending from the desktop wallet. The safety guides cover verification, offline storage and the requests to refuse. This repository focuses on the device side of that setup.

## Setup

1. Read this repository's install notes and the supported device list for the app.
2. Set up the Ledger device with its recovery phrase written on paper and kept offline. The phrase is shown once during device setup; write it by hand and never type it into a website, a chat or a form.
3. Install the NewYorkCoin app on the device from your Ledger software and open it.
4. Download the companion NewYorkCoin Core Wallet for your computer from the release page of the main repository and verify its SHA-256 value.
5. Let the wallet sync, connect the device, and confirm the first receiving address on the device screen before you share it.
6. Send a small test amount first, confirm it on chain, and only then move larger balances.

For the desktop side, follow the guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md">set up the NewYorkCoin core wallet</a> and the guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md">NewYorkCoin wallet security checks</a>. Verify the desktop download with the <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">SHA-256 verification guide</a> before you connect any device.

## Safety checks for hardware storage

- Write the device recovery phrase on paper yourself, keep it offline in a safe place, and never enter it on a website, in a chat or in a form.
- Check the receiving address on the device screen, character by character, before you share it. Legacy NewYorkCoin addresses start with `R`.
- Check the amount and the fee on the device screen before you approve a transaction.
- Keep the device firmware and the NewYorkCoin app up to date through your Ledger software.
- Treat a message that offers to "fix" or "recover" a hardware wallet as a scam. No project member will ask for your recovery phrase or device PIN.
- Use the companion wallet from the official release page only, and keep its `wallet.dat` backup as described in the guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">find and copy your wallet backup</a>.

## What the setup does not change

The NewYorkCoin chain rules stay the same whatever wallet signs the transaction. Blocks arrive about every 30 seconds under scrypt proof of work with Kimoto Gravity Well retargeting, and transactions use the `newyorkcoin:` payment URI. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md">NewYorkCoin confirmation time</a> explains confirmations and delays, and the guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md">NewYorkCoin fees</a> explains the fee field.

Merged mining and node operation belong to the companion software: the node tools `nycd` and `nyc-cli` expose the `getauxblock` RPC for AuxPoW with chain ID 1985. The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> covers that side.

## Questions about hardware storage

### Does a hardware wallet change the NewYorkCoin address format?

No. NewYorkCoin legacy addresses start with `R`, and the device shows the same address that the desktop wallet displays. Taproot-era bech32 addresses use the `nyc` prefix on the same chain.

### What happens if I lose the Ledger device?

The recovery phrase you wrote on paper restores the keys on a replacement device that supports the NewYorkCoin app. Without the phrase or the device, the keys stay inside the lost device and no one can recover the coins for you. Keep the paper phrase offline in a safe place, and never type it into a website, a chat or a form.

### Can I see my balance without the device?

A public NewYorkCoin block explorer shows the balance of any address you paste, including an address from a hardware wallet. That view is read-only: spending the coins still needs the device and your approval.

## Documentation and license

The main repository `newyorkcoin-wallet` holds the NewYorkCoin Core Wallet source code, the release files and the SHA-256 checksums, and the code is published under the MIT License. The wallet guide hub covers setup, sync, backups, restore and sending; the safety guide hub covers verification, official sources and storage risks; and the mining guide hub covers mining, pools and full-node operation.
