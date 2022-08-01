All pipeline described below were run in R version 4.2.0


## **Step 1**
Processing network data.

Use R script [1.Processing_networks_deep_sequencing_cluster_v7.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/OSG/1.Processing_networks_deep_sequencing_cluster_v7.R).

In this script, we processed the simulated networks to obtain a phylogenetic tree. We sampled sequences from the past 5 years from individuals conditional on be active (alive), diagnosed and not on antiretroviral treatment at time of sampling. We sampled 10 viruses from each individual at the time of sampling to mimic deep-sequencing analysis.

In this script, we also estimated the infector probabilities (see [Vol and Frost, 2013](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3868546/)) for each pair with maximum height of 5 years in a true phylogenetic tree containing only one sequence per individual. We named this tree as consensus tree.
True phylogenetic tree refers to the tree obtained with the program VirusTreeSimulator.   


## **Step 2**

Use script [2.Simulate_sequence_alignments_deep_sequencing_v4.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/Imperial_cluster/2.Simulate_sequence_alignments_deep_sequencing_v4.R).



## **Step 3**

## **Step 4**

## **Step 5**

## **Step 6**

## **Step 7**