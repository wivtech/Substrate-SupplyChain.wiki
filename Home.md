Welcome to the Substrate-SupplyChain wiki!

The Substrate-SupplyChain is a blockchain based supplychain built with Substrate.
Main goal is to have a supply chain for tracking and traicing unique assets.

The backend blockchain node, based on Substrate will run smart contract based token management.

## M1

* Backend/contract - substrate node which is compatible with smart contracts, token smart contract which contains the token logic of token(asset) and roles.
* UI - profile editor, supply chain editor, token editor to mint and manager, roles  manager etc.
* Docker - project provides Docker setup to run the node.
* Wiki - Step-by-step guide how to get started.

### Repos: 
* [M1 backend(substrate)](https://github.com/wivtech/Substrate-SupplyChain/tree/M1)
* [M1 UI(frontend)](https://github.com/wivtech/Substrate-SupplyChain-UI/tree/M1)
 
## How to run the project

First run the blockchain node in backend repo. [Backend setup step-by-step](https://github.com/wivtech/Substrate-SupplyChain/wiki/Supply-chain-backend)

Deploy token smart contract in `Substrate-SupplyChain/smartcontracts/token` using Polkadot js apps.

You can build smart contract using `cargo +nightly contract build && cargo +nightly contract generate-metadata` command.

Once contract build is finished, you can find erc721.wasm and metadata.json under `Substrate-SupplyChain/smartcontracts/token/target` path.

<img src="https://res.cloudinary.com/soapbravowork/image/upload/v1602240104/Wiv%20wiki2/1_contract_built_files_v3eln3.png" alt="Contract files">

Put address of deployed smart contract to configuration files of `Substrate-SupplyChain-UI` in `Substrate-SupplyChain-UI/src/config`.

<img src="https://res.cloudinary.com/soapbravowork/image/upload/v1602240104/Wiv%20wiki2/2_config_files_h9z7ea.png" alt="Config files">

Run UI project with `yarn start` command.

Once the project is running, you can update user profile, generate token, update token, edit supply chain nodes.

<img src="https://res.cloudinary.com/soapbravowork/image/upload/v1602202710/Wiv%20Wiki/2_Main_UI_oequvq.png" alt="Main UI">

Continue the UI setup with the [UI step-by-step guide](https://github.com/wivtech/Substrate-SupplyChain/wiki/Supply-chain-UI)
