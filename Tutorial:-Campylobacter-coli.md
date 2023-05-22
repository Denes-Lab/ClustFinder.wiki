This tutorial will guide you through the process of using ClustFinder with a test dataset (Campylobacter coli).
This dataset consists of 921 clinical and non-clinical isolates, and a SNP threshold of ≤5 will be used for cluster detection. 


# ClustFinder description/workflow
The script starts by separating the pairwise comparisons based on the distance according to the provided threshold. For each pairwise comparison with a distance below the threshold, the script searches for an existing cluster containing either of the two genomes. If there is a match, that pairwise comparison is added to the existing cluster. If there is no match, a new cluster is created. Clusters are named by incrementing the cluster number variable. Next, the script finds any clusters that contain overlapping genomes and merges those clusters. Subsequently, the script checks to make sure that each cluster contains pairwise comparisons for each genome pair. Missing pairwise comparisons are found in one of initially created files and added to the appropriate cluster. The final output includes a tsv of the pairwise comparisons and distances for each cluster, a tsv that lists each genome and what cluster it was assigned to, and a statistics file.


# Prerequisites
Before you start, make sure you have done the following:
* Installed ClustFinder following the [instructions in the README](https://github.com/Denes-Lab/ClustFinder#installation).


# Setup
## Create a directory for the analysis
```
mkdir clustfinder-campy-coli
```
```
cd clustfinder-campy-coli/
```

## Move input files into the directory
You will need two input files:
* **Input file containing the pairwise comparisons with genetic distances (coli_ksnp-core-dist-pair.tsv)**
  * one pairwise comparison per line
  * make sure it is in tab-separated format (TSV), with the first column containing the first isolate name, second column containing the second isolate name, and third column containing the distance
  * should not have a header row
  * it must have an empty line at the bottom

* **user-defined category file for filtering (coli_sources.tsv)**
  * make sure it is in tab-separated format, with the first column containing isolate name, and second column containing the category for that isolate
  * It can be anything (e.g., source, location, sampling time, etc.) based on your requirements
  * should be in the same directory where you are running clustfinder.sh 

Copy the two input files from the ClustFinder directory
```
cp path/to/ClustFinder/test-datasets/campylobacter-coli/coli_ksnp-core-dist-pair.tsv path/to/ClustFinder/test-datasets/campylobacter-coli/coli_sources.tsv .
```

Alternatively, download the input files [here](https://github.com/Denes-Lab/ClustFinder/tree/9b36aa59bef78e26ba630671cec8821971f95b4f/test-datasets/campylobacter-coli) and move them to `clustfinder-campy-coli/`


# Running ClustFinder
Once your data is prepared, you can run ClustFinder. Here's the command format:
```
bash PATH/TO/ClusterFinder/clustfinder.sh [-s <CATEGORY>] [-n <MIN-NUMBER-FROM-CATEGORY>] <INPUT-PAIRWISE-FILE.tsv> <DISTANCE-THRESHOLD>
```
	


In the command, replace:  
`<INPUT-PAIRWISE-FILE.tsv>` with the path/name of your input pairwise distance file  
`<DISTANCE-THRESHOLD>` with the distance threshold  
`<CATEGORY>` name of category used for filtering clusters   
`<MIN-NUMBER-FROM-CATEGORY>` with the minimum number of isolates belonging to that category  

For this tutorial, we will use a distance threshold of ≤5 SNPs and will filter the clusters to only include those with ≥3 clinical isolates.  
The command used to run ClustFinder with this dataset:
```
bash clustfinder.sh -s clinical -n 3 coli_ksnp_core_dist-pair.tsv 5
```


# Interpreting the Output
After ClustFinder finishes running, it will write its output to the where it was run. 
The clustering tool identified a total of 104 clusters, three of those remained after filtering. 


# Troubleshooting
If you encounter issues, first check the error message in the console. If you can't resolve your issue, please submit an issue on GitHub.
