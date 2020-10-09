Welcome to the Substrate-SupplyChain wiki!

The Substrate-SupplyChain is a blockchain based supplychain built with Substrate.
Main goal is to have a supply chain for tracking and traicing unique assets.

The backend blockchain node, based on Substrate will run smart contract based token management.

## How to run the project

First run the blockchain node in backend repo.

Deploy token smart contract in `Substrate-SupplyChain/smartcontracts/token` using Polkadot js apps.

You can build smart contract using `cargo +nightly contract build && cargo +nightly contract generate-metadata` command.

Once contract build is finished, you can find erc721.wasm and metadata.json under `Substrate-SupplyChain/smartcontracts/token/target` path.

<img src="https://res.cloudinary.com/soapbravowork/image/upload/v1602240104/Wiv%20wiki2/1_contract_built_files_v3eln3.png" alt="Contract files">

Put address of deployed smart contract to configuration files of `Substrate-SupplyChain-UI` in `Substrate-SupplyChain-UI/src/config`.

<img src="https://res.cloudinary.com/soapbravowork/image/upload/v1602240104/Wiv%20wiki2/2_config_files_h9z7ea.png" alt="Config files">

Run UI project with `yarn start` command.

Once the project is running, you can update user profile, generate token, update token, edit supply chain nodes.

<img src="https://res.cloudinary.com/soapbravowork/image/upload/v1602202710/Wiv%20Wiki/2_Main_UI_oequvq.png" alt="Main UI">


## M1
This project is located in two GitHub repos, one for the [UI(frontend)](https://github.com/wivtech/Substrate-SupplyChain-UI/tree/M1) and one [backend(substrate)](https://github.com/wivtech/Substrate-SupplyChain/tree/M1)

For an overview of the milestone 1 and a demo visit this [webpage](https://wivtech.github.io/Substrate-SupplyChain/)

## Backend
Please visit [here](https://github.com/wivtech/Substrate-SupplyChain/wiki/Supply-chain-backend) for detailed information.

## UI
Please visit [here](https://github.com/wivtech/Substrate-SupplyChain/wiki/Supply-chain-UI) for detailed information.