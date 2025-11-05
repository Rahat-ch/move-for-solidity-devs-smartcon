# Move for Solidity Developers Workshop

Workshop code for SmartCon - introducing Move language concepts to Solidity developers through a stablecoin example.

## Workshop Materials

Slides and workshop resources are available at:
https://smartcon.rahatcodes.com/

Recording may be available in the future at the same link.

## Prerequisites

- Movement CLI installed
- Basic understanding of Solidity

## Installation

### Install Movement CLI

Follow the installation guide at:
https://docs.movementnetwork.xyz/devs/movementcli#testnet

### Setup

1. Initialize your Movement configuration:
```bash
movement init
```
Select `testnet` when prompted.

2. Update the `stablecoin` address in `Move.toml`:

After running `movement init`, find your address(account) in `.movement/config.yaml` and add it to the `[addresses]` section in `Move.toml`:

```toml
[addresses]
stablecoin = "0xYOUR_ADDRESS_FROM_CONFIG"
```

## Build and Deploy

### Compile the code

```bash
movement move compile
```

### Publish to testnet

```bash
movement move publish
```

## Project Structure

- `sources/` - Move smart contract source code
- `tests/` - Test files
- `Move.toml` - Package configuration

## Workshop Goals

Learn Move fundamentals by comparing concepts from Solidity:
- Resource-oriented programming vs contract-oriented
- Move's ownership model
- Account abstraction differences
- Type safety and generics
