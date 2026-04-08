# Simulations of intra-host evolution

I used program [VirusTreeSimulator](https://github.com/PangeaHIV/VirusTreeSimulator) to get a transmission matrix and convert to a phylogenetic tree.
The transmission matrix is an output of running network simulations using HIVepisim.

To bring the help menu from VirusTreeSimulator, you can type in terminal (if using a mac OS or Linux).

```bash
java -jar out/artifacts/VirusTreeSimulator_jar/VirusTreeSimulator.jar
```

I will initially use the following options:

-demoModel = **constant**

-N0 The effective population size at time zero (used in all models) = **set to the initial number of infected individuals**

For input file examples see [here](https://github.com/PangeaHIV/VirusTreeSimulator/tree/master/examples)

# Usage
```bash
java -jar out/artifacts/VirusTreeSimulator_jar/VirusTreeSimulator.jar java -demoModel Constant -N0 1 inf.csv sample.csv results
```