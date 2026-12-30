![Element HYP staking rewards guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Staking Rewards: Why They Are Random

Chance, weight, coin age and the protocol reward limits in one place.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Staking rewards in Element HYP are random. Your wallet competes with every other staking wallet for the next block, and a larger weight raises your chance without promising a result. Rewards are not interest, not a salary and not guaranteed. The project README gives two protocol ceilings: 1,000 HYP per block and 960,000 HYP per day across the whole network.

<!-- ARTICLE-BODY-BEGIN -->

## How the network chooses a block

About every 90 seconds the network finds a block. Connected wallets with mature coins and weight compete for it. The wallet with the winning weight creates the block and receives the reward. The process is written in the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md">Element HYP proof of stake explained</a>, and it has chance at every step.

## The reward limits in the protocol

The README in the repository, also shipped with the desktop app from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a>, gives a maximum stake reward of 1,000 HYP per block and a maximum of 960,000 HYP in stake rewards per day across the whole network. The two figures agree: a block every 90 seconds is 960 blocks a day. Both are upper limits for the network, not a forecast for your wallet. No APR or fixed return is promised.

## Why your wallet can go quiet

Coins that have just staked restart their age and need 8.8 days to mature again. A new deposit also starts at zero age. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md">Element HYP coin age explained</a> shows how age grows to the 30 day cap. A quiet week after a stake or a deposit is normal.

## Weight changes and chance

Your weight depends on mature coins and block size, and the network weight changes as other wallets come and go. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-stake-weight.md">what stake weight means in Element HYP</a> explains the numbers in the "Minting." message. A higher weight means a better chance, not a guaranteed block.

## Rewards lost to orphaned stakes

When your wallet finds a block that the network does not keep, the reward does not count. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-orphaned-stakes.md">Element HYP orphaned stakes</a> lists the clock, connection and restart checks that reduce the risk. Rewards stay random even after every check passes.

## FAQ

### Is staking like interest on a savings account?

No. Staking is not a savings account and not interest. Block rewards are random, can be zero for a long time, and the coin can lose value.

### Why does the estimated time to the next stake keep changing?

The estimate uses current weight and network weight. Both change as coins age and other wallets join or leave, so the wallet marks the figure as a rough guide.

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

- [Element HYP proof of stake explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md)
- [Element HYP coin age explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md)
- [what stake weight means in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-stake-weight.md)
- [Element HYP orphaned stakes](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-orphaned-stakes.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
