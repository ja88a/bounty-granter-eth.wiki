# General

Technical foundations:

* EVM compatible on-chain contracts: **Ethereum** L1 and moreover the L2 **Optimism** & **Polygon** chains are actual targets to deploy the projects registry, factory & grant contracts.
* Using **āut** as DAO management foundation: authentication, members ID, membership & roles for permissions management
* Oracles are used for evaluating project features' completion: 
	* automated with **Tellor** for off-chain data requests
	* interactive with **UMA** Optimistic Oracle and its DVM (Data Verification Mechanism) support for managing disputes
* Project grants dashboard for executors, reviewers, the assigned committee and community in general: A web UI is deployed on **IPFS**, as well as reference documents and AV media
* **AAVE** will be integrated for yields farming of stalled treasury funds
* **ENS** addresses for the payments' recipients & reviewers, to ease actors' transparency (readability & auditability)

# Flows

## Project Grant definition & execution flows - Overview
![Project Grants Definition and Execution HL flows](https://github.com/ja88a/bounty-granter-eth/raw/main/media/bounty-granter_arch-overview_v1-Flow%20Project%20Def.png)


# Architecture

## On-chain main Contracts & integration of partner solutions

![On chain solution HL overview and partner solutions](https://github.com/ja88a/bounty-granter-eth/raw/main/media/bounty-granter_arch-overview_v1-HL%20Contracts%20and%20Partners_w.png)


# Integrated Solutions

## āut

### Āut integration overview

![Aut based DAO management](https://github.com/ja88a/bounty-granter-eth/raw/main/media/bounty-granter_arch-overview_v1-DAO-Aut%20integration.png)
