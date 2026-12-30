![Element HYP coin age guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Coin Age Explained

How age starts, grows to 30 days and resets when coins stake.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Coin age is a property of your coins, not of the wallet. It starts at zero when coins arrive, grows while they sit untouched, reaches its maximum value at 30 days, and resets when the coins stake. Coins can stake from day 8.8 onward. Age is one of the inputs to your stake weight.

<!-- ARTICLE-BODY-BEGIN -->

## How coin age starts and grows

Every coin that arrives in your wallet starts its age at zero. Age then counts up with time while the coins stay in the wallet. The wallet shows your weight and the network weight in the "Minting." status message, and the amount grows as the coins age. Start from the official release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">install the current Element HYP release</a> before you read the staking display.

## The 8.8 day start line and the 30 day cap

Coins cannot stake until they reach a minimum maturity of 8.8 days. Age keeps counting after day 8.8 and stops at day 30, so leaving coins untouched for longer than 30 days adds nothing more. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coins-not-mature.md">handle Element HYP coins that are not mature</a> covers the first wait.

## Why a stake resets coin age

Coins that have just staked start counting their age again from zero. A newly received deposit also starts from zero, even when it comes from your own wallet. This is why a wallet can go quiet for more than a week after a stake or a deposit. Nothing is wrong; the new coins are maturing.

## How coin age becomes stake weight

Age feeds your stake weight. More weight means a larger share of the chance to find the next block, and the wallet compares your weight with the network weight. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-stake-weight.md">what stake weight means in Element HYP</a> shows where those numbers appear.

## Coin age inside the proof-of-stake process

Age is only one condition. The wallet also needs to be synced, connected, unlocked for staking and online. Read the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md">Element HYP proof of stake explained</a> to see all the steps from maturity to a block. The timing of rewards stays random at every age.

## Coin age and reward timing

Rewards are random and not guaranteed, even when your coins are mature and your weight is high. The wallet shows an estimated time to the next stake, marked as estimated. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md">why Element HYP staking rewards are random</a> explains the limits and the chance involved.

## FAQ

### How long is coin age counted?

Age counts from the day the coins arrive, starts to matter for staking at 8.8 days and stops growing at 30 days. It resets when the coins stake.

### Does leaving the wallet open increase coin age?

Coin age counts while the coins sit in the wallet. The wallet must be open, synced and online to stake when the coins are ready, but time alone does not guarantee a reward.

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

- [handle Element HYP coins that are not mature](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coins-not-mature.md)
- [what stake weight means in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-stake-weight.md)
- [Element HYP proof of stake explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md)
- [why Element HYP staking rewards are random](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
