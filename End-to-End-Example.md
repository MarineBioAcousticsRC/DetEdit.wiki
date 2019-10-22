In addition to the DetEdit examples in [[Getting Started]], the following is an additional example showing a complete end-to-end application of _DetEdit_, from audio file to time series plots of detections.

The following steps will guide you through an example of acoustic data with a beaked whale encounter, and how to detect beaked whale echolocation clicks applying a generic energy detector, create files required for the _DetEdit_ interface, annotate the data and create summary plots.

Download the **EndToEnd_Example_Test_Set** folder from [Test datasets](https://drive.google.com/drive/u/1/folders/0B1N3RJM5Uw4ha25lVEhLRF9FMUk) Drive folder, and learn how to download and set up _DetEdit_ repository in the [quick setup section](https://github.com/MarineBioAcousticsRC/DetEdit/wiki/Requirements-and-Setup).

## Content

1. <a href="#mkLtsa">**`mkLtsa`**: Create LTSA file from a collection of acoustic recordings</a>
1. <a href="#TPWS">Create TPWS files</a>
   1. <a href="#Edetect">**`Edetect`**: Apply generic energy detector to detect signals from acoustic recordings</a>
   1. <a href="#make_TPWS">**`make_TPWS`**: Provide detection times to create TPWS file</a>
1. <a href="#mkLTSAsessions">**`mkLTSAsessions`**: Create LTSA sessions files</a>
1. <a href="#detEdit">**`detEdit`**: Launch DetEdit interface to annotate detections</a>
1. <a href="#modDet">**`modDet`**: Clean up of TPWS files</a>
1. <a href="#summaryParams">**`summaryParams`**: Create summary plots of annotated data</a>

<a name='mkLtsa'/>

## 1. `mkLtsa`: Create LTSA file from a collection of acoustic recordings

An example audio file ( `DCPP01C_DL67_130205_054500.x.wav`) is provided in **EndToEnd_Example_Test_Set** folder. Use the Command Window in MATLAB to create the `.ltsa` file of the example audio file as follows:
```
> mkLtsa
```

and specify the audio file type: use `1` for WAV files or `2` for XWAV files.

![filetype](https://user-images.githubusercontent.com/29802707/67331190-4afe4c80-f4d2-11e9-94ea-d40f2d7157a8.PNG).

It will prompt you to specify a folder containing a collection of audio files, in this case, select the **EndToEnd_Example_Test_Set** folder. 

After, set up the LTSA parameters:
* **Time Average**: length of time for each spectral average
* **Frequency Bin Size** for LTSA

![LTSAparams](https://user-images.githubusercontent.com/29802707/67333733-eb09a500-f4d5-11e9-9cd0-a341548ed495.PNG)

Since these parameters are data sample rate dependent, setup with caution:bangbang:. The default parameters for broad-band data sampled at 200 kHz are usually 5s averages and 200 Hz frequency bins. For other sample rates, such as 48 kHz or 96 kHz, 5s averages and 48 Hz frequency bins are recommended.

Then, select the folder to save the `.ltsa` file. It is recommended to choose the same folder as the audio files so that the LTSA can provide a link and index to these fine-scale data files. The amount of time required to create the LTSA is over several hours for multiple audio files.  

While running, the user will be presented with progress information in the Command Window as follows:
```
1 data files for LTSA
Total number of raw files: 30
LTSA version 4
Number of samples for fft: 1000
XWAV to LTSA Compression Factor: 1000
 
Opened File: 
G:\EndToEnd_Example_Test_Set\LTSAout.ltsa
Completed Processing audio file 1
Time to calculate 450 spectra is 119.0585
```

<a name='TPWS'/>

## 2. Create TPWS files

<a name='Edetect'/>

### i. `Edetect`: Apply generic energy detector to detect signals from acoustic recordings

<a name='make_TPWS'/>

### ii. `make_TPWS`: Provide detection times to create TPWS file

<a name='mkLTSAsessions'/>

## 3. `mkLTSAsessions`: Create LTSA sessions files

<a name='detEdit'/>

## 4. `detEdit`: Launch DetEdit interface to annotate detections

<a name='modDet'/>

## 5. `modDet`: Clean up of TPWS files

<a name='summaryParams'/>

## 6. `summaryParams`: Create summary plots of annotated data

:construction: Under construction! 