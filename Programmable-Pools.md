
## Introduction

Mintlayer blockchain is based on UTXO system to stay compatible with Bitcoin and Lightning Network. Programmable Pool is an peripheral module to add smart contract support on top of Mintlayer UTXO system. While Tokens, NFTs and Oracles are first class (native) entities in Mintlayer, the purpose of Programmable Pool is to reduce the pollution of the network using the benefits of Account system as well as automation produced by smart contracts. Therefore Programmable Pool respects UTXO state of main chain on the one hand and will not consume resources of network on the other hand. Programmable Pool can execute general purpose programs, however they preferably should be used at cases where they bring real advantages over to UTXO sysem. Example of these use-cases are pay out Dividends and collecting Tax, where there are a lot of transactions containing small amount of money. Programmable Pool uses Account system to translate UTXO transactions to simple operation of updating a single state. Calls to contracts can alter the storage of the contract, call other contracts or spend back the storage of the contract to UTXO system.

## Language

Programmable Pool is and interface between UTXO system and Pallet Contract where executes WebAssembly smart contracts. These can potentially be written in any Turing-Complete programming language that compiles to web assembly. However, using a language that specifically targets this module will make things a lot easier. One such language is [ink!](https://github.com/paritytech/ink) which is an eDSL that enables writing WebAssembly based smart contracts in the Rust programming language.

## User

Programmable Pool is not a new blockchain layer, it is a module with which users ask validators to processes their UTXO transactions differently. While the users always can make normal UTXO transactions with inputs and outputs, someone may decide to send her owned UTXO to a specific contract, instead of a usual public key address. She mentions the contract address and some parameters for running that contract correctly, including gas fee. The remaining process will be transparent from UTXO system until the contract create an output for spending a value to a UTXO public key address, where a transaction appears on UTXO system. User will be notified about contract specific events.

## Validator

Programmable pool is an optional, temporary, local extension to pure UTXO validation process, where whole state transitions in accounts, and consensus on result of contracts execution will remain in the memory of validator without any trace on blockchain. Programmable Pool keeps the track of contract to contact calls and manages the outputs of contracts. Using this mechanism, validation of special transactions is reduced to just a simple query. The validators will be incentivized with gas for executing the smart contract that is similar to Susbstrate weight system.

## Fee

Contract calls are charged a gas fee to limit the amount of computational resources a transaction can use. When forming a contract transaction, a gas limit is specified. As the contract executes, gas is incrementally used up depending on the complexity of the computation. If the gas limit is reached before the contract execution completes, the transaction fails, contract storage is reverted, and the gas fee is not returned to the user. If the contract execution completes with remaining gas, it is returned to the user at the end of the transaction.
The module determines the gas price, which is a conversion between the Substrate weight system and a single unit of gas. Thus, to execute a transaction, a user must have a free balance of at least gas price * gas limit which can be spent.

## Transaction

The most fundamental aspect of Programmable Pools (PP) is safe interaction with UTXO system. Since PP has not allowed to create or burn tokens, the UTXO system provides PP with funds and gas then expects receiving transactions in UTXO format equal to the original funds eventually. So as to achieve the token conservation criteria, there are three additional output destination types in UTXO transaction : Create PP, Fund PP and Call PP. When a validator detects one of these three requests in the output of a UTXO transaction, starts processing it immediately. All of them are spendable trnasactions to prevent UTXO set becomes too large.
Deploying a contract in PP takes two steps: First store the Wasm contract on the blockchain, second instantiate a new account, with new storage, associated with that Wasm contract. 
PP converts the contract output to UTXO transaction by adding a reference of contract output to the list of UTXO transaction inputs. This is a replacement of unlocking signatures for contract outputs. 

## Future

Programmble Pool is under active research and development. Current design still pollutes the network, it may be replaced by a totally new concept.

- Support for various programming languages
- Separate blockchain layer and consensus mechanism
- Support for formal validation or non-Turing-Complete contracts

