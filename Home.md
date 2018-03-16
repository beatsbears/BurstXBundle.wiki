# Welcome to the Burst XBundle wiki!

***

## Overview
The Burst XBundle was created to allow Apple users to install and run the [BRS Burst Wallet](https://github.com/PoC-Consortium/burstcoin) from the [PoC-Consortium](https://github.com/PoC-Consortium), create plots, and mine Burst, all by installing a single, simple application with an easy to understand graphic interface.

![Wallet Running](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/wallet_running.png)

## Included Features
* Wallet dependency installer
* Start/Stop wrapper for the [Burst wallet](https://github.com/PoC-Consortium/burstcoin)
* CPU plotting tool [mjminer fork from k06a](https://github.com/k06a/mjminer)
* Miner [creepMiner from Creepsky](https://github.com/Creepsky/creepMiner)

## System Requirements
* MacOS 10.12 or higher
* 5-10GB of free space for the Burst Blockchain
* Additional hard drive space* 

_*if you plan on plotting/mining_

### Notices
* While this application bundle includes the Official Burst wallet from the [PoC-Consortium](https://github.com/PoC-Consortium), it is not endorsed or supported by its development team.
* This wallet does **not store any wallet passwords**. It is the responsibility of the user to securely store their wallet passphrase.
* Development for this wallet is made possible by donations from the community. If the Burst XBundle was useful to you, please consider making a donation [here](https://github.com/beatsbears/BurstXBundle#donate).
* **You use this software at your own risk**

### Development Roadmap
* **Pre-Release**
    * Add unit testing
    * Improve Error handling and logging
    * Allow for use of pre-existing MariaDB installation and existing blockchain DBs
    * Cycle logs

* **Post-Release** (in no particular order)
    * Replace bootstrap shell scripts with native Swift
    * Allow for upload of blockchain DB
    * BRS wallet upgrades
    * Integrate plot integrity checker
    * Allow for plotting stop/resume
    * Add offline wallet mode
        * Just check transactions & balance for account
