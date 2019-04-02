The *DetEdit* repository contains two dataset examples of odontocete acoustic data for testing and learning how to use the interface. 


Sample *DetEdit* files can be found at https://drive.google.com/drive/folders/0B1N3RJM5Uw4ha25lVEhLRF9FMUk

## Case study: Sperm whale (*Physeter macrocephalus*)
An example data setting script to demonstrate the parameters used to annotate sperm whale acoustic data is provided in `DetEdit\Settings` folder.

Open [spermwhaleSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/spermwhaleSettings.m) or using the Command Window in MATLAB as follows:

```bash
> edit spermwhaleSettings
```

and modify the directories `tpwsDir` corresponding to your folder location:

```bash
tpwsDir = 'E:\detEditexamples\Spermwhale_Test_Set'; % identify  folder containing TPWS files
```

Then invoke the interface as follows:
```bash
> detEdit(@spermwhaleSettings)
```

![brushing_typing](https://user-images.githubusercontent.com/29802707/55435243-4e3de500-554e-11e9-8850-686fd8022ae4.gif)

#### Inspect detections


![brushing_highlight](https://user-images.githubusercontent.com/29802707/55436945-80514600-5552-11e9-8308-213fc6d08a0f.gif)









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



