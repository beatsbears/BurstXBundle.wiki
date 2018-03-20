# Plotter

## Overview
The Plotting software used in the Burst XBundle is a fork of the popular [mjminer](https://github.com/r-majere/mjminer) plotting/mining software. This fork is provided by [k06a](https://github.com/k06a/mjminer) and has been altered to produce optimized PoC1 format plots. In the future this plotter may be swapped out for a different plotter, or further optimized for macOS plotting.
 
![Plotter](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/plotter_default.png)

## Getting Started
Upon opening the Plotter tab, XBundle will check to see whether the plotter has already been installed. If it has not, it will pull the latest mjminer code and compile the plotter for you. You should expect to see "Idle" as the plotter status when you first open the page.

## Start Plotting
### Selecting Plot File Location
Click the **File** button near the top right corner to select a plot location on your system. You should see a graphic representation of your file path next to the button once you've selected a directory. The Plotter will also find the available space on the drive you've picked and set the **Plot Size** field to that value.

### Wallet ID
If you have not already set the Numeric Wallet ID in the **Settings** tab, you will need to enter the ID in the **Wallet ID** field in the **Plotting** tab. This should be a 20 digit number. ex. _12953097211892854730_

### Starting Nonce
If you have not written any plots before, you can leave this as 0. If you already have existing plots you'll want to make this value larger than your previous plots so they are not overlapping. 

ex.

**Plot file 1** = _12953097211892854730_0_4096_4096_

**Plot file 2** = _12953097211892854730_4097_4096_4096_

You can learn more about the intricacies of plotting [here](https://burstwiki.org/wiki/Technical_information_to_create_plot_files)

### Mem Usage
This value will become your stagger size. For user convenience this can be defined in GB. This could should be lower than your total system memory, which is what this field will default to. I recommend doing 50% or less of your system memory so all of your memory is not tied up plotting. ex. Mac has 8GB of RAM, I recommend setting this to 1, 2, or 4 GB.

### Plot Size
This will become the number of nonces you will create in the plot file. This can be defined in GB of capacity. Once you've picked a location where you would like to plot this field should default to be the remaining space on that drive in GB. I'd recommend setting it slightly lower than this because this plotter tends to do some file size re-adjustment and plotting can fail if the desired file size is larger than the available space. 

### Thread Count
This will be the number of CPU cores you'd like to dedicate to plotting. More cores means quicker plotting, but it will limit your ability to use your computer for other tasks while plotting. This field will default the the total number of cores on your computer. I recommend setting it to half of this or lower if you'd like to use your computer throughout the plotting processes which can be quite lengthy.

### CPU Mode
This will allow you to select the CPU mode that the plotter should use when plotting. Not all options will be available for all computers. In terms of speed, AVX2 will be the faster, SSE4 second fastest, and the default mode will be fairly sluggish. If your only option is the _Original_ mode, I'd suggest looking at finding a different computer to plot with as it will likely take quite some time. 

### Start the Plotter
Finally all you need to do is click the **Start Plotting** button and confirm that the settings you entered are correct. 

![Plotter Ready](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/plotter_configured.png)
![Plotter Confirm](https://raw.githubusercontent.com/beatsbears/BurstXBundle/master/Documentation/Images/plotter_confirm.png)

## Plotting Tips
1. It's best to do a sample, 1GB or so plot to ensure everything is working correctly prior to starting to plot a large drive. 

## FAQs
1. Why does it say "initializing" for so long when I start plotting? What's going on?
   - In this case "initializing" is used for anything that is required before the actual writing of plots commences. This can include starting the plotting software and resizing the empty file prior to writing, which can take quite a long time on some systems. The plotter will also not report it's progress until the first update which can occur several minutes after plotting actually commences. You can check the log files or do a small 1GB practice plot prior to plotting to ensure the plotter is working correctly. 
2. Can I do GPU plotting or plot multiple drives at once?
   - Yes, you can! But not with this software ;). I recommend asking around the [Burst Mining](https://www.reddit.com/r/burstcoinmining/) subreddit to get additional information about more advanced plotting schemes. 

## Plotting Troubleshooting
* Log files are written to `/Users/<username>/Library/Caches/BurstXBundle/burstxbundle.log`. They can also easily be accessed under the `Help` menu, which should have a `Burst XBundle Logs` option. If you need to open an issue or are having trouble, please provide these logs.
* Plot specific log files can be found in `/Users/<username>/Library/Application Support/BurstXBundle/xxxxxxxxx.xxxxx.log`. Each of these logs will correspond to a single plotting attempt. ex. _1521085056.09623.log_