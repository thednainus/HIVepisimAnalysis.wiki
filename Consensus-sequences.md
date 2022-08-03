All pipeline described below were run in R version 4.2.0


## **Step 1**
Processing network data.

Use R script [1.Processing_networks_cluster_v10.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/consensus_sequences/1.Processing_networks_cluster_v10.R).

In this script, we processed the simulated networks to obtain a phylogenetic tree using the program [VirusTreeSimulator](https://github.com/PangeaHIV/VirusTreeSimulator). We sampled sequences from the past 15 years by implementing two sampling strategy. 
In the first strategy, we used function [sampleIDs](https://github.com/thednainus/HIVepisimAnalysis/blob/main/R/sampling_utils.R#L62) and sampled individuals conditional on be active (alive), diagnosed and not on antiretroviral treatment at time of sampling. 
In the second strategy, we used function [sampleIDs2](https://github.com/thednainus/HIVepisimAnalysis/blob/main/R/sampling_utils.R#L188) and sampled individuals conditional on be active (alive) and diagnosed independent of being on antiretroviral treatment at time of sampling.
Only one sequences per individual was used to estimate a tree of consensuses sequences. We also refer to this tree as the "true tree".

We also estimated the infector probabilities (see [Vol and Frost, 2013](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3868546/)) for each pair in the "true tree". True phylogenetic tree refers to the tree obtained with the program [VirusTreeSimulator](https://github.com/PangeaHIV/VirusTreeSimulator).   


## **Step 2**




## **Step 3**






