# Plotter

## Overview
The Plotting software used in the Burst XBundle is a fork of the popular [mjminer](https://github.com/r-majere/mjminer) plotting/mining software. This fork is provided by [k06a](https://github.com/k06a/mjminer) and has been altered to produce optimized PoC1 format plots. In the future this plotter may be swapped out for a different plotter, or further optimized for macOS plotting. 

## Getting Started

## Start Plotting

## Plotting Tips
1. It's best to do a sample, 1GB or so plot to ensure everything is working correctly prior to starting to plot a large drive. 

## FAQs
1. Why does it say "initializing" for so long when I start plotting? What's going on?
   - In this case "initializing" is used for anything that is required before the actual writing of plots commences. This can include starting the plotting software and resizing the empty file prior to writing, which can take quite a long time on some systems. The plotter will also not report it's progress until the first update which can occur several minutes after plotting actually commences. You can check the log files or do a small 1GB practice plot prior to plotting to ensure the plotter is working correctly. 
2. Can I do GPU plotting or plot multiple drives at once?
   - Yes, you can! But not with this software ;). I recommend asking around the [Burst Mining](https://www.reddit.com/r/burstcoinmining/) subreddit to get additional information about more advanced plotting schemes. 

## Plotting Troubleshooting
Log files are written to `/Users/<username>/Library/Caches/BurstXBundle/burstxbundle.log`. They can also easily be accessed under the `Help` menu, which should have a `Burst XBundle Logs` option. If you need to open an issue or are having trouble, please provide these logs.