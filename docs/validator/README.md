---
title: Validator
---

# Validator

Validators run from the [RedTeam Subnet validator repository](https://github.com/RedTeamSubnet/validator). Its README has the installation steps, configuration examples and deployment scripts. This section explains what a validator does and what it needs.

!!! warning "Still on the old setup?"
    Validator support moved to the [validator repository](https://github.com/RedTeamSubnet/validator); the old setup in this repository is no longer supported, and a validator left on it stops working and loses VTRUST. Stop your current validator and follow the [installation steps](https://github.com/RedTeamSubnet/validator/blob/main/README.md) in the new repository.

---

## What is a Validator?

Validators are essential participants in the RedTeam Subnet that:

- **Evaluate miners** - Send challenges to miners and assess their responses
- **Assign scores** - Rate miner performance based on quality metrics
- **Maintain consensus** - Work with other validators to ensure network integrity
- **Earn rewards** - Receive TAO emissions proportional to stake and performance

## Prerequisites

Before you begin, ensure you have:

- A registered Bittensor wallet with sufficient TAO staked
- Validator wallet registered on the RedTeam subnet (see the [btcli instructions](../manuals/bittensor/wallet/README.md))
- A system meeting the [minimum requirements](#minimum-system-requirements)
- Basic knowledge of Docker or PM2 process management

---

## Minimum System Requirements

!!! warning "System Requirements"
    Below are the minimum system requirements for running a validator node:

    - **Server Type**: Bare Metal Server
    - **CPU**: 8-Core CPU
    - **RAM**: 32 GB
    - **Storage**: 512 GB
    - **OS**: Ubuntu 22.04 LTS or later
