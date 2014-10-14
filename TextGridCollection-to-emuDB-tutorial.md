## Introduction

This tutorial guides you through the steps necessary in creating a fully functional emuDB from preexisting Praat-TextGrid and audio files. For this guide you will need all the audio and TextGrid files contained in the demo legacy emu database [ae](https://github.com/IPS-LMU/emuR/tree/master/inst/extdata/legacy_emu/DBs/ae). These files can be found in the respective subfolders [labels](https://github.com/IPS-LMU/emuR/tree/master/inst/extdata/legacy_emu/DBs/ae/labels) and [signals](https://github.com/IPS-LMU/emuR/tree/master/inst/extdata/legacy_emu/DBs/ae/signals) of the DB.

## Prerequisites

Make sure you have [wrassp](https://github.com/IPS-LMU/wrassp/#installation) and [emuR](https://github.com/IPS-LMU/emuR/#installation) installed.

## Data format prerequisites

To be able to match the according `.TextGrid` to the `.wav` files emuR has to rely on base name equality. This means that the audio and TextGrid files that belong together have to have the same base name (e.g. **msajc003**.wav and **msajc003**.TextGrid). Furthermore every TextGrid file has to contain the same amount of tiers, with the same tier names and the same tier types. This is necessary for the level naming conventions of the emuDB that is created from them. 


## Converting the TextGridCollection to the new emuDB format
***

**!!! WARNING !!!** _Due to our current implementation stagey this next step is slow for large TextGrid Collections. We hope to improve this performance issue in upcoming releases._

***

```R
# load emuR
library('emuR')
# convert TextGridCollection and save new DB to desktop
convert.TextGridCollection.to.emuDB("/path/to/legacy/ae/", "myNewAe", "~/Desktop/")
```

## Load newly created emuDB and calculate formants of _n_ occurrences

```R
# load new emuDB
myNewAe.emu = load.emuDB("~/Desktop/myNewAe/") 

# query emuDB for all phonetic=s segments
seglist = query(myNewAe.emu, "phonetic=n", resultType = "emusegs")

# get trackdata object with DFT spectra (these are calculated on the fly using the wrassp function 'forest')
sib.tr = get.trackdata(miniae.emu, seglist, ssffTrackName="fm", onTheFlyFunctionName='forest')

# TODO plot F1/F2 averages
```