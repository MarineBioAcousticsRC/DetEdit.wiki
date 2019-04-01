The *DetEdit* repository contains two dataset examples of odontocete acoustic data for testing and learning how to use the interface. 


Sample *DetEdit* files can be found at https://drive.google.com/drive/folders/0B1N3RJM5Uw4ha25lVEhLRF9FMUk

## Case study: Sperm whale (*Physeter macrocephalus*)
An example data setting script to demonstrate the parameters used to annotate sperm whale acoustic data is provided in `DetEdit\Settings` folder.

Open [spermwhaleSettings](https://github.com/ScrippsWhaleAcoustics/DetEdit/blob/master/Settings/spermwhaleSettings.m) and modify the directories `tpwsDir` and `ltsaDir` corresponding to your folder location:

```bash
17 tpwsDir = 'E:\detEditexamples\Spermwhale_Test_Set'; % identify  folder containing TPWS files

23 ltsaDir = 'E:\detEditexamples\Spermwhale_Test_Set\LTSA'; % identify folder containing ltsa files (.ltsa)
% REQUIRED to run mkLTSAsessions.m
```

Then invoke the interface as follows:
```bash
> detEdit(@spermwhaleSettings)



