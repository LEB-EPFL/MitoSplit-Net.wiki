For the sake of clarity, the final version of each file in this repository includes only essential approaches that help to understand the evolution of the project. Here, we report some other strategies that didn't work:


**Input channel** 
* Local contrast enhancement with Contrast Limited Adaptive Histogram Equalization (CLAHE).
* Data augmentation: mirror, rotate, crop, resize, add noise, elastic transform

**Output channel**
* Replacing regions of interest (ROIs) included in the original GT for gaussian disks with a maximum intensity
  * equal to 1.
  * scaled by the mean intensity per ROI.
  * normalized by the minimum and maximum values per frame.
* Temporal median filter applied to each frame:
  1. Calculate max intensity per image, resulting in a signal of event score over time.
  2. Apply a median filter to the event score signal.
  3. Perform Multi Otsu thresholding of the signal obtained in 2. This generates two thresholds that divides the event score signal in three classes of low, medium and high probability of containing a events of interest.
  4. Using the lowest threshold calculated in the previous step, binarize the event score signal. 
  5. If a frame is mapped to zero in the binary output, remove all the ROIs contained in it.
* Data augmentation: same as input channel