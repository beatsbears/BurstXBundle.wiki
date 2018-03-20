# BRS Wallet

## Overview
The wallet included in this bundle is the latest version of the Official Burst wallet from the [PoC-Consortium](https://github.com/PoC-Consortium/burstcoin) at the time Burst XBundle is first run. You can see what version this in on the Wallet tab of the Burst XBundle.

## Installing
Upon startup, Burst XBundle will check to see whether the dependencies required to run the BRS wallet are installed on the target system. If the dependencies are not detected, when you click the **Install** button on the Wallet tab, it will first warn you that it needs to install these dependencies. In order to do so you will be required to enter your account password several times in order to grant Burst XBundle permission to run the installers for these dependencies.

![Wallet Uninstalled](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/wallet_uninstalled.png)
![Wallet Install](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/wallet_install.png)

Once all dependencies have been satisfied, the latest version of the BRS wallet will be downloaded, installed, and configured. 

### Required Dependencies
* MariaDB
* Java8 JDK

## Starting the Wallet
When Burst XBundle is started, it will first do a check to ensure the wallet is installed and all dependencies are met. If it detects an issue it will attempt to resolve it by having you reinstall.

Assuming there are no issues and the wallet has been previously installed, Burst XBundle will launch the underlying BRS Wallet software, which will start the local wallet. Once this step has completed, you will be able to click the **Go To Wallet** button on the wallet tab to open the BRS wallet in your default browser. It's best to wait 10-30 seconds after you've started the wallet before trying to access the web portal, sometimes it takes a few seconds to start up.

![Wallet Offline](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/wallet_installed_offline.png)
![Wallet Running](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/wallet_running.png)

## Stopping the Wallet
If you decide you do not want to keep your local wallet running all the time, you can click the **Stop** button in the wallet tab. This will interrupt and stop all process associated with running the local wallet.

**Note:** If you do not see the **Stop** button on the wallet tab, this likely means that the wallet either is not running or is not installed. See the additional sections here to install or start. 

## FAQs
1. Why is my computer working so hard when the wallet is running?
   - You may notice when running the wallet for the first time, or after not running the wallet for a little while that there is a noticeable increase in cpu usage/fan noise/system slowness. This is due to the wallet attempting to download and process the entire blockchain. Depending on your computer this can be quite intensive and take over a day to fully sync. 
2. I just sent some Burst from an exchange to my new wallet, why don't I see them in the wallet yet?
   - If you have not fully synced your local wallet yet (see FAQ 1) any balances for your account will not be correct. Wait until the wallet has fully synced to see your correct balance. You can also check your wallet balance by using a Burst Explorer. I recommend [CryptoGuru Explorer](https://explore.burst.cryptoguru.org). Just type your address in the search field and you should be able to check your balance and transactions. 

## Technical Notes
* All wallet/API logic is external to this app. There may be integrations with the wallet API in the future, but as of now, the XBundle is just a simple dependency installer/application launcher for the BRS Wallet.
* Large installer packages (Java JDK and MariaDB) are excluded from the git repo. In order to be launched programmatically, they need to be signed. They're also over github's file size limit.
* creepMiner is pre-compiled and also excluded from this git repo. The compilation steps are somewhat complex and error prone and it's easier just to compile a stable build and include it in the zipped application than to try to download and build on user systems.
* As of now, if you have an existing install or MariaDB on your system and have changed your default password for root, the wallet setup will likely fail. I will address this in a future release.

## Wallet Troubleshooting
* Log files are written to `/Users/<username>/Library/Caches/BurstXBundle/burstxbundle.log`. They can also easily be accessed under the `Help` menu, which should have a `Burst XBundle Logs` option. If you need to open an issue or are having trouble, please provide these logs.