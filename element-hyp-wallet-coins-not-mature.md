![Element HYP coin maturity guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Coins Not Mature: Why Staking Has Not Started

What the mature coin message means and when your coins can stake.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


When the staking icon says "Not minting because you don't have mature coins.", the coins are too new to stake. Element HYP coins need 8.8 days in the wallet before they can stake for the first time. The same message shows how many hours remain until the next coins mature. Wait for the message to clear.

<!-- ARTICLE-BODY-BEGIN -->

## What the mature coin message tells you

Hover over the staking icon in the bottom bar. The message "Not minting because you don't have mature coins." names one cause and shows a countdown in hours. A wallet can hold a large balance and still show this message when all its coins arrived within the last 8.8 days. The wallet is working as designed.

## The 8.8 day maturity rule

Each coin must sit in your wallet for 8.8 days before it can stake. Coins that arrived in a recent transaction start from zero, even when the rest of the balance is already mature. The wallet menu and staking display come from the official desktop app; install the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> for the latest build.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md">Element HYP coin age explained</a> shows how age grows and when it stops.

## Check maturity in the wallet

Open Debug in the menu and type `getstakingstatus`. The `mintablecoins` line is false while your coins are immature, and true when coins are ready to stake. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md">read getstakingstatus in Element HYP</a> covers the remaining lines.

If staking still does not start after maturity, use the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md">fix Element HYP wallet not staking</a> to check locking, connections and sync.

## New coins after a stake or deposit

A coin that has just staked starts counting its age again. A new deposit starts from zero too. That is why a wallet can go quiet for more than a week after a stake or a new deposit without anything being wrong. Wait for the new coins to mature before you judge the wallet.

## FAQ

### Why do coins need to mature before they stake?

Maturity gives the network a fixed waiting period before new coins join the stake competition. Until that period ends, the coins cannot stake or create a block.

### Does moving coins inside my wallet reset their age?

Yes. Coins that arrive in a new transaction start with zero age, even when the sender is your own wallet. Keep mature coins in one place while you wait for them to stake.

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

- [Element HYP coin age explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md)
- [read getstakingstatus in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md)
- [fix Element HYP wallet not staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
