## Behavior Over Time
So far, our simulation data has been only for the year 2012. By exanding our available datasets to include the years 2015 and 2018, we are able to test the behavior of our model across multiple years of IceTop data.

## Composition
Preliminary work is currently being done to investigate the effectiveness of predicting composition.

## Execution on Data
We have yet to extract datasets from real IceTop data and analyze our models' performances on it.

## Fixed Values for Maximum/Minimum Charge/Time
For data preprocessing, heuristic values have been chosen to represent the maximum/minimum charge and time. Currently, these values are set to the maximums and minimums across our entire simulation dataset. There is work to be done analyzing histograms of real data to determine the best heuristic values.

## Multiparameter Reconstructions
The framework is in place, but little has been done to research the effect of building a model to predict multiple parameters, such as energy, core position, and direction, instead of just one.

## Sensitivity to Random Seed
To separate our data into a training dataset and an assessment dataset, an arbitrary fixed-seed random cut is applied to separate 10% of the data for assessment. Little analysis has been done to check if our assessment dataset given by this seed is truly representative of our training dataset.

## Snow Depth
While it does not snow much at the South Pole, the strong winds are capable of carrying snow. One of the factors that most impacts the IceTop detectors is the depth of the snow on top of each detector. By extracting and utilizing snow depth, combined with [multiple years of data](#behavior-over-time), we hope that our models' capabilities can be significantly heightened.

## Uncontained Events
We have saved, for every event, whether it is "contained" in the detector. This *roughly* means that the core of the shower is towards the center of the detector array. There is value in having a model that is good at reconstructing uncontained events, but no work towards this has been done.