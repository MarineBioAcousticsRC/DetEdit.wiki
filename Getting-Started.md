The *DetEdit* repository contains two dataset examples of odontocete acoustic data for testing and learning how to use the interface. 


Sample *DetEdit* files can be found at https://drive.google.com/drive/folders/0B1N3RJM5Uw4ha25lVEhLRF9FMUk

## Case study: Sperm whale (*Physeter macrocephalus*)

1. <a href="#S1">Specify your data settings</a>
1. <a href="#S2">Invoke the interface</a>
1. <a href="#S3">Scan bouts of detections </a>
1. <a href="#S4">Inspect acoustic parameters from batches of detections</a>

<a name='S1'/>

### 1. Specify your data settings

An example data setting script to demonstrate the parameters used to annotate sperm whale acoustic data is provided in `DetEdit\Settings` folder.

Open [spermwhaleSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/spermwhaleSettings.m) or using the Command Window in MATLAB as follows:

```bash
> edit spermwhaleSettings
```

and modify the directories `tpwsDir` corresponding to your folder location:

```bash
tpwsDir = 'E:\detEditexamples\Spermwhale_Test_Set'; % identify  folder containing TPWS files
```
<a name='S2'/>

### 2. Invoke the interface

Invoke the interface as follows:
```bash
> detEdit(@spermwhaleSettings)
```
Once the different panels of the interface are open, you can arrange them as you wish for better visualization.

![brushing_typing](https://user-images.githubusercontent.com/29802707/55435243-4e3de500-554e-11e9-8850-686fd8022ae4.gif)

The panels' configuration will stay the same unless you close MATLAB. 

The following steps will show you an example of how sperm whale detections were evaluated. You can get a quick view of the [Editing tools](https://github.com/ScrippsWhaleAcoustics/DetEdit/wiki/How-It-Works#Tools) that are available for annotating with the interface.

<a name='S3'/>

### 3. Scan bouts of detections 

Once the interface is open, you can move from one bout to another by using the keyboard shortcut: `space`:

![brushing_move_window](https://user-images.githubusercontent.com/29802707/55439669-2fdde680-555a-11e9-93a9-675600ae81e9.gif)
  
<a name='S4'/>

### 4. Inspect acoustic parameters from batches of detections

![brushing_highlight](https://user-images.githubusercontent.com/29802707/55439742-67e52980-555a-11e9-9111-da243e4b04ec.gif)










## Case study: Dolphins' species
An example data setting script to demonstrate the parameters used to annotate delphinids acoustic data is provided in `DetEdit\Settings` folder.

Open [dolphinSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/dolphinSettings.m) and modify the directories `tpwsDir` corresponding to your folder location:

```bash
tpwsDir = 'E:\detEditexamples\Dolphin_Test_Set'; % identify  folder containing TPWS files
```

Then invoke the interface as follows:
```bash
> detEdit(@dolphinSettings)
```



