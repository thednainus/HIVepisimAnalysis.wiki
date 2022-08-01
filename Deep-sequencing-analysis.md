All pipeline described below were run in R version 4.2.0
To run the pipeline to analyze deep-sequencing data, we used the programs below:

[VirusTreeSimulator](https://github.com/PangeaHIV/VirusTreeSimulator): We used this program to convert a transmission matrix with information of who transmitted to whom into a phylogenetic tree. For more information see [Ratmann et al. 2016](https://academic.oup.com/mbe/article/34/1/185/2670195).

## **Step 1**
Processing network data.

Use R script [1.Processing_networks_deep_sequencing_cluster_v7.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/OSG/1.Processing_networks_deep_sequencing_cluster_v7.R).

In this script, we processed the simulated networks to obtain a phylogenetic tree. We sampled sequences from individuals conditional on be active (alive), diagnosed and not on antiretroviral treatment at time of sampling. We sampled 10 viruses from each individual at the time of sampling to mimic deep-sequencing analysis.

In this script, we also estimated the infector probabilities (see [Vol and Frost, 2013](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3868546/)) for each pair with maximum height of 5 years in a true phylogenetic tree containing only one sequences per individual. We named this tree as consensus tree.
True phylogenetic tree refers to the tree obtained with the program VirusTreeSimulator.   



## **Step 2**

## **Step 3**

## **Step 4**

## **Step 5**

## **Step 6**

## **Step 7**