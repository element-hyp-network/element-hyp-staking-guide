![Element HYP staking guide](assets/element-hyp-wallet-guide-hub-banner.png)

# Element HYP Staking Guide

Start staking HYP, read the wallet status and understand coin age, weight and rewards.

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


> Eleven guides that take a quiet staking wallet to "Minting." and explain what happens next.

## What this guide set covers

This repository holds 11 guides about staking in the Element HYP desktop wallet, formerly HyperStake. Proof of stake decides who creates the next block by the weight of mature coins in each wallet. A wallet competes only when it is unlocked for staking, connected to peers, synced with the chain, online and holding coins older than 8.8 days. When one of those is missing, the staking icon at the bottom of the window says so. These guides decode every message, the `getstakingstatus` console lines, coin age, stake weight, coin splitting, orphaned stakes and the reward limits. They also explain the protocol itself and how proof of stake differs from proof of work. Each guide is short, uses the real wallet terms and points to the next check.

## Guides by task

### Why the wallet is not staking

- [Fix Element HYP wallet not staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md) checks connections, sync, locking, staking and coin maturity in order.
- [Unlock an Element HYP wallet for staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md) covers Unlock Wallet For PoS... and the "Proof of Stake has started." message.
- [Handle Element HYP coins that are not mature](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coins-not-mature.md) explains the 8.8 day wait and how to read immature blocks.
- [Read getstakingstatus in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-getstakingstatus.md) maps each true and false line to the action that fixes it.

### Coin age, weight and block chances

- [Element HYP coin age explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md) shows how age starts at zero, grows to 30 days and resets after a block.
- [Element HYP stake weight explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-stake-weight.md) explains why some coins have more chance than others.
- [Split coins in Element HYP Wallet](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-split-coins.md) covers Coin Control and how smaller blocks change staking chances.
- [Why Element HYP stakes are orphaned](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-orphaned-stakes.md) explains rejected blocks and what the wallet shows afterwards.

### Rewards and the protocol

- [Why Element HYP staking rewards are random](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md) explains the 1,000 HYP block limit and why a wallet can wait days.
- [Element HYP proof of stake explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-staking-explained.md) walks through maturity, weight and the block race step by step.
- [Proof of stake vs proof of work](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-vs-pow.md) compares the two models and describes the X11 algorithm.

## Common problems and quick fixes

The staking icon says "Not minting because wallet is locked." Choose Unlock Wallet For PoS... in the menu and enter the passphrase; the guide to [unlock an Element HYP wallet for staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md) has the steps.

The staking icon says the wallet is offline or syncing. Hover over the connections icon and the sync icon at the bottom of the window. [Fix Element HYP wallet no connections](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md) and [finish the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md) cover both states.

The wallet says "Not minting because you don't have mature coins." Coins need 8.8 days in the wallet, so new transactions start from zero. The guide to [Element HYP coin age explained](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coin-age.md) shows when your coins are ready.

## Questions people ask

### Does staking work when the wallet is closed?

No. The wallet must be open, online, synced and connected to peers to take part in a block. Closing the wallet keeps your coins safe, but staking pauses.

### How long does a wallet wait for a reward?

There is no fixed time. Blocks arrive about every 90 seconds across the network, and the chance that your wallet wins one depends on its stake weight. A wallet can run for days or weeks without a block.

### Why does the wallet need to be unlocked for staking only?

Unlock Wallet For PoS... lets an encrypted wallet stake without unlocking it for sending coins. That keeps your coins better protected while the wallet runs all day; the [encryption guide](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md) covers the passphrase rules.

### What does the network pay per day at most?

The README gives a maximum stake reward of 1,000 HYP per block and a network maximum of 960,000 HYP per day. Those are upper limits, not a promise for any wallet; read [why staking rewards are random](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-rewards.md).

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


## About and license

Element HYP Wallet is the official desktop wallet for Element (HYP), formerly HyperStake, for Windows, macOS and Linux. The repository README states the MIT/X11 license. Main repository: [Element-HYP](https://github.com/element-hyp-network/Element-HYP). This hub belongs to the same project account as the [Element HYP wallet guide](https://github.com/element-hyp-network/element-hyp-wallet-guide) and the [Element HYP wallet.dat guide](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide). Staking rewards are random and never guaranteed.
