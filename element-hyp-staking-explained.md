![Element HYP proof of stake guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Proof of Stake Explained

How mature coins, weight and chance create blocks on the Element HYP network.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Element HYP is a proof-of-stake network with X11 blocks about every 90 seconds. A wallet that holds mature HYP, unlocked for staking and connected to peers competes for the next block. The wallet with the winning weight creates the block and receives the reward. Rewards are random and never guaranteed.

<!-- ARTICLE-BODY-BEGIN -->

## What proof of stake means in Element HYP

In proof of stake, the right to create a block comes from coins held in the wallet rather than from computing power. Coins stay in your wallet the whole time; the wallet uses their age and weight to compete. The keys stay in your local wallet.dat file. Install the official desktop wallet from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> to take part.

## From maturity to a block in six steps

First, hold coins in the desktop wallet. Second, let them mature for 8.8 days. Third, keep the wallet unlocked for staking. Fourth, stay synced with peers. Fifth, keep the wallet online. Sixth, wait for a block; the network finds one about every 90 seconds, while your wallet may wait much longer. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md">Element HYP coin age explained</a> covers the maturity timeline in detail.

## The five conditions for a staking wallet

A staking wallet needs connections, a finished sync, a staking-enabled wallet, mature coins and time online. When one condition is missing, the staking icon names the cause. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md">fix Element HYP wallet not staking</a> works through all five in order.

## Rewards and the network limits

The README gives a maximum stake reward of 1,000 HYP per block and a maximum of 960,000 HYP per day across the network. Those are upper limits, not a forecast for your wallet. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md">why Element HYP staking rewards are random</a> explains chance, weight and quiet periods.

## How proof of stake differs from proof of work

Proof of work spends electricity to win blocks; proof of stake uses the coins already in the wallet. The comparison of <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-vs-pow.md">proof of stake vs proof of work</a> covers the differences in hardware, energy use and the role of the X11 algorithm.

## FAQ

### Does my wallet need to stay online to stake?

Yes. Staking needs the wallet open, synced and connected. A closed wallet cannot stake, and your keys and coins stay safe while the wallet is closed.

### Can a wallet stake with zero connections?

No. A wallet with zero connections cannot stake. Check your internet connection and firewall, then let the wallet reconnect.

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
- [Element HYP proof of stake vs proof of work](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-vs-pow.md)
- [fix Element HYP wallet not staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
