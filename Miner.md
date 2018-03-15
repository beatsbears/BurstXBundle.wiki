# Miner

***

## Overview
The Burst XBundle includes a pre-compiled version of the creepMiner software from [CreepSky](https://github.com/Creepsky/creepMiner) for use on MacOS. CreepMiner is a well known, cross-platform miner for Burst. The Burst XBundle only acts as a basic installer and launcher for the mining software, and does not allow the configurability/flexibility that may be required for larger mining operations. You can use the [creepMiner Wiki](https://github.com/Creepsky/creepMiner/wiki) to learn more about creepMiner. 

## Getting Started
Upon opening the Miner tab, XBundle will check to see if creepMiner is installed.  As long as the **Miner Status** at the top of the tab says "Ready", everything should be installed and ready to run. If you see a status other than "Ready", please refer to the **Troubleshooting** section below. 

## Start Mining
Once you have created at least one plot file and set your reward recipient (You can read more about this in the [Config section of the PoCC Pool](https://0-100-pool.burst.cryptoguru.org)), you are ready to start mining. 

### Mining Address
Assuming you are doing pool mining (recommended for anyone with under 150TB), you will set the **Mining Info** and **Submission** fields to the pool's address. For example http://0-100-pool.burst.cryptoguru.org:8124. You will then set your **Wallet** address. 

### Set Wallet
While you can set this to your local wallet using http://localhost:8125, I would recommend using an online wallet address as they tend to have better uptime and resources. For example https://wallet.burst.cryptoguru.org:8125

### Deadlines
Next you'll want to set your target deadline. This is the maximum value that the pool will accept as a submission, anything above it being rejected. The PoCC pools default to a target deadline of 31536000 or 1 year. For this miner you should set this in _Xy Xm Xd HH:MM:SS_ format. For example 1y 0m 0d 00:00:00. 

### Selecting Plots
Finally you will select your plot files. You can do this by clicking on the **files** button. This will open the macOS file explorer. You can select 1 or multiple files. On macOS you can select multiple files by holding down (⌘ + SHIFT) and clicking each file. After accepting you should see a list of your plot files appear in the text field in the lower left corner. 

### Start Plotting
After all fields have been completed, simply click the **Start Mining** button to start the creepMiner program and start mining!

## Check Progress
To check your mining progress you can click the **Go To Miner** button which will open the creepMiner web console in your default browser. Be aware that any changes made to the miner configuration are not currently saved in Burst XBundle and may be lost or overwritten if you restart the miner. 

## FAQs
1. I have already made plots using a different plotter, can I use those?
    - Sure! Just select the plots by clicking the **file** button. As long as the plots are valid, there should be no problem using them.

## Mining Troubleshooting
* Log files are written to `/Users/<username>/Library/Caches/BurstXBundle/burstxbundle.log`. They can also easily be accessed under the `Help` menu, which should have a `Burst XBundle Logs` option. If you need to open an issue or are having trouble, please provide these logs.