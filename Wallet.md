# BRS Wallet

## Overview
The wallet included in this bundle is the latest version of the Official Burst wallet from the [PoC-Consortium](https://github.com/PoC-Consortium/burstcoin) at the time Burst XBundle is first run. You can see what version this in on the Wallet tab of the Burst XBundle.

## Installing
Upon startup, Burst XBundle will check to see whether the dependencies required to run the BRS wallet are installed on the target system. If the dependencies are not detected, when you click the **Install** button on the Wallet tab, it will first warn you that it needs to install these dependencies. In order to do so you will be required to enter your account password several times in order to grant Burst XBundle permission to run the installers for these dependencies.

Once all dependencies have been satisfied, the latest version of the BRS wallet will be downloaded, installed, and configured. 

### Required Dependencies
* MariaDB
* Java8 JDK

## Starting the Wallet
When Burst XBundle is started, it will first do a check to ensure the wallet is installed and all dependencies are met. If it detects an issue it will attempt to resolve it by having you reinstall.

Assuming there are no issues and the wallet has been previously installed, Burst XBundle will launch the underlying BRS Wallet software, which will start the local wallet. Once this step has completed, you will be able to click the **Go To Wallet** button on the wallet tab to open the BRS wallet in your default browser. 

## Stopping the Wallet
If you decide you do not want to keep your local wallet running all the time, you can click the **Stop** button in the wallet tab. This will interrupt and stop all process associated with running the local wallet.

**Note:** If you do not see the **Stop** button on the wallet tab, this likely means that the wallet either is not running or is not installed. See the additional sections here to install or start. 

## Technical Details

## Wallet Troubleshooting
Log files are written to `/Users/<username>/Library/Caches/burstxbundle.log`