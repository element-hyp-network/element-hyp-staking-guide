![Element HYP proof of stake vs proof of work](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Proof of Stake vs Proof of Work

How the two consensus models create blocks and use computer resources.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Proof of work and proof of stake both decide who creates the next block, but they use different resources. Proof-of-work miners spend electricity and hardware to solve a puzzle. Element HYP uses proof of stake: wallets with mature coins compete by weight, and the winner creates a block. The X11 algorithm shapes how the network hashes block data.

<!-- ARTICLE-BODY-BEGIN -->

## How proof-of-work chains secure blocks

In proof of work, computers race to find a number that meets a target set by the network. The first miner to find it publishes the block and earns the reward. Miners compete with hash power, and the work uses electricity and specialised hardware. A block is valid when the network accepts the proof.

## How Element HYP secures blocks with stake

Element HYP networks create blocks every 90 seconds through proof of stake. A wallet with mature coins, unlocked for staking and connected to peers competes for the next block. The chance depends on weight compared with the network weight. No mining hardware is needed; a desktop computer that stays on and connected is enough. Start from the desktop wallet in the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> and open its status panels.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md">Element HYP proof of stake explained</a> covers the full block process from maturity to reward.

## Energy use and hardware

Proof of work uses hash power, which means electricity and often dedicated machines. Proof of stake uses coins already held in a wallet, so staking runs on an ordinary desktop computer. The Element HYP README describes the project as a long-term energy-efficient proof-of-stake currency. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md">why Element HYP staking rewards are random</a> explains how block rewards work under proof of stake.

## Where X11 fits

Element HYP uses the X11 algorithm for block hashing. X11 is a chain of eleven hash functions, and the README lists it with a 90-second block time, a 1 MB block size, an 8.8 to 30 day stake maturity and a maximum stake reward of 1,000 HYP per block. Coin age and maturity decide when coins can enter the staking race, as the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md">Element HYP coin age explained</a> shows.

## FAQ

### What is X11 proof of stake?

X11 is the hashing algorithm Element HYP uses for its blocks. Proof of stake is the rule that decides which wallet creates a block, based on the weight of its mature coins rather than on computing power.

### Does proof of stake need mining hardware?

No. Element HYP staking runs in the desktop wallet on Windows, macOS and Linux. You need mature coins, a synced and connected wallet, and the wallet unlocked for staking.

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
- [why Element HYP staking rewards are random](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md)
- [Element HYP coin age explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
