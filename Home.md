# Motor Threshold Estimation

## Background
As shown in the following diagram, an electric field is induced perpendicularly to the magnetic field. Flow of current in a magnetic coil and induced current in brain tissue are shown in this diagram. An electric field is induced perpendicular to the magnetic field in the coil. An electrode is placed over the cortex of the M1 muscle, and a magnetic coil is placed on the target muscle, the abductor pollicis brevis (APB) and first dorsal interosseus (FDI). For the FDI and APB muscles, MEP responses are detected with channels Ch1 and Ch2.

[[https://github.com/Lin-Brain-Lab/TMS-fMRI/blob/main/images/images/mt_demo.jpg|alt=octocat]]



The demonstration will show how to get the resting motor threshold on FDI muscles.

## Preparation
1. create a new project on BrainSights
> To view the stimulation effects in real time, we need to create a new BrainSights project. Create a new empty project and load the freesurfer reconstructed brain images of the individual to define the stimulation site for the individual T1 images. In the absence of anatomical images for the subject, create a new MNI head project and load BrainSights' default images. 

[[https://github.com/Lin-Brain-Lab/TMS-fMRI/blob/main/images/images/BrainSight_project.png|alt=octocat]]

> Create a new session and select IOBox. Now you'll see two traces of EMG responses. As we usually only record from one paired channel, uncheck the one that won't record.

[[https://github.com/Lin-Brain-Lab/TMS-fMRI/blob/main/images/images/BrainSight_session.png|alt=octocat]]

2. Download [TMS Motor Threshold Assessment Tool (MTAT 2.0)](https://www.clinicalresearcher.org/software.htm). It provides a procedure using the Maximum-Likelihood strategy for estimating motor thresholds.


