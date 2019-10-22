In addition to the DetEdit examples in [[Getting Started]], the following is an additional example showing a complete end-to-end application of _DetEdit_, from audio file to time series plots of detections.

The _DetEdit_ repository contains an audio file example for testing how to detect pulses using [Edetect](https://github.com/MarineBioAcousticsRC/DetEdit/blob/master/Edetect.m), and learn how to use the interface to obtain an annotated dataset of beaked whale echolocation click detections.

The sample audio file (`x.wav`) can be found at [Test datasets](https://drive.google.com/drive/folders/1K9qCa_tJU_i3wP88FO4EtcG3HJAYZ90-) Drive folder.

## Content

1. <a href="#S1">**`mkLtsa`**: Create LTSA file from collection of acoustic recordings</a>
1. <a href="#S2">Create TPWS files</a>
   1. <a href="#S2a">**`Edetect`**: Apply generic energy detector to detect signals from acoustic recordings</a>
   1. <a href="#S2b">**`make_TPWS`**: Provide detection times to create TPWS file</a>
1. <a href="#S4">**`mkLTSAsessions`**: Create LTSA sessions files</a>
1. <a href="#S5">**`detEdit`**: Launch DetEdit interface to annotate detections</a>
1. <a href="#S6">**`modDet`**: Clean up of TPWS files</a>
1. <a href="#S7">**`summaryParams`**: Create summary plots of annotated data</a>



:construction: Under construction! 