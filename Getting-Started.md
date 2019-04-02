The *DetEdit* repository contains two dataset examples of odontocete acoustic data for testing and learning how to use the interface. 


Sample *DetEdit* files can be found at https://drive.google.com/drive/folders/0B1N3RJM5Uw4ha25lVEhLRF9FMUk

## Case study: Sperm whale (*Physeter macrocephalus*)
An example data setting script to demonstrate the parameters used to annotate sperm whale acoustic data is provided in `DetEdit\Settings` folder.

Open [spermwhaleSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/spermwhaleSettings.m) and modify the directories `tpwsDir` corresponding to your folder location:

```bash
tpwsDir = 'E:\detEditexamples\Spermwhale_Test_Set'; % identify  folder containing TPWS files
```
![editSpermWhaleSettings](https://user-images.githubusercontent.com/29802707/55426335-648d7600-5539-11e9-9770-7f605ac727f0.gif)

Then invoke the interface as follows:
```bash
> detEdit(@spermwhaleSettings)
```

![testgif](https://user-images.githubusercontent.com/29802707/55425594-b2a17a00-5537-11e9-9e18-c4dec5e8ce44.gif)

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



