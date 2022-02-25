# Blockchain Starter

The `blockchain-starter` allows you to quickly create a private blockchain with 10 addresses and run a local network.

# How To

There are two steps to getting everything up and running:

## 1. Set up the blockchain

`blockchain-starter` sets up a private blockchain by creating a genesis block and generating 10 addresses.

The [genesis](https://github.com/DOkwufulueze/blockchain-starter/blob/master/lib/genesis) script is responsible for creating the genesis block and generating addresses (10 of them) that can be used within the blockchain. To execute the [genesis](https://github.com/DOkwufulueze/blockchain-starter/blob/master/lib/genesis) script, run:

```shell
yarn genesis
```

After running the `yarn genesis` command above, a `builds/` directory would be created within the `blockchain-starter`'s root directory with the following artefacts generated

- accounts
- db containing chain data, key store, etc
- the `genesis.json` file specifying the genesis block

## 2. Start the network

To start the network which has been initialised in [step 1](#1-set-up-the-blockchain), just run the [start-network](https://github.com/DOkwufulueze/blockchain-starter/blob/master/lib/start-network) script. You could do this using yarn too:

```shell
yarn start
```

**Please send bug issues you may encounter to [Issues](https://github.com/DOkwufulueze/blockchain-starter/issues)**

## Copyleft

![Copyleft](https://github.com/DOkwufulueze/blockchain-starter/blob/master/images/copyleft.png?raw=true) 2020 Daniel Okwufulueze

## Licence

This Blockchain Starter is distributed under the [GNU GPL-3.0](https://github.com/DOkwufulueze/blockchain-starter/blob/master/LICENCE.md) licence.
