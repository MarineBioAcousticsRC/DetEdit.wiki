## Typical Workflow

1. <a href="#Flow">Flow Chart</a>
1. <a href="#Table">Main Functions and Files Description</a>
1. <a href="#Init">Initial Data Preparation</a>
1. <a href="#UserSet">User Data Settings</a>
1. <a href="#SpSet">Species Data Settings</a>
1. <a href="#DetEdit">DetEdit Interface</a>
1. <a href="#Analysis">Data Analysis</a>

<a name='Flow'/>

## Flow Chart

The following diagram shows the processing pipeline to get all the parameters and run the interface:

[![FlowChart](https://user-images.githubusercontent.com/29802707/55445224-27dc7180-556f-11e9-82a8-50fad234a4fd.png)](https://user-images.githubusercontent.com/29802707/55445224-27dc7180-556f-11e9-82a8-50fad234a4fd.png)

<a name='Table'/>

## Main Functions and Files Description

|Function Name|Description|
|:--:         |:--        |
|[detEdit](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/detEdit.m)|Launches the interface and returns user decisions in files grouping the detection labels in different annotation MAT files (TD – true detections, FD – false detections, ID – detection types|
|[myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/tree/master/Settings/myDataSettings.m)|Users’ specific parameters to run [detEdit](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/detEdit.m), [mkLTSAsessions](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/mkLTSAsessions.m), [modDet](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/modDet.m), and [summaryParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/summaryParams.m). Parameters can be specified to overwrite default parameters and species default parameters.|
|[Edetect](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Edetect.m), [Edetect_wav](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Edetect_wav.m)|Simple energy threshold detector to detect signals from audio files in wave file format (.wav; [Edetect_wav](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Edetect_wav.m)) or extended wave file format (.x.wav; [Edetect](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Edetect.m)).|
|[mkLTSAsessions](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/mkLTSAsessions.m)|Makes LTSAs per bout from LTSA of the corresponding deployment. Returns vector containing start times of spectral averages and power spectral densities into `*LTSA.mat` files.|
|[make_TPWS](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/make_TPWS.m)|Groups detections in bouts and returns click parameters into `*TPWS.mat` files.|
|[modDet](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/modDet.m)|Deletes false detections stored in `*FD.mat` files from `*TPWS.mat` files and generates new `*TPWS2.mat` files. Optionally deletes ID detections stored in `*ID.mat` files as well.|
|[initSpParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/initSpParams.m)|Sets up visualization parameters for specific species. Parameters for eleven species of odontocetes are predefined.|
|[summaryParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/summaryParams.m)|Plots peak-to-peak amplitude, peak frequency, inter-click-interval histograms, and daily and weekly presence. |

|File Name|Description|
|:--:     |:--        |
|`TPWS.mat`|Parameters of detected signals. Vector of detections start times (`MTT`), vector of peak-to-peak received sound pressure levels (`MPP`), matrix of time series (`MSN`), and matrix of power spectra (`MSP`).|
|`LTSA.mat`|LTSA parameters per bout. Matrix of binned power spectral densities (`pwr`) and vector of start times associated with each bin (`pt`).|
|`.ltsa`|File compression for audio data based on averaging spectra over long-term periods|
|`TD.mat`       |Vector of true detection times|
|`FD.mat`       |Vector of false detection times|
|`ID.mat`       |Matrix of ID detection classified based on color <a href="#IDColor">ID color code</a>. 1st column contains detection times and 2nd column the ID label|



<a name='Init'/>

## Initial data preparation

Create parameter files required to use the interface:
1. <a href="#step1">Make LTSA files (.ltsa)</a>
1. <a href="#step2">Make TPWS files (TPWS.mat)</a>
1. <a href="#step3">Make LTSA snippets files (LTSA.mat)</a>


<a name="step1" />

### 1. Make Long-Term Spectral Average (LTSA) files
LTSA files (`.ltsa`) are generated from a collection of WAV or XWAV files by averaging spectra over long-time periods and arranging these spectra sequentially as frequency-time spectrogram plots. LTSA files provide a quick overview of long-term recordings.
      

Using the Command Window in MATLAB, the `.ltsa`file is created as follows:   
```Matlab
>> mkLtsa
```
and follow the prompt windows to specify the audio file format, file directories, and parameters (e.g., time average length and frequency bin size to average the data).

Only 5 filename formats of WAV and XWAV files are supported:
- `yymmdd-HHMMSS`  : SiteName_190326-123700.wav
- `yymmdd_HHMMSS`  : SiteName_190326_123700.wav
- `yyyymmdd_HHMMSS`: SiteName_20190326_123700.wav
- `yymmddHHMMSS`   : SiteName_190326123700.wav
- `yyyymmddTHHMMS` : SiteName_20190326T123700.wav

<a name="step2" />

### 2. Make `TPWS` files (start Time, Peak-to-peak amplitude, Waveform, and Spectra parameters) 
A `*_TPWS.mat` file contains the following matrices of detected signal parameters:

| Variable | Description                               |
|----------|-------------------------------------------|
|   `MTT`  | Vector of start times of detections       |
|   `MPP`  | Vector of received level amplitudes (dB<sub>pp</sub>)|
|   `MSP`  | Matrix of detection spectra, where columns are dictated by the size of the fast-Fourier transform (FFT) used to generate the spectra each row represents a unique detection.              |
|   `MSN`  | Matrix of waveforms, where columns are dictated by the window length used to extract the time series and each row represents a unique detection.                       |

Create `*_TPWS.mat` file is required to call the interface, so the user can:
- provide start times of detected acoustic signals to create the `*_TPWS.mat` file as follows:

  ```Matlab
  >> edit make_TPWS
  ```
  In the editor window, modify input/output locations and detection parameters to run the script.
- apply a generic detector if you do not have any acoustic detections:
	- for use with XWAV files:
	  ```Matlab
          >> Edetect
  	  ```
	  The user is prompted to supply inputs including a text file or spreadsheet containing detection parameters (see [GOM_BW_pfile_320.xlsx](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/GOM_BW_pfile_320.xlsx) for example), and a directory containing XWAV files.
		
	- for use with WAV files:
	  ```Matlab
          >> Edetect_wav ('paramFile','E:\DetEdit\GOM_BW_pfile_320.xlsx',...
          'tfFile','E:\MyTransferFunctionFiles\example_sig1_invSensit.tf',...
          'timeFile','E:\DetEdit\BW_Effort.xlsx',...
          'wavDir','E:\MyWAVFiles',...
          'channel',1)
  	  ```

<a name="step3" />

### 3. Make LTSA snippets
After `*_TPWS.mat` files have been created, the following step is making the snippets of LTSAs corresponding to bouts of detections saved in `TPWS` files. 

A `*_LTSA.mat` file contains the following matrices of detected signal parameters:

| Variable | Description                               |
|----------|-------------------------------------------|
|   `pt`   | Vector of start times of spectral averages|
|   `pwr`  | Matrix of power spectral density averages, where columns are dictated by the step size used to average frequency spectrum bins.        |

Using a script containing the user data settings (see [myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/myDataSettings.m) for example), the LTSA snippets for each detection bout is performed as follows:

```Matlab
>> mkLTSAsessions(@myDataSettings)
```
or you can invoke the function directly

```Matlab
>> mkLTSAsessions
```
and it will prompt you with a window to select the data settings script.


Assumming [mkLTSAsessions](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/mkLTSAsessions.m) invocation, the data settings scripts should contain the required following variables:

<a name='UserSet'/>
	  
## User Data Settings Script

Before invoking any of the analysis ([mkLTSAsessions](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/mkLTSAsessions.m), [detEdit](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/detEdit.m), [modDet](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/modDet.m), or [summaryParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/summaryParams.m)), create your data settings script to define directories and parameters. Examples of data settings scripts are found in `DetEdit\Settings` folder. You can make different versions of these templates, with different names for different species, sites or analysis.

|Variable |Description|[mkLTSAsessions](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/mkLTSAsessions.m)|[detEdit](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/detEdit.m)|[modDet](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/modDet.m)|[summaryParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/summaryParams.m)|
|---------|------------|:--------------:|:-------:|:------:|:-------------:|
|`filePrefix`|`TPWS.mat` files name to match| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
|`iterationNum`|Iteration number| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
|`sampleRate`|Your data sample rate| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
|`sp`|<a href="#SpSet">Species code</a>| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
|`tpwsDir`|`TPWS.mat` files directory| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
|`tfName`|Transfer function file (`.tf`) directory| :large_orange_diamond: | :large_orange_diamond: | :large_orange_diamond: | :large_orange_diamond: |
|`ltsaDir`|`LTSA.mat` files directory| :heavy_check_mark: |           |          |          |

<sup>:heavy_check_mark: = required variable</sup>
<sup>:large_orange_diamond: = optional variable (only if transfer function was not previously applied) </sup>

More parameter preferences can be specified to override default parameters (see [myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/myDataSettings.m) for more details). Uncomment the parameters as needed to overwrite the default settings specified in [initDefaultParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initDefaultParams.m).


<a name='SpSet'/>

## Species Data Settings Script

*DetEdit* is provided with [initSpParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initSpParams.m) with signal-specific parameters for the 4 different analysis ([mkLTSAsessions](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/mkLTSAsessions.m), [detEdit](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/detEdit.m), [modDet](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/modDet.m), and [summaryParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/summaryParams.m)). Different odontocete species parameters and other signals are given in [initSpParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initSpParams.m)

Species abbreviation code: 
- ` `  : Unknown signal
- `De` : Delphinid
- `Pm` : *Physeter macrorhynchus* - Sperm whale
- `Zc` : *Ziphius cavirostris* - Cuvier’s beaked whale
- `Me` : *Mesoplodon europaeus* - Gervais' beaked whale
- `BWG`: BWG signal type - Unidentified beaked whale
- `Md` : BW31 signal type - Unidentified beaked whale 
- `Ko` : *Kogia spp.* 
- `Po` : *Porpoise spp.*
- `Dl` : *Delphinapterus leucas* - Beluga whale
- `Mm` : *Monodon monoceros* - Narwhal
- `MFA`: Mid-frequency active sonar


If given a species code, the specific parameter preferences will override the default parameters (see parameters in [initDefaultParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initDefaultParams.m) for more details). If you define different parameter values in [myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/myDataSettings.m), those will overwrite the species-specific parameters ([initSpParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initSpParams.m)) and the default parameters ([initDefaultParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initDefaultParams.m)).  


<a name='DetEdit'/>

# *DetEdit* Interface

1. <a href="#AnnotFiles">Annotation and classification</a>
1. <a href="#Tools">Editing tools</a>

Using a script containing your data settings (see [myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/myDataSettings.m) for example), you can invoke the interface as follows:

```Matlab
>> detEdit(@myDataSettings)
```
or you can invoke the interface directly

```Matlab
>> detEdit
```
and it will prompt you with a window to select the data settings script.

While running, the user will be presented with progress information and at the beginning will be asked to specify `Starting session`, use 1 to start with the first bout.

After, the interface panels will be displayed. Arrange the panel as you wish for better visualization:

[![Interface](https://user-images.githubusercontent.com/29802707/57050345-fec40500-6c30-11e9-89f4-e3552423f418.png)](https://user-images.githubusercontent.com/29802707/57050345-fec40500-6c30-11e9-89f4-e3552423f418.png)


<a name='AnnotFiles'/>

### 1. Annotation and classification

Annotation files ( `*_TD.mat`, `*_FD.mat`, and `*_ID.mat`) are created if executing [detEdit](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/detEdit.m) for the first time for a `*_TPWS.mat` file.
All detections (stored in `TPWS.mat` file) are displayed in the interface. The annotations or classification you make would be stored in the corresponding annotation files, which will be updated each time a bout is edited.

|Annotation File|Description|Color detections|
|      :--:     |:--        |     :--:       |
|`*_TD.mat`       |Vector of true detection times|![blue_dot](https://user-images.githubusercontent.com/29802707/55113554-d3cc1b80-509c-11e9-9b71-953467955fc6.PNG)|
|`*_FD.mat`       |Vector of false detection times|![red_dot](https://user-images.githubusercontent.com/29802707/55113559-d595df00-509c-11e9-8d6c-41138233e73b.PNG)|
|`*_ID.mat`       |Matrix of ID detection classified based on color <a href="#IDColor">ID color code</a>. 1st column contains detection times and 2nd column the ID label|

All annotation files from this stage are stored in the same directory where `*_TPWS.mat` files are located.

<a name='IDColor'/>

ID detection color legend:

| ID Label | RGB Color |
|----------|-----------|
|1|![color_type1](https://user-images.githubusercontent.com/29802707/55115173-13950200-50a1-11e9-8e43-2ceb75b90f99.png) |
|2|![color_type2](https://user-images.githubusercontent.com/29802707/55115238-44753700-50a1-11e9-9f31-3b8ebe809bff.png) |
|3|![color_type3](https://user-images.githubusercontent.com/29802707/55115308-6f5f8b00-50a1-11e9-9185-4f2c79bbb734.png) |
|4|![color_type4](https://user-images.githubusercontent.com/29802707/55115357-88683c00-50a1-11e9-81b1-7c3731e804e7.png) |
|5|![color_type5](https://user-images.githubusercontent.com/29802707/55115399-a46bdd80-50a1-11e9-8b62-0b1ef7dffecd.png) |
|6|![color_type6](https://user-images.githubusercontent.com/29802707/55115445-bea5bb80-50a1-11e9-8fbc-fb3c07ad5e3f.png) |
|7|![color_type7](https://user-images.githubusercontent.com/29802707/55115486-da10c680-50a1-11e9-9d77-6fb2e7dadbf1.png) |
|8|![color_type8](https://user-images.githubusercontent.com/29802707/55115529-f1e84a80-50a1-11e9-8e2a-e5795058dfc1.png) |
|9|![color_type9](https://user-images.githubusercontent.com/29802707/55115579-117f7300-50a2-11e9-9369-b41ef025b512.png) |
|10|![color_type10](https://user-images.githubusercontent.com/29802707/55115617-278d3380-50a2-11e9-848c-daee49c13e26.png)|

A species label can be given to each ID value label. Default is given at [initDefaultParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initDefaultParams.m):

[![legend_species_code](https://user-images.githubusercontent.com/29802707/55583749-815fb000-56d7-11e9-8c06-1df503c6dbbb.png)](https://user-images.githubusercontent.com/29802707/55583749-815fb000-56d7-11e9-8c06-1df503c6dbbb.png)

You can modify the default species labels in [myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/myDataSettings.m) in the following line:

```Matlab
line 77: paramsUser.mySpID = {'Label1','Label2','Label3', 'Label4', 'Label5', 'Label6', 'Label7', 'Label8', 'Label9', 'Label10'};
```

<a name='Tools'/>

### 2. Editing tools and keyboard shortcuts

The annotation process can be done per bout by annotating the entire window at once or by selecting batches of detections using the Matlab's paintbrush tool - ![Brush_icon_default](https://user-images.githubusercontent.com/29802707/55123830-4fd85a80-50c1-11e9-89fc-4ed2a4595350.PNG) (yellow default color).

:warning: to activate the brush, `click` at the plot you want to brush the data and then press `p`. Brush button will appear selected and you will be ready to flag detections. You can select a different color for the brush which has different meanings.

Keyboard shortcuts:

|Keyboard|Brush color|Description|
|  :--:  |   :--:    |:--        |
|`t`| |All detections in current window as true|
|`f`| |All detections in current window as false| 
|`u`| |Update window contents| 
|`space`| |Jump to next consecutive bout (next window session)|
|`b`| |Jump back one bout (previous window session)|
|![Brush_icon_default](https://user-images.githubusercontent.com/29802707/55123830-4fd85a80-50c1-11e9-89fc-4ed2a4595350.PNG) + `r`|![Brush_icon_red](https://user-images.githubusercontent.com/29802707/55124241-cfb2f480-50c2-11e9-84fc-eb6c1fecd755.PNG) + `u` |Detections selected as false|
|![Brush_icon_default](https://user-images.githubusercontent.com/29802707/55123830-4fd85a80-50c1-11e9-89fc-4ed2a4595350.PNG) + `g`|![Brush_icon_green](https://user-images.githubusercontent.com/29802707/55124374-3b955d00-50c3-11e9-9ca2-66a079ff8777.PNG) + `u` |Detections selected as true|
|![Brush_icon_default](https://user-images.githubusercontent.com/29802707/55123830-4fd85a80-50c1-11e9-89fc-4ed2a4595350.PNG) + `y`| |Highlights and displays summary info in black outlined (![black_circle](https://user-images.githubusercontent.com/29802707/55113652-1aba1100-509d-11e9-9786-1b171833d579.PNG)) of selected clicks (:warning: but does not change annotation files)|
|![Brush_icon_default](https://user-images.githubusercontent.com/29802707/55123830-4fd85a80-50c1-11e9-89fc-4ed2a4595350.PNG) + <a href="#IDColor">ID Label</a>      (e.g. ![Brush_icon_default](https://user-images.githubusercontent.com/29802707/55123830-4fd85a80-50c1-11e9-89fc-4ed2a4595350.PNG) + `1`) | [![ID_labeling_color_code](https://user-images.githubusercontent.com/29802707/55115755-83f05300-50a2-11e9-9c01-d040c12ffd7a.png)](https://user-images.githubusercontent.com/29802707/55115755-83f05300-50a2-11e9-9c01-d040c12ffd7a.png)  + `u` |Detections selected as <a href="#IDColor">ID color code</a>|

Other keyboard shortcuts to modify the interface settings, this will prompt the user to introduce the desired number:

|Keyboard|Description|
|  :--:  |:--        |
|`j`|Jump to a non-consecutive bout|
|`a`|Adjust LTSA contrast and brightness|
|`s`|Adjust maximum time between detection scale| 
|`h`|Adjust peak frequency scale| 
|`d`|Adjust received levels (dB<sub>pp </sub>) scale|
|`m`|Adjust transformed received levels (dB<sub>rms </sub>) scale|
|'<'|Change transformed received levels (dB<sub>rms </sub>) threshold|
|`:`|Change received levels (dB<sub>pp </sub>) threshold|	
|`^`|Change peak frequency threshold|
|`e`|Re-label selected data <br> If points are brushed, the new label will be applied to the set of selected points with the chosen ID number. If no points are brushed, then all points in the current window with the selected ID will be re-labeled.| 

<a name='Analysis'/>

## Data Analysis
1. <a href="#FPR">False Positive Rate Evaluation</a>
1. <a href="#ModDet">Modify Annotation Files</a>
1. <a href="#Sum">Summarize Parameters</a>

<a name='FPR'/>

### 1. False Positive Rate Evaluation

To estimate the dataset's false positive rate, the following keyboard shortcuts will set the interface to display random detections for evaluation:
- `x`: evaluation at the signal level, where random individual detections are displayed.
- `w`: evaluation at the time-bin interval level, where a batch of detections within the defined interval length is displayed and the user has to evaluate if at least one detection within the interval is true.

Then, the evaluation decision is done by pressing the following keyboard shortcuts:
- `x`: as true detection
- `z`: as false detection 

The random detections are selected systematically based on a given step size. The user can specify this parameter at [myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/myDataSettings.m), by uncommenting the line as follows:

```Matlab
line 42: paramsUser.c4fd = your number;
````
this will overwrite the default step size parameter (see [initSpParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initSpParams.m) for more details of each species step size). If no species name is specified the step size parameter is 1, where every single click is evaluated one by one
 (see [initDefaultParams](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/initDefaultParams.m)).

All evaluation decisions are stored in the `*_TD.mat` files. 	   


<a name='ModDet'/>

### 2. Modify Annotation Files

After manually editing the detections using the interface, the user can remove the annotated detections as false positive detections stored in `FD.mat` file from the `*_TPWS.mat` files as follows:

```Matlab
>> modDet(@myDataSettings)
```
or you can invoke the function directly

```Matlab
>> modDet
```
and it will prompt you with a window to select the data settings script.

This will create `TPWS2.mat` files stored in a new folder (`TPWS2` folder) within the current folder. The `ID.mat` files will be saved in the `TPWS2` folder to maintain the ID detection labels.

Optionally, ID detections stored in `ID.mat` files can be excluded as follows: 

```Matlab
line 71: paramsUser.excludeID = 1; % yes - 1 | no - 0. Exclude ID times from MTT files
```
or parsed out into sets using custom scripts.

Three different acoustic parameters, peak-to-peak received sound pressure levels, time-interval between detections, and peak frequencies from the detections of the modified file can be computed if desired as follows:

```Matlab
line paramsUser.calcParams = 1;% yes - 1 | no - 0. Calculate Parameters peak-to-peak RLs, inter-detection-interval and peak frequency 
```

The process of using [detEdit](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/detEdit.m) and [modDet](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/modDet.m) can be repeated iteratively until all detections are annotated, or a sufficiently low percentage of false detections is obtained. For every iteration, new detection and annotation files are generated and stored together in a common directory to keep track of all changes.


<a name='Sum'/>

### 3. Summarize Parameters

A data summary of all the data from one site or from all the files with the same `filePrefix` can be computed as follows:

```Matlab
>> summaryParams(@myDataSettings)
```
or you can invoke the function directly

```Matlab
>> summaryParams
```

and it will prompt you with a window to select the data settings script.

Histogram plots of peak-to-peak received sound pressure levels, time-interval between detections, and a time series of the weekly presence of the true detections at the signal level and the time-bin interval level will be displayed and stored in the corresponding directory.

[![summaryParams_plots](https://user-images.githubusercontent.com/29802707/55585632-f92fd980-56db-11e9-829c-5a170a0e1722.png)](https://user-images.githubusercontent.com/29802707/55585632-f92fd980-56db-11e9-829c-5a170a0e1722.png)

You would be required to specify an excel file (see [Test dataset](https://drive.google.com/drive/folders/0B3x0FSUOpZkJTG1FVHhCek82bEE) as an example) with the monitoring effort start and end times, and the reference time you want the time series plot to start. You can specify these parameters in [myDataSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/myDataSettings.m) in the following lines:

```Matlab
line 27: effortTimes = 'E:\Effort.xls'; % specify excel file with effort times
line 28: referenceTime = '2010-04-01'; %reference time format 'yyyy-MM-dd'
```  
