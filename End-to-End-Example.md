In addition to the DetEdit examples in [[Getting Started]], the following is an additional example showing a complete end-to-end application of _DetEdit_, from audio file to time series plots of detections.

The _DetEdit_ repository contains an audio file example for testing how to detect pulses using [Edetect](https://github.com/MarineBioAcousticsRC/DetEdit/blob/master/Edetect.m), and learn how to use the interface to obtain an annotated dataset of beaked whale echolocation click detections.

The sample audio file (`x.wav`) can be found at [Test datasets](https://drive.google.com/drive/folders/1K9qCa_tJU_i3wP88FO4EtcG3HJAYZ90-) Drive folder.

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