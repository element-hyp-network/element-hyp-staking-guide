![Element HYP stake weight guide](assets/element-hyp-wallet-guide-article-banner.png)

# What Is Stake Weight in Element HYP?

The number that compares your mature coins with the whole network.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Stake weight is how much your mature coins count in the stake competition right now. The wallet shows your weight and the network weight in the "Minting." message. Your share of the network weight shapes your chance to find a block; it is not a promise of a reward. Weight depends on coin age and the size of your staking blocks.

<!-- ARTICLE-BODY-BEGIN -->

## Stake weight compared with network weight

When the staking icon reads "Minting.", hover over it to see your weight and the network weight. Your weight is the part of the network total that your mature coins add. A higher share means a higher chance to find the next block, but every block is still a race with chance. Start from the official desktop build in the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> to read these values.

## How coin age and block size feed weight

Coins gain weight as their age grows up to 30 days. The size of each block of coins also matters: a large group of coins counts differently from the same total split into smaller blocks. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md">Element HYP coin age explained</a> covers the 8.8 day start line, the 30 day cap and the resets.

## Read weight in the wallet status line

The "Minting." message shows weight, network weight and an estimated time to the next stake. The estimated time is the wallet's own guide and can pass without a block. For a full list of checks, the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md">read getstakingstatus in Element HYP</a> shows where weight-related lines appear.

## Why weight changes after a stake

A stake resets the age of the coins that won, so your weight drops and then grows again as those coins mature. A new deposit also adds fresh coins with zero age. Your weight therefore changes over time even when your balance stays the same. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md">why Element HYP staking rewards are random</a> explains why timing follows chance.

## Use Coin Control to change your blocks

Coin Control lets you choose which coins to send and how to split them into blocks. Splitting changes how your coins count for weight and lets the new blocks start their age. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-split-coins.md">split coins for staking in Element HYP</a> walks through the tool.

## FAQ

### What is staking weight in the wallet?

It is the same idea as stake weight: the value the wallet calculates for your mature coins and compares with the network weight. You see it in the "Minting." status message.

### Does more weight guarantee a reward?

No. Weight raises your chance to find a block. Rewards remain random and can be zero for a long time.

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
- [why Element HYP staking rewards are random](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md)
- [read getstakingstatus in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md)
- [split coins for staking in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-split-coins.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
