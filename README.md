![Aurora Coin official GitHub profile for Aurora Wallet](assets/aurora-wallet-download-profile-banner.png)

# Aurora Coin

The official GitHub home of Aurora Wallet, the self-custody desktop wallet for Auroracoin (AUR).

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - 2026.08.1.0

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`aurora-wallet-v2026.08.1.0.exe`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`aurora-wallet-v2026.08.1.0.dmg`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`aurora-wallet-v2026.08.1.0.zip`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip) |


## What this account publishes

Aurora Coin is the GitHub account of the Auroracoin Foundation in Iceland. It publishes the desktop wallet, the guide library that supports it and the historical repositories that document how the network was built. Everything here is open source, and every download is built from the code that sits in these repositories.

The wallet itself is one application for three systems. Aurora Wallet signs transactions on your own computer, keeps the private keys in a local file protected by your password and restores everything from a 12 or 24-word BIP-39 phrase. There is no account to create, no server that holds your balance and no company that can freeze an address. The Auroracoin balance sits on the public chain; the wallet is the instrument you use to reach it.

Alongside the application, this account publishes a written library: install guides for each operating system, checksum instructions, troubleshooting for sync and balance problems, recovery for old `wallet.dat` and paper keys, and background on the network itself. The guides are written for the person who has just downloaded a file and wants the next step, not for a developer reading source.

The older repositories on this account preserve the first decade of Auroracoin development: the original C++ client, the block explorer back end and front end, the node layer that connected them and the Java library that brought scrypt support to mobile clients. They are public so that auditors, researchers and long-time holders can read the history of the network in its original code.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Install the wallet | aurora-wallet-docs | [Install on Windows](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/03-install-windows.md) |
| Set up a new wallet | aurora-wallet-docs | [First-run setup](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/02-first-run-setup.md) |
| Prove a download is genuine | aurora-wallet-docs | [Verify SHA-256 checksums](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/06-verify-sha256-checksums.md) |
| Fix a stalled sync | aurora-wallet-docs | [Wallet not syncing](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/11-wallet-not-syncing.md) |
| Recover an old balance | aurora-wallet-docs | [Import a wallet.dat](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/22-import-wallet-dat.md) |
| Back up safely | aurora-wallet-docs | [Backup best practice](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/33-backup-best-practice.md) |
| Read the wallet source | Auroracoin-Wallet-Desktop | [Wallet repository](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop) |
| Study the early code | legacy repositories | [Legacy repositories explained](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/29-legacy-repositories-explained.md) |

## Popular questions

### Which file do I download for my system?

Windows takes the `.exe`, macOS takes the `.dmg` and Linux takes the `.zip` that contains the `aurora-wallet` binary. All three come from the same release tag and share one set of SHA-256 values.

### Is the wallet custodial in any way?

No. Keys are generated on your machine, encrypted with your password and stored in the wallet file on your disk. The Foundation never receives a copy of your phrase.

### Why are there so many old repositories here?

They document how Auroracoin worked before the desktop wallet existed. The current wallet, its guides and its releases are the three repositories at the top of the list.

### Where do release notes live?

Each version has a tagged release on the wallet repository with notes, installers and checksums. The guide library repeats the checksum steps for people who want a walkthrough.

## Repositories

[Auroracoin-Wallet-Desktop](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop) holds the desktop application, its build files and every published release.

[aurora-wallet-docs](https://github.com/aurora-coin/aurora-wallet-docs) holds the guide library: installation, checksums, troubleshooting, recovery, migration and background articles.

[auroracoin-old](https://github.com/aurora-coin/auroracoin-old) holds the historical C++ core client that served the network for its first years.

[insight-api](https://github.com/aurora-coin/insight-api) holds the block explorer API that indexed the chain for the original explorer.

[insight-ui](https://github.com/aurora-coin/insight-ui) holds the web front end that displayed explorer data to the public.

[bitcore-node](https://github.com/aurora-coin/bitcore-node) holds the node service layer that connected a full node to the explorer services.

[bitcoinj-scrypt](https://github.com/aurora-coin/bitcoinj-scrypt) holds the Java library that added scrypt proof-of-work support for Auroracoin clients.

## How the repositories fit together

The wallet repository is the product. Everything a holder runs comes from there: the application source, the build files for three operating systems and the release page that carries the installers with their checksums. When a guide on this account says current release, it means the newest tag on that repository.

The guide repository is the manual. It holds thirty-eight articles, and each one opens with the same download block, so a reader who lands on a troubleshooting page starts from the current build rather than an old one. The articles link to each other in the order a reader needs them: a stalled sync leads to the peer article, the peer article leads to the chain article, and the chain article leads back to the balance page.

The reference repositories are the archive. They contain the original client, the explorer stack and the Java library that supported early mobile wallets. No release on this account installs them for everyday use, and the guides explain how a balance held in one of those formats moves into the desktop wallet.

Keeping the three groups separate is deliberate. A holder looking for a download never has to read source code, and a developer reading history never has to guess which repository is current. The wallet repository carries the installers, the guide repository explains them, and the reference repositories answer the questions that only the original code can answer.

Every repository on this account points its website field at the wallet repository, because that is the one place where a download, a checksum and a release note appear together. A guide or a reference repository is useful, and neither one is a place to get software.
