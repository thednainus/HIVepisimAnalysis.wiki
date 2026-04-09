All pipeline described below were run in R version 4.2.0


## **Step 1: Processing transmission networks**
Processing network data.

Use R script [1.Processing_networks_deep_sequencing_cluster.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/1.Processing_networks_deep_sequencing_cluster_v7.R).

In this script, we processed the simulated networks to obtain a phylogenetic tree using the program [VirusTreeSimulator](https://github.com/PangeaHIV/VirusTreeSimulator). We sampled sequences from the past 5 years from individuals conditional on be active (alive), diagnosed and not on antiretroviral treatment at time of sampling. We sampled 10 viruses from each individual at the time of sampling to mimic deep-sequencing analysis.

In this script, we also estimated the infector probabilities (see [Volz and Frost, 2013](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3868546/)) for each pair with maximum height of 5 years in a true phylogenetic tree containing only one sequence per individual. We named this tree as consensus tree. Note that this step using consensus tree was done to filter tree by value of infector probability (see [Nascimento et al. 2024](https://journals.lww.com/aidsonline/fulltext/2024/05010/assessing_transmission_attribution_risk_from.9.aspx)).
True phylogenetic tree refers to the tree obtained with the program [VirusTreeSimulator](https://github.com/PangeaHIV/VirusTreeSimulator).   


## **Step 2: Simulate sequencing alignments**

Use script [2.Simulate_sequence_alignments_deep_sequencing.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/2.Simulate_sequence_alignments_deep_sequencing_v4_mod.R).

In this script, we used a infector probability (W) threshold of 0.8 and 0.01 to filter our results. For more details on infector probabilities (see [Volz and Frost, 2013](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3868546/)). We used this threshold to choose the pairs in the phylogenetic tree we would analyse with [phyloscanner](https://github.com/BDI-pathogens/phyloscanner). We did this filtering because analysing all pairs in a phylogenetic tree is very computational intensive and required more storage space than we had available at the time. 
This became very hard to analyse in the cluster as we have a limit size to save our data. Applying a threshold to chose the potential transmission pairs to analyse with phyloscanner significantly reduced the time and amount of data generated when analysing several replicates.

We used the program [Seq-Gen](http://tree.bio.ed.ac.uk/software/seqgen/) to simulate genetic sequence alignments based on a given phylogenetic tree.


## **Step 3: Simulate Illumina reads**

Use script [3.Simulate_Illumina_reads.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/3.Simulate_Illumina_reads_v4.R).

We used this script to simulate Illumina reads based on sequence alignments generated in [Step 2](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-2-simulate-sequencing-alignments). 
We simulated Illumina reads using the program [ART Illumina](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/index.cfm).

## **Step 4: Mapping Illumina reads to reference sequence**

Use script [4.Map_reads_shiver.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/4.Map_reads_shiver_v4.R).

We used this script to map Illumina reads to a reference HIV genomic sequence using the program [SHIVER](https://github.com/ChrisHIV/shiver).
We used a reference genome for subtype B [GenBank accession number K03455](https://www.ncbi.nlm.nih.gov/nuccore/K03455) to save on computation time as this a simulated setting and the gain by using a de-novo reference sequence is minimum. 

## **Step 5: Create csv file to run phyloscanner**

Use script [5.Prepare_for_phyloscanner.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/5.Prepare_for_phyloscanner_v4.R).

This is a script to create a file names "BamsRefsAndIDs.csv" to run [phyloscanner](https://github.com/BDI-pathogens/phyloscanner). Phyloscanner requires a csv file containing the names of the bam file, fasta file and ID name. See phyloscanner manual for more details. 


## **Step 6: Run phyloscanner part 1**

Use script [6.Run_phyloscanner_read_alignments.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/6.Run_phyloscanner_read_alignments_v7_340window.R).

The first part of our phyloscanner analyses consistes in getting the mapped reads and split into sequence alignments by window size. In this part, we do not ask phyloscanner to generate phylogenetic trees. This step can potentially be computationally intensive. Because we analysed multiple replicates, we decided to estimate trees using the program [IQ-TREE](http://www.iqtree.org/) in a separate [step](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-7-estimate-phylogenetic-trees). 


## **Step 7: Estimate phylogenetic trees**

Use script [7.Estimate_trees_reads_IQTREE.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/7.Estimate_trees_reads_IQTREE_v2.R).
In this step we used the program [IQ-TREE](https://iqtree.github.io/) to estimate a phylogenetic tree for each sequence alignment generated in [step 6](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-6-run-phyloscanner-part-1).


## **Step 8: Run phyloscanner part 2**

Use script [8.Run_phyloscanner_part2.R](https://github.com/thednainus/HIVepisimAnalysis/blob/main/Analyses/deep_sequencing/8.Run_phyloscanner_part2_v4.R).
This scripts runs the last part of phyloscanner analysis to identify transmission pairs.