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
```Matlab
>> mkLtsa
```

and specify the audio file type: press <kbd>1</kbd> for WAV files or <kbd>2</kbd> for XWAV files.

![filetype](https://user-images.githubusercontent.com/29802707/67331190-4afe4c80-f4d2-11e9-94ea-d40f2d7157a8.PNG).

It will prompt you to specify a folder containing a collection of audio files, in this case, select the **EndToEnd_Example_Test_Set** folder. 

After, set up the LTSA parameters:
* **Time Average**: length of time for each spectral average
* **Frequency Bin Size** for LTSA

![LTSAparams](https://user-images.githubusercontent.com/29802707/67333733-eb09a500-f4d5-11e9-9cd0-a341548ed495.PNG)

> Since these parameters are data sample rate dependent, setup with caution. The default parameters for broadband data sampled at 200 kHz are usually 5s averages and 200 Hz frequency bins. For other sample rates, such as 48 kHz or 96 kHz, 5s averages and 48 Hz frequency bins are recommended.

Then, select the folder to save the `.ltsa` file. It is recommended to choose the same folder as the audio files so that the LTSA can provide a link and index to these fine-scale data files. 
> The amount of time required to create the LTSA is over several hours for multiple audio files.  

While running, the user will be presented with progress information.

<details>

_<summary>Click here to visualize printed information in Command Window</summary>_

```Matlab
>> mkLtsa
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

</details>


<a name='TPWS'/>

## 2. Create TPWS files

<a name='Edetect'/>

### i. `Edetect`: Apply generic energy detector to detect signals from acoustic recordings

```Matlab
>> Edetect
```

or

```Matlab
>> Edetect('paramFile','G:\EndToEnd_Example_Test_Set\BeakedWhale_parameters_file.xlsx',...
    'tfFile','G:\EndToEnd_Example_Test_Set\682_120919_invSensit.tf',...
    'timeFile','G:\EndToEnd_Example_Test_Set\Effort_time_DCPP01C_DL67_130205_054500.xlsx',...
    'audioDir','G:\EndToEnd_Example_Test_Set',...
    'fileType',2,... 
    'channel',1)
```
<details>

_<summary>Click here to visualize printed information in Command Window</summary>_

```Matlab
> Edetect
Edetect_150806
 
Load Parameter File
Parameter File: G:\EndToEnd_Example_Test_Set\BeakedWhale_parameters_file.xlsx
 
Load Transfer Function File
Transfer Function: G:\EndToEnd_Example_Test_Set\682_120919_invSensit.tf
 
Load event time file
G:\EndToEnd_Example_Test_Set\Effort_time_DCPP01C_DL67_130205_054500_Edetect_output.txt
 
Edetect_151202
 
Parameter File: G:\EndToEnd_Example_Test_Set\BeakedWhale_parameters_file.xlsx
 
Event Time File: G:\EndToEnd_Example_Test_Set\Effort_time_DCPP01C_DL67_130205_054500.xlsx
 
Number of Events to run Edetector : 1
 
Select Drive with Xwaves
Select Drive with Xwaves
 
1  xwav data files in directory G:\EndToEnd_Example_Test_Set\.                                                        
Error - No data files in this directory: G:\EndToEnd_Example_Test_Set\..                                                       
Go to next directory
 
Event 1  2013-02-05 05:45:00  2013-02-05 06:19:57
Number of rawfiles to evaluate 28
Raw File 1  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 2  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 3  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 31
Raw File 4  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 263
Raw File 5  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 218
Raw File 6  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 215
Raw File 7  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 246
Raw File 8  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 264
Raw File 9  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 268
Raw File 10  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 270
Raw File 11  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 248
Raw File 12  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 109
Raw File 13  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 42
Raw File 14  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 14
Raw File 15  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 102
Raw File 16  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 87
Raw File 17  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 2
Raw File 18  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 19  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 20  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 21  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 22  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 23  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 24  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 25  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 26  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 27  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
Raw File 28  G:\EndToEnd_Example_Test_Set\DCPP01C_DL67_130205_054500.x.wav
Number of Detections in Raw file = 0
 
Number of Detections in Event = 2379
 
Total Number of Detections for All Events = 2379
 
Runtime : 57.0215 seconds
```

<details>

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