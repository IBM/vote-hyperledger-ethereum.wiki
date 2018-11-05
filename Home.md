# Short Name

Voting DApp using Hyperledger and Ethereum

# Short Description

A decentralized app combining Ethereum's Web3 and Solidity smart contracts and Hyperledger's hosting Fabric and Chaincode EVM

# Offering Type

Blockchain

# Introduction

This pattern contains a decentralized application that invokes methods on a Solidity smart contract that is running in Hyperledger Fabric. It includes a fabric proxy server that translates Web3 calls to and from a running Hyperledger Fabric and Chaincode EVM combined framework that enables the deployment of these smart contracts.

# Author

By [Hovig Ohannessian](https://github.com/hovig)

# Code

* https://github.com/IBM/vote-hyperleder-ethereum

# Overview

This decentralized voting application is a simple application that uses Hyperledger Fabric Network and Chaincode EVM to compile Web3 and Solidity smart contracts deployments. 

Developers being more familiar with Ethereum tools and coding aspects, now they can think Ethereum and apply it on Hyperledger infrastructure. 

After completing this tutorial, you learn about the merged use of both Blockchain's frameworks: Hyperledger (permissioned) and Ethereum (permissionless). 


# Flow

![Architecture](https://raw.githubusercontent.com/IBM/vote-hyperleder-ethereum/master/img/steps.png)

The decentralized voting app in this pattern is built with Ethereum standards, meaning that it uses gas to pay transaction fees. While the Hyperledger Fabric and its network only host this decentralized app and make it easy to deploy and process Solidity smart contracts. The replacement for Ethereum's gas in the Hyperledger Fabric in general is a digital token created with chaincode.

Clone the repo and start owning the project, but make sure before you start with anything, to have all the pre-requisite tools needed with their necessary versions. 

Now, the following steps are brief introduction to the process of the installations - for more details go the [README](https://github.com/IBM/vote-hyperleder-ethereum/blob/master/README.md). Take a look on the code and see what's next:

1. _STEP 1_ - Install Hyperledger Fabric binaries, docker images, clone necessary repos for this project and start the Fabric Network  

2. _STEP 2_ - Building and starting Fab3 Proxy on port 5000

3. _STEP 3_ - Installing Web3, Solidity and needed dependencies to run the decentralized application. DApp will be listening on port 3000

Happy Blockchaining!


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
   1.3. Build, start Fab3 proxy and make it available on port 5000<br>
2. Fabric Network<br>
   2.1. This is the replacement for Ethereum JSON RPC<br>
   2.2. Deals in different methods between: channel, peer and EVM <br>
3. Voting DApp<br>
   3.1. Node.js based, written in Javascript <br>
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


