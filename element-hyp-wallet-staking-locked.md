![Element HYP locked wallet guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Locked: How to Start Staking

Unlock the encrypted wallet for staking only and check the result.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


When the staking icon says "Not minting because wallet is locked.", the wallet is encrypted and closed for staking. Open the menu, choose Unlock Wallet For PoS..., enter your passphrase and look for the message "Proof of Stake has started." The wallet then stakes without leaving sending open.

<!-- ARTICLE-BODY-BEGIN -->

## Read the locked wallet message

Hover the mouse over the staking icon in the bottom bar of the wallet window. Each message names one cause. "Not minting because wallet is locked." points only at the lock, so fix that first. The menu item and message wording come from the desktop wallet; update from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> if your menu differs.

## Unlock Wallet For PoS from the menu

Open the wallet menu and choose Unlock Wallet For PoS..., then enter your passphrase. The wallet unlocks for staking only and confirms with "Proof of Stake has started." Your sending keys stay protected. If the unlock step fails, work through the rest of the <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md">Element HYP staking checklist</a> to see what else blocks staking.

## Confirm walletunlocked with getstakingstatus

Open Debug in the menu and type `getstakingstatus`. The line `walletunlocked` should now read true. If another line reads false, that line is the next cause to fix. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md">read getstakingstatus in Element HYP</a> explains every line in the list.

## What unlocking does not allow

Unlock Wallet For PoS... lets the wallet stake without opening sends. It does not remove the passphrase or decrypt your backup file. If you want to change the passphrase or add encryption, follow the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md">encrypt your Element HYP wallet</a> before you run the wallet again.

## FAQ

### Can the wallet reset my passphrase?

No. Nobody can reset an Element HYP wallet passphrase. Keep the passphrase on paper, away from the computer, and never send the wallet file or passphrase to anyone.

### Why does the wallet need a passphrase to stake?

An encrypted wallet starts locked. Unlocking for staking gives permission to stake your coins while the wallet stays protected for sending.

<!-- ARTICLE-BODY-END -->

## How to install Element HYP

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe">element-HYP-wallet-v2.0.0.2-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d327cc9fc378d3ef8cef497423d4752b0e103c8e65d7b2c824d67aa9d2007a76`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg">element-HYP-wallet-v2.0.0.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `51e92be1e9a87597ebcc5c157a03ce4d17537d4e42d9f19720b0351429141554`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip">element-HYP-wallet-v2.0.0.2-linux.zip</a>.
2. Extract the archive.
3. Open the extracted folder and start the Element HYP Wallet program inside it.

Check the download: run the command below and compare the result with `ae59e2c8e46dc47d9952cfcd93683e1220c8c7830df65fd2bba10a0c99e72b1a`.

```bash
sha256sum element-HYP-wallet-v2.0.0.2-linux.zip
```


## Related guides

- [Element HYP staking checklist](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md)
- [read getstakingstatus in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md)
- [encrypt your Element HYP wallet](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
