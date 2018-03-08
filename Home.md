Welcome to the EEGLABtutorials2018 wiki!

# General introduction
This is a hands-on workshop and does not cover the theory or philosophy of different approaches to analysing EEG. Most of the learning materials are already available online (e.g. https://sccn.ucsd.edu/wiki/Online_EEGLAB_Workshop) and I will direct you to these for each workshop. During the workshops we will focus on two things: (1) addressing conceptual or practical problems you are having in using EEGLAB, (2) creating batch processing scripts that are generic enough to be used for any study (with a bit of tweaking).

To get the most out of these workshops, you can bring a laptop and a single EEG dataset to process. You will need the following installing; please follow the instructions on the respective webpages for each:
### Essential
1. Matlab (ideally version 2014a or greater) - requires a license, e.g. University institutional license. Follow the instructions from your University computing service for this.
2. EEGLAB: https://sccn.ucsd.edu/eeglab/download.php

### Optional
3. Fieldtrip: http://www.fieldtriptoolbox.org/download
4. SPM, if you wish to learn to convert data to SPM for statistical analysis: http://www.fil.ion.ucl.ac.uk/spm/software/spm12/
5. SASICA plugin for EEGLAB: https://github.com/dnacombo/SASICA


If you don't have your own dataset, one is provided here, which I will use during the workshops: https://drive.google.com/drive/folders/14DteCLYmquqHfPzl_XZ4kmFTn4sm0xRp?usp=sharing

If you don't have a laptop you can bring, but can analyse data on a desktop PC, you can practice the analysis steps discussed between each workshop.

# Workshop plan

**WS1**. Orientation to the course and software; setup instructions; conversion of raw EEG data to EEGLAB format.

**WS2**. Preprocessing steps in EEGLAB: from raw data up to the preparation of clean epochs (suitable for further ERP, frequency and time-frequency analysis)

**WS3**. Use of further external functions/plugins: Fieldtrip for semi-automated artefact rejection, SASICA for semi-automated ICA artefact rejection, Fieldtrip for frequency analysis.

**WS4**. Export of data for statistical analysis (including conversion to SPM format). Introduction to statistical analysis using Fieldtrip and SPM.


Further information will appear here as the workshops progress:

# WORKSHOP 1 (16th Feb 2018)

**Preparation** for this workshop: 
1. Install Matlab and EEGLAB.
2. To check that EEGLAB meets your needs, first read: https://sccn.ucsd.edu/wiki/Getting_Started and watch **Chapter 1 only** of https://sccn.ucsd.edu/eeglab/Online_EEGLAB_Workshop/EEGLAB12_overview.html and email me any questions arising from this so that I know what basics to cover in the workshop. Please also email me to let me know what format of EEG data you plan to import into EEGLAB (only if you want me to provide that capability in a batch script).

**Content** of this workshop:
1. Orientation to the workshops; questions and problems arising from the preparation steps above.
2. Conversion of EEG data from various (raw) formats to EEGLAB .set files, and an opportunity to work through any problems with this process. We will make any necessary modifications to a generic script for batch conversion of a variety of formats.
3. Introduction to preprocessing steps for EEG data (to be covered in detail in Workshop 2) and discussion of the needs of the group.

**Homework**: 
1. Practice data conversion using the EEGLAB GUI
2. Test out the batch script for data importing; record and report back any problems.
3. In preparation for next workshop: Watch Chapter 2 and Chapter 4 of https://sccn.ucsd.edu/eeglab/Online_EEGLAB_Workshop/EEGLAB12_overview.html. Then, familiarise yourself with Chapters 1 to 5 of the online tutorial at https://sccn.ucsd.edu/wiki/I.Single_subject_data_processing_tutorial and write down any questions for the next workshop. The most important thing for now is to understand why certain operations are done; then implementing them is straightforward and we will go through this next week.

# WORKSHOP 2 (23rd Feb 2018)

**Preparation** for this workshop: 
1. Update all the code (some functions you already have are now updated, and some are completely new). You may want to keep your old version of SCRIPT_eeglab_analysis (and maybe other functions) if you made changes.
2. See last week's homework.
3. Optional: Install Fieldtrip (will use more next week).

**Content** of this workshop:
1. Revision of last week's workshop
2. Questions and problems arising from the preparation steps above, including homework activities.
3. Preprocessing steps for EEG data (see new function: eeglab_preprocess.m)

**Homework**: 
1. Beginners: Practice preprocessing using the EEGLAB GUI
2. Advanced users: Test out the batch script for preprocessing on your own data.
3. Revisit materials from last week's homework (hopefully will make more sense now!): Chapters 1 to 5 of the online tutorial at https://sccn.ucsd.edu/wiki/I.Single_subject_data_processing_tutorial.

# WORKSHOP 3 (2nd Mar 2018)

**Preparation** for this workshop: 
1. Install Fieldtrip and SASICA (links at top of this page)
2. See last week's homework.
3. Have a look at SASICA: http://linkinghub.elsevier.com/retrieve/pii/S0165-0270(15)00092-8

**Content** of this workshop:
1. Revision of last week's workshop
2. Questions and problems arising from the preprocessing, including homework activities.
3. Artefact rejection using EEGLAB and Fieldtrip
4. Artefact correction using ICA and SASICA.
5. Frequency analysis with EEGLAB and Fieldtrip
6. Data visualisation with EEGLAB.

**Homework**: 
1. Practice steps from this workshop.
2. Read about data exporting 
3. Read about statistics using EEGLAB, Fieldtrip and SPM.

# WORKSHOP 4 (9th Mar 2018)

**Preparation** for this workshop: See last week's homework.

**Content** of this workshop:
1. Revision of last week's workshop
2. Questions and problems regarding artefact removal/correction.
3. Code updates, e.g. new folders for each analysis step
4. Frequency analysis with EEGLAB and Fieldtrip
5. Exporting to Fieldtrip and SPM

**Homework**: 
1. Watch: http://www.fieldtriptoolbox.org/tutorial/timefrequencyanalysis#introduction, or for a more detailed explanation of the spectral leakage problem try the same presentation at https://www.youtube.com/watch?v=QLvsa1r1Voc
2. Enjoy!