
### Current status


![](https://github.com/sollan/slip_detector/blob/master/intro_pic.png)

_(Validate model prediction using the GUI.
Top: a frame from original video.
Bottom: model-prediction of right hindlimb location (y-axis depth) throughout the video. 
This frame is identified as "slip" by the peak-detection algorithm, based on baseline-corrected model output.)_


In Action - Validation, the user can
- import the csv output from a DeepLabCut model (or a spreadsheets containing the same header and column structures as a DLC output file), 
- have a frame-by-frame comparison of the model-predicted bodypart location alongside the original video,
- automatically identify "slips" during the ladder rung experiment, including the number of slips, slip depths and the on- and offset of each slip,
- save the predicted slip properties as a csv file, 
- manually correct the slip detection results, including removing the false positives and adding undetected slips, and
- save the validated results as a csv file. 