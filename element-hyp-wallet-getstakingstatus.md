![Element HYP getstakingstatus guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Read getstakingstatus in Element HYP

One command lists every staking check as a true or false line.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Open Debug in the wallet menu, type `getstakingstatus` and press Enter. The wallet returns true or false lines: haveconnections, blockchainsynced, walletunlocked, mintablecoins, enoughcoins and staking status. Any line that reads false names a cause of the problem. Fix that line, then run the command again.

<!-- ARTICLE-BODY-BEGIN -->

## Open the Debug console in the wallet

Debug sits in the desktop wallet menu. Install the official build from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> and open Debug, then type `getstakingstatus` at the prompt. The command is read-only; it changes nothing in your wallet. Run it again after every fix to see the line turn true.

## What each true and false line means

| Line | True when |
| --- | --- |
| haveconnections | The wallet has at least one peer. |
| blockchainsynced | The wallet has caught up with the chain. |
| walletunlocked | The wallet is unlocked for staking. |
| mintablecoins | At least some coins are mature. |
| enoughcoins | Spendable coins exceed the reserve balance. |
| staking status | Staking is active. |

## Fix the first false line

If `haveconnections` is false, fix the connection first; the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md">fix Element HYP wallet not staking</a> lists all five usual causes.

If `walletunlocked` is false, unlock with the steps in the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md">unlock an Element HYP wallet for staking</a>.

If `mintablecoins` is false, wait for the coins as the guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coins-not-mature.md">handle Element HYP coins that are not mature</a> explains.

## Check enoughcoins and the reserve balance

`enoughcoins` is false when the coins available to stake are not more than the reserve balance, an amount the wallet can hold back from staking. If you never set a reserve, this line is not your problem. Open the wallet settings to review the reserve amount. The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-stake-weight.md">what stake weight means in Element HYP</a> explains the weight lines shown in the status bar.

## Run it again after a change

After you change a setting, unlock the wallet or wait for coins to mature, run `getstakingstatus` again. When every line reads true, hover over the staking icon; it should show "Minting." with your weight and the network weight.

## FAQ

### Does getstakingstatus show my estimated time to a stake?

It shows the checks as true or false lines. The "Minting." message shows weight and an estimated time to the next stake, and the wallet marks that time as estimated.

### Does the command change my wallet?

No. `getstakingstatus` only reports the current state. It does not send coins, unlock the wallet or change settings.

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

- [fix Element HYP wallet not staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-not-staking.md)
- [unlock an Element HYP wallet for staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md)
- [handle Element HYP coins that are not mature](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-coins-not-mature.md)
- [what stake weight means in Element HYP](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-stake-weight.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
