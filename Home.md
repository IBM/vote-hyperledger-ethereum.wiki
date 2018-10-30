# Short Name

Voting DApp using Hyperleder and Ethereum

# Short Description

A decentralized app combining Ethereum's Web3 and Solidity smart contracts and Hyperledger's hosting Fabric and Chaincode EVM

# Offering Type

Blockchain

# Introduction

There are different ways to design asset tracking devices and connect it to the cloud. In this code pattern, the effort done is to set Lora to Lora communication and it is the cheapest and most efficient way to track your assets and connect sensors to it.

One or more node will connect to the gateway to send the incoming data from the sensors and the GPS module to the Watson IoT Platform, and finally to the dashboard.

# Author

By [Hovig Ohannessian](https://github.com/hovig)

# Code

* https://github.com/IBM/vote-hyperleder-ethereum

# Demo

* 

# Video

* 

# Overview

Developers being more familiar with Ethereum tools and coding aspects, now they can think Ethereum and apply it on Hyperledger infrastructure. 

This decentralized voting application uses Hyperledger Fabric Network and Chaincode EVM to compile Web3 and Solidity smart contracts deployments. 


# Flow

![Architecture](https://raw.githubusercontent.com/IBM/vote-hyperleder-ethereum/master/img/steps.png)

1. STEP 1 - Install Hyperledger Fabric binaries, docker images, clone necessary repos for this project and start the Fabric Network  
2. STEP 2 - Building and starting Fab Proxy on port 5000
3. STEP 3 - Installing Web3, Solidity and needed dependencies to run the decentralized application. DApp will be listening on port 3000

# Included components

* [Hyperledger Fabric v1.3](https://github.com/hyperledger/fabric-samples)
* [Hyperledger Fabric Chaincode EVM](https://github.com/hyperledger/fabric-chaincode-evm)
* [Solidity](https://solidity.readthedocs.io/en/v0.4.25/index.html)
* [Web3](https://web3js.readthedocs.io/en/1.0/)
* [Ethereum JSON RPC API](https://github.com/ethereum/wiki/wiki/JSON-RPC)


# Featured technologies

* [Blockchain]
* [Ethereum]
* [Hyperledger Fabric]
* [Hyperledger Chaincode EVM]

# Blog

Experience Ethereum into the world of permissioned platform of Hyperledger Fabric. This interaction is done through Hyperledger Chaincode EVM hosting Fabric Network to be compatible in compiling Ethereum smart contracts.

Let's consider the followings:
1. Hyperledger Chaincode EVM<br>
   1.1. Uses the Fabric Go SDK to plug and interact with the Fabric Network<br>
   1.2. Chaincode written in Go and made compatible for Ethereum smart contracts deployments and compilations<br>
   1.3. Build, start Fab Proxy and make it available on port 5000<br>
2. Fabric Network<br>
   2.1. This the replacement for Ethereum JSON RPC<br>
   2.2. Deals in different methods between: channel, peer and EVM <br>
3. Voting DApp<br>
   3.1. Node.js based. Written in Javascript <br>
   3.2. Uses Web3 library to process smart contracts' deployments<br>
   3.3. Uses Solidity as a language to write the smart contracts<br>
   3.4. Placeholder of all interactions<br>

What you will learn:<br>
        .	Setup/install a decentralized app with: Fabric, Chaincode EVM and Ethereum<br>
	.	Writing, deploying and compiling Solidity smart contracts<br>
	.	Vote and display the polls on a simple web page

# Links
Related links: 

* [Hyperledger Fabric v1.3](https://github.com/hyperledger/fabric-samples)
* [Hyperledger Fabric Chaincode EVM](https://github.com/hyperledger/fabric-chaincode-evm)
* [Solidity](https://solidity.readthedocs.io/en/v0.4.25/index.html)
* [Web3](https://web3js.readthedocs.io/en/1.0/)
* [Ethereum JSON RPC API](https://github.com/ethereum/wiki/wiki/JSON-RPC)
* [Medium](https://medium.com/@levanoni613/voting-dapp-with-hyperledger-and-ethereum-7c17e85e63b9)


