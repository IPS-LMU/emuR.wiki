# WebMAUS (Multiple) DB creation tutorial

## Introduction

This tutorial guides you through the steps necessary in creating a fully functional emuDB using WebMAUS Multiple and extracting and evaluating data from that DB using the emuR package. For this guide the only thing you will need is a number of audio files. For this demonstration we will be using these two files: ([msajc003.wav](https://raw.githubusercontent.com/IPS-LMU/emuR/master/inst/extdata/emu/DBs/ae/0000_ses/msajc003_bndl/msajc003.wav), [msajc010.wav](https://raw.githubusercontent.com/IPS-LMU/emuR/master/inst/extdata/emu/DBs/ae/0000_ses/msajc010_bndl/msajc010.wav)) from the ae demo database.

## Prerequisites

Make sure you have [wrassp](https://github.com/IPS-LMU/wrassp/#installation) and [emuR](https://github.com/IPS-LMU/emuR/#installation) installed.

## Orthographic transcriptions

For WebMAUS to work we will have to generate text files containing the the orthographic transcriptions of the speech recorded in `msajc003.wav`, `msajc010.wav`. If you listen to these files you will hear the sentence "Amongst her friends she was considered beautiful." spoken in `msajc003.wav` and the sentence `It is futile to offer any further resistance.` spoken in `msajc010.wav`. Place these orthographic transcriptions into two separate files:

A file called `msajc003.txt` (Note: the base names of file has to be the same as the audio file) containing:

```
Amongst her friends she was considered beautiful.
```

And a further file called `msajc010.txt` containing:

```
It is futile to offer any further resistance.
```

## Creating a legacy emuDB using WebMAUS

Navigate to [this URL](http://clarin.phonetik.uni-muenchen.de/BASWebServices/#/services/WebMAUSMultiple) then:

1. drag & drop the files (`msajc003.wav`, `msajc010.wav`, `msajc003.txt`, `msajc010.txt`) onto the drag & drop area
2. change the language option to `Australian Engl. (aus)`
3. change the output format option to `EMU`
4. change the Outipa option to `true`
5. click the Run Corpus button to process the files

(see corresponding numbers in image below)

After WebMAUS is finished download and extract the ZIP-File

![WebMAUSMulitpleOpts.png not found](http://www.phonetik.uni-muenchen.de/~raphael/GitHubWikiPics/WebMAUSMulitpleOpts.png)

## 
