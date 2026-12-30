![Element HYP not staking guide](assets/element-hyp-wallet-guide-article-banner.png)

# Why Is My Element HYP Wallet Not Staking?

Work through the five usual causes in the order the wallet reports them.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


A wallet that is not staking usually fails one simple check: the wallet is locked, staking is disabled, coins are too new, the wallet is offline, or it has not synced or has no peers. The wallet names the cause in a message when you hover over the staking icon. Fix that cause, then check again.

<!-- ARTICLE-BODY-BEGIN -->

## What a wallet needs before it stakes

Staking needs a synced wallet with at least one peer, unlocked for staking, holding mature coins, and running for long enough. Start from the official release page with the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP desktop release</a> and read the staking icon message first. The remaining sections fix each condition in turn.

## Unlock the wallet for staking

"Not minting because wallet is locked." means the encrypted wallet is closed for staking. Open the menu and choose Unlock Wallet For PoS..., then enter your passphrase. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md">unlock an Element HYP wallet for staking</a> shows the full steps and the confirmation message.

## Turn staking back on when it is disabled

"Not minting because staking is disabled." means staking has been switched off in this wallet. Open the wallet settings and enable staking again. After you change the setting, look at the staking icon again; it should change to "Minting." once the other checks pass.

## Let new coins mature

Coins need 8.8 days in the wallet before they can stake. The wallet message "Not minting because you don't have mature coins." also shows how many hours remain until the next coins mature. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coins-not-mature.md">handle Element HYP coins that are not mature</a> explains which coins count and when.

## Read getstakingstatus with the wallet

Open Debug in the menu and type `getstakingstatus` to see every check at once as true or false lines: haveconnections, blockchainsynced, walletunlocked, mintablecoins, enoughcoins and staking status. Any false line is a cause. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md">read getstakingstatus in Element HYP</a> explains each line.

## Split large blocks with Coin Control

Large blocks can take longer to stake than smaller ones. Use Coin Control in the wallet to split coins into blocks. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-split-coins.md">split coins for staking in Element HYP</a> covers the tool.

For background on timing and rewards, read the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md">Element HYP proof of stake explained</a>.

## FAQ

### Why does my wallet say Not minting because wallet is offline?

The wallet has no connections to the network. Check your internet connection and firewall, then let the wallet reconnect. The wallet cannot stake while it has zero peers.

### Can I pay someone to fix my staking?

No. Nobody needs remote access or a fee to fix staking. The documentation is free, and no legitimate step asks you to send wallet.dat, a passphrase or private keys to anyone.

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

- [unlock an Element HYP wallet for staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md)
- [handle Element HYP coins that are not mature](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coins-not-mature.md)
- [read getstakingstatus in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md)
- [split coins for staking in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-split-coins.md)
- [Element HYP proof of stake explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
