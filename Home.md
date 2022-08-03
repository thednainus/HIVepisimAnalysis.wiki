Here I described the steps I used to analyse the simulated network data to understand whether we could identify transmission pairs using consensus sequences and deep-sequencing analysis.

I simulated transmission networks using the R package [HIVepisim](https://github.com/thednainus/HIVepisim). For more details on this package see the [wiki](https://github.com/thednainus/HIVepisim/wiki).  


* [**Consensus sequences**](https://github.com/thednainus/HIVepisimAnalysis/wiki/Consensus-sequences)
  - [Step 1: Processing network data](https://github.com/thednainus/HIVepisimAnalysis/wiki/Consensus-sequences#step-1)

* [**Deep-sequencing**](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis)
  - [Step 1: Processing network data](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-1)
  - [Step 2: Simulate genetic sequence alignments](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-2)
  - [Step 3: Simulate Illumina reads](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-3)
  - [Step 4: Map Illumina reads](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-4)
  - [Step 5: Prepare data to run phyloscanner](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-5)
  - [Step 6: Run phyloscanner part 1](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-6)
  - [Step 7: Estimate phylogenetic trees](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-7)
  - [Step 8: Run phyloscanner part 2](https://github.com/thednainus/HIVepisimAnalysis/wiki/Deep-sequencing-analysis#step-8)


***

***


**VERSION OF PROGRAMS**

We used [R](https://www.r-project.org/) version 4.2.0 in all our simulations and plots.

To run the pipeline to we used the following programs:

**Consensus sequences or deep-sequencing analysis:**

[VirusTreeSimulator](https://github.com/PangeaHIV/VirusTreeSimulator): We used this program to convert a transmission matrix with information of who transmitted to whom into a phylogenetic tree. For more information see [Ratmann et al. 2016](https://academic.oup.com/mbe/article/34/1/185/2670195).

[Seq-Gen](http://tree.bio.ed.ac.uk/software/seqgen/) version 1.3.4: This program simulates a sequence alignment based on a phylogenetic tree. For more details see [Rambaut and Grass, 1997](https://academic.oup.com/bioinformatics/article/13/3/235/423110).

[IQ-TREE](iqtree.org) version 2.1.2. We used this program to estimate phylogenetic trees. For more details see [Minh et al. 2020](https://academic.oup.com/mbe/article/37/5/1530/5721363?login=false).

**Deep-sequencing analysis only:**

[ART Illumina](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/index.cfm) version 2.5.8: This program simulates Illumina reads based on a sequence fasta file. For more details see [Huang et al. 2011](https://academic.oup.com/bioinformatics/article/28/4/593/213322?login=false).

[SHIVER](https://github.com/ChrisHIV/shiver): This program maps Illumina reads to reference genomic sequence. For more details see [Wymant et al. 2018](https://academic.oup.com/ve/article/4/1/vey007/4999822?login=false).

[Phyloscanner](https://github.com/BDI-pathogens/phyloscanner): We used this program to estimate transmission pairs using deep-sequencing and phyloegentic trees. For more details see [Wymant et al. 2017](https://academic.oup.com/mbe/article/35/3/719/4653772?login=false).




