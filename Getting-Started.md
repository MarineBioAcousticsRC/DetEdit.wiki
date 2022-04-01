The *DetEdit* repository contains two dataset examples of odontocete acoustic data for testing and learning how to use the interface. 

1. <a href="#C1">**Case Study: Sperm Whale**</a>
1. <a href="#C2">**Case Study: Dolphins' Species**</a>
1. <a href="#C3">**What Is The Next Step?**</a>

Sample *DetEdit* files can be found at [Test datasets](https://drive.google.com/drive/folders/10fZwAyyfN54OgBxiBmOeHr2Iqw8e7XaD?usp=sharing) Drive folder.

<a name='C1'/>

## Case Study: Sperm Whale (*Physeter macrocephalus*)

The following steps will guide you through an example of sperm whale detections and how to annotate embedded dolphin detections as false positive detections. 
You can get a quick view of the [Editing tools](https://github.com/ScrippsWhaleAcoustics/DetEdit/wiki/How-It-Works#Tools) that are available for annotating detections.

1. <a href="#S1">Specify your data settings</a>
1. <a href="#S2">Launch the interface</a>
1. <a href="#S3">Scan bouts of detections </a>
1. <a href="#S4">Inspect acoustic parameters from batches of detections</a>
1. <a href="#S5">Annotate batches of detections as false positives</a>
1. <a href="#S6">Annotate batches of detections as true positives (misidentified)</a>

<a name='S1'/>

### 1. Specify your data settings

An example data setting script to demonstrate the parameters used to annotate sperm whale acoustic data is provided in `DetEdit\Settings` folder.

Open [spermwhaleSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/spermwhaleSettings.m) or use the Command Window in MATLAB as follows:

```Matlab
>> edit spermwhaleSettings
```

and modify the directory `tpwsDir` corresponding to your folder location:

```Matlab
tpwsDir = 'E:\detEditexamples\Spermwhale_Test_Set'; % identify  folder containing TPWS files
```

<a name='S2'/>

### 2. Launch the interface

Invoke the interface as follows:
```Matlab
>> detEdit(@spermwhaleSettings)
```
Progress information will be displayed in the Command Window and you will be asked to specify the Starting session, press <kbd>1</kbd> to start with the first bout.

Once the different panels of the interface are open, you can arrange them as you wish for better visualization.

[![brushing_typing](https://user-images.githubusercontent.com/29802707/55435243-4e3de500-554e-11e9-8850-686fd8022ae4.gif)](https://user-images.githubusercontent.com/29802707/55435243-4e3de500-554e-11e9-8850-686fd8022ae4.gif)

<a name='S3'/>

### 3. Scan bouts of detections 

Once the interface is open, you can move from one bout to another by using the keyboard shortcut: <kbd>space</kbd>

[![brushing_move_window](https://user-images.githubusercontent.com/29802707/55444714-9409a600-556c-11e9-8519-dd4b1641832d.gif)](https://user-images.githubusercontent.com/29802707/55444714-9409a600-556c-11e9-8519-dd4b1641832d.gif)
  
<a name='S4'/>

### 4. Inspect acoustic parameters from batches of detections

Select  batches of detections using the MATLAB's brushing tool as follows:
- activate the brush by selecting Brush button ![Brush_icon_default](https://user-images.githubusercontent.com/29802707/58995478-3af70200-87a9-11e9-9a21-bbf8b9a22e32.PNG).
- select detections by flagging the area of interest (highlighted in yellow).
- press <kbd>y</kbd> to display parameters of highlighted detections. Selected detections will be highlighted in black, as well as averaged sound pressure waveform and power spectra of the selected batch of detections.
- press <kbd>u</kbd> again to update window and selection is removed.

![brushing_highlight](https://user-images.githubusercontent.com/29802707/58995335-ac828080-87a8-11e9-9532-19b611578e83.gif)

<a name='S5'/>

### 5. Annotate batches of detections as false positives

A specified threshold for peak frequencies and RMS is displayed, which automatically annotates data lower than the specified values as false positive detections.

Annotate batches of detections as false positives using the MATLAB's brushing tool as follows:
- activate the brush by selecting Brush button ![Brush_icon_default](https://user-images.githubusercontent.com/29802707/58995478-3af70200-87a9-11e9-9a21-bbf8b9a22e32.PNG).
- select detections by flagging the area of interest (highlighted in yellow).
- press <kbd>r</kbd> to annotate selection as false positive, detections will be displayed in red as well as averaged sound pressure waveform and power spectra of the annotated detections. Detection times will be automatically saved in the corresponding `*FD.mat` file.

![brushing_redflag](https://user-images.githubusercontent.com/29802707/58995338-b0ae9e00-87a8-11e9-8504-00b7f73f99b7.gif)  

<a name='S6'/>

### 6. Annotate batches of detections as true positives (misidentified)

While brushing for false detections, few detections a the beginning of the bout have been annotated as false. It is possible to reverse the annotation to true positives as follows:
- activate the brush by selecting Brush button ![Brush_icon_default](https://user-images.githubusercontent.com/29802707/58995478-3af70200-87a9-11e9-9a21-bbf8b9a22e32.PNG).
- select detections by flagging the area of interest (highlighted in yellow).
- press <kbd>g</kbd> to annotate selection as true positive, detections will be displayed in blue again. Detection times will be automatically saved again in the corresponding `*TD.mat` file.

![brushing_trueflag](https://user-images.githubusercontent.com/29802707/58995342-b4422500-87a8-11e9-8449-2d986ba60cd7.gif)

Once the data has been annotated, detections can be cleaned or parsed out into sets using [modDet](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/modDet.m) or custom scripts. See [[End-to-End examples]] section for more details.

<a name='C2'/>

## Case Study: Dolphins' Species

The following steps will guide you through an example of different species of dolphin detections and how to classify the different species using the [Editing tools](https://github.com/ScrippsWhaleAcoustics/DetEdit/wiki/How-It-Works#Tools) that are available for annotating and classifying detections.

1. <a href="#B1">Specify your data settings</a>
1. <a href="#B2">Launch the interface</a>
1. <a href="#B3">Annotate batches of detections with the [ID color code](https://github.com/ScrippsWhaleAcoustics/DetEdit/wiki/How-It-Works#IDColor)</a>


<a name='B1'/>

### 1. Specify your data settings

An example data setting script to demonstrate the parameters used to annotate sperm whale acoustic data is provided in `DetEdit\Settings` folder.

Open [dolphinSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/dolphinSettings.m) or use the Command Window in MATLAB as follows:

```Matlab
>> edit dolphinSettings
```

and modify the directory `tpwsDir` corresponding to your folder location:

```Matlab
tpwsDir = 'E:\detEditexamples\Dolphin_Test_Set'; % identify  folder containing TPWS files
```
<a name='B2'/>

### 2. Launch the interface

Invoke the interface as follows:
```Matlab
>> detEdit(@dolphinSettings)
```

<a name='B3'/>

### 3. Annotate batches of detections with [ID color code](https://github.com/ScrippsWhaleAcoustics/DetEdit/wiki/How-It-Works#IDColor)</a>

Select  batches of detections using the MATLAB's brushing tool as follows:
- activate the brush by selecting Brush button ![Brush_icon_default](https://user-images.githubusercontent.com/29802707/58995478-3af70200-87a9-11e9-9a21-bbf8b9a22e32.PNG).
- select detections by flagging the area of interest (highlighted in yellow).
- press <kbd>y</kbd> to display parameters of highlighted detections. Selected detections will be highlighted in black, as well as averaged sound pressure waveform and power spectra of the selected batch of detections.
- the previous step is repeated to inspect acoustic features from another batch of detections. Notice that the second selection has a different spectral shape. 
- select the color from the dropdown menu of the brushing tool: ![color_type9](https://user-images.githubusercontent.com/29802707/55115579-117f7300-50a2-11e9-9369-b41ef025b512.png). See ID Color Legend plot for reference. 
- brush data and selection will be annotated as color type 9: ![color_type9](https://user-images.githubusercontent.com/29802707/55115579-117f7300-50a2-11e9-9369-b41ef025b512.png) that corresponds to Stenella spp. species as following the ID color legend (shown in the image below). Start times and color type ID of the annotated detections will be stored automatically to `ID.mat` file. 
- select the color from the dropdown menu of the brushing tool: ![color_type2](https://user-images.githubusercontent.com/29802707/55115238-44753700-50a1-11e9-9f31-3b8ebe809bff.png). 
- brush data and selection will be annotated as color type 2: ![color_type2](https://user-images.githubusercontent.com/29802707/55115238-44753700-50a1-11e9-9f31-3b8ebe809bff.png) that corresponds to Dolphin, in this case, Risso's dolphin (*Grampus griseus*).

![brushing_colors](https://user-images.githubusercontent.com/29802707/58995330-a8566300-87a8-11e9-9a07-c39620516648.gif)

Alternative, annotate detections with ID colors using the ID Labels code shortcuts:
- activate the brush by selecting Brush button ![Brush_icon_default](https://user-images.githubusercontent.com/29802707/58995478-3af70200-87a9-11e9-9a21-bbf8b9a22e32.PNG).
- select detections by flagging the area of interest (highlighted in yellow).
- press <kbd>9</kbd> to annotated as color type 9: ![color_type9](https://user-images.githubusercontent.com/29802707/55115579-117f7300-50a2-11e9-9369-b41ef025b512.png) that corresponds to Stenella spp. species as following the ID color legend (shown in the image below). Start times and color type ID of the annotated detections will be stored automatically to `ID.mat` file. 
- select detections by flagging the area of interest (highlighted in yellow).
- press <kbd>2</kbd> to annotated as color type 2: ![color_type2](https://user-images.githubusercontent.com/29802707/55115238-44753700-50a1-11e9-9f31-3b8ebe809bff.png) that corresponds to Dolphin, in this case, Risso's dolphin (*Grampus griseus*).

![brushing_colors_numbers](https://user-images.githubusercontent.com/29802707/58995326-a4c2dc00-87a8-11e9-80c8-1b1bbf9feb35.gif)


Alternatively, if using automated detectors that label different species acoustic detections, these detections can be evaluated by creating an `ID.mat` file using a custom script to display the labels in the interface as different ID color codes. 

<a name='C3'/>

## What Is The Next Step?

Familiarize yourself with the different functions and files used by the interface. See [[How it works]] to learn how to create the `TPWS.mat` and `LTSA.mat` files and the other capabilities that the interface offers you to evaluate your data.
[[End-To-End Example]] are provided to guide you through the processing pipeline.
