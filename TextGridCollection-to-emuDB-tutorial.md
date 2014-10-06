***

**!!! WARNING !!!** _this tutorial currently doesn't work and is still under construction! Proceed only if you know what you are doing... :-) _

***

## Introduction

This tutorial guides you through the steps necessary in creating a fully functional emuDB from preexisting Praat-TextGrid and audio files. For this guide you will need all the audio and TextGrid files contained in the demo legacy emu database [ae](https://github.com/IPS-LMU/emuR/tree/master/inst/extdata/legacy_emu/DBs/ae). These files can be found in the respective subfolders [labels](https://github.com/IPS-LMU/emuR/tree/master/inst/extdata/legacy_emu/DBs/ae/labels) and [signals](https://github.com/IPS-LMU/emuR/tree/master/inst/extdata/legacy_emu/DBs/ae/signals) of the DB.

## Prerequisites

Make sure you have [wrassp](https://github.com/IPS-LMU/wrassp/#installation) and [emuR](https://github.com/IPS-LMU/emuR/#installation) installed.

## Data format prerequisites

To be able to match the according `.TextGrid` to the `.wav` files emuR has to rely on base name equality. This means that the audio and TextGrid files that belong together have to have the same base name (e.g. **msajc003**.wav and **msajc003**.TextGrid). Furthermore every TextGrid file has to contain the same amount of tiers, with the same tier names and the same tier types. This is necessary for the level naming conventions of the emuDB that is created from them. 

***

**!!! WARNING !!!** _emuR currently does not check if every TextGrid file has the identical properties mentioned above (nr of tiers + tier names/types)! Please make sure this is the case otherwise it will lead to invalid and faulty databases._

***

## Converting the TextGridCollection to the new emuDB format
```R
# load emuR
library('emuR')
# convert TextGridCollection and save new DB to desktop
convert.TextGridCollection.to.emuDB("/path/to/legacy/ae/", "myNewAe", "~/Desktop/")
```

## Load newly created emuDB and calculate formants of _n_ occurrences

***

**!!! WARNING !!!** _due to a bug in the current package you are not able to 
query databases with an empty link list which emuDBs converted from 
TextGrids always have. This will hopefully be fixed shortly..._

***

```R
# load new emuDB
myNewAe.emu = load.emuDB("~/Desktop/myNewAe/") 

# query emuDB for all phonetic=s segments
seglist = query(myNewAe.emu, "phonetic=n", resultType = "emusegs")

# get trackdata object with DFT spectra (these are calculated on the fly using the wrassp function 'forest')
sib.tr = get.trackdata(miniae.emu, seglist, ssffTrackName="fm", onTheFlyFunctionName='forest')

# TODO plot F1/F2 averages
```