# homebrew-metanet

Homebrew tap for the MetaNet Client (BSV Desktop).

## Install

```sh
brew tap bsv-blockchain/metanet
brew install --cask metanet-client
```

Or install directly without adding the tap:

```sh
brew install --cask bsv-blockchain/metanet/metanet-client
```

## What's in here

| Cask | Description |
|------|-------------|
| `metanet-client` | MetaNet Client — BSV blockchain desktop wallet and identity client |

## Updating

The cask uses `livecheck` pointed at the GitHub releases page, so `brew livecheck` will detect new versions automatically.

To upgrade:

```sh
brew upgrade --cask metanet-client
```

## Source

The application source is at [bsv-blockchain/bsv-desktop](https://github.com/bsv-blockchain/bsv-desktop).
