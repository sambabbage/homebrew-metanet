# homebrew-bsv-desktop

Homebrew tap for BSV Desktop, the cross-platform desktop wallet for the BSV blockchain.

## Install

```sh
brew tap bsv-blockchain/bsv-desktop
brew install --cask bsv-desktop
```

Or install directly without adding the tap:

```sh
brew install --cask bsv-blockchain/bsv-desktop/bsv-desktop
```

## What's in here

| Cask | Description |
|------|-------------|
| `bsv-desktop` | BSV Desktop — cross-platform desktop wallet for the BSV blockchain |

## Updating

The cask uses `livecheck` pointed at the GitHub releases page, so `brew livecheck` will detect new versions automatically.

To upgrade:

```sh
brew upgrade --cask bsv-desktop
```

## Source

The application source is at [bsv-blockchain/bsv-desktop](https://github.com/bsv-blockchain/bsv-desktop).
