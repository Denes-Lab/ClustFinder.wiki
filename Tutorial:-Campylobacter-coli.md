This tutorial will guide you through the process of using ClustFinder with a test dataset (Campylobacter coli).


# Prerequisites
Before you start, make sure you have the following:
1. Installed ClustFinder following the instructions in the README.
1. Input file containing the pairwise comparisons with genetic distances ()
* one pairwise comparison per line
* make sure it is in tab-separated format, with the first column containing the first isolate name, second column containing the second isolate name, and third column containing the distance
* should not have a header row
* it must have an empty line at the bottom
1. user-defined category file (source.tsv)
* make sure it is in tab-separated format, with the first column containing isolate name, and second column containing the category for that isolate
* should be in the same directory where you are running clustfinder.sh 



# Running ClustFinder
Once your data is prepared, you can run ClustFinder. Here's the basic command:
> bash clustfinder.sh -s <source> -n <minimum number>  pairwise_distance.tsv <SNP>
	
If you do not need to filter the clusters by isolate source or number, just run the command:
> bash clustfinder.sh pairwise_distance.tsv <SNP>  

In these commands, replace pairwise_distance.tsv with the path to your input data, <source> with your defined category like source and <minimum number> with the minimum number of isolates belonging to that category. 

ClustFinder description/workflow
The script starts by separating the pairwise comparisons based on the distance according to the provided threshold. For each pairwise comparison with a distance below the threshold, the script searches for an existing cluster containing either of the two genomes. If there is a match, that pairwise comparison is added to the existing cluster. If there is no match, a new cluster is created. Clusters are named by incrementing the cluster number variable. Next, the script finds any clusters that contain overlapping genomes and merges those clusters. Subsequently, the script checks to make sure that each cluster contains pairwise comparisons for each genome pair. Missing pairwise comparisons are found in one of initially created files and added to the appropriate cluster. The final output includes a tsv of the pairwise comparisons and distances for each cluster, a tsv that lists each genome and what cluster it was assigned to, and a statistics file.

III: Here, we present a previously published research study from our group- Campylobacter coli, each consisted of pairwise SNP distances (determined using KSNP3). 

A total of 921 clinical and non-clinical isolates with an input SNP threshold of ≤5 were used for cluster detection. The clustering tool provided a total of 104 clusters out of which only three clusters were identified based on the criteria of the source category. 
The command used to run clustfinder with this dataset:

	 bash clustfinder.sh -s clinical -n 4 coli_ksnp_core_dist-pair.tsv 5	
Here we used a distance threshold of ≤5 SNPs and filtered the clusters to only include those with ≥3 clinical isolates


# Interpreting the Output
After ClustFinder finishes running, it will write its output to the directory you specified. 
Results- The clustering tool identified a total of 104 clusters, three of those remained after filtering. 

# Troubleshooting
If you encounter issues, first check the error message in the console. If you can't resolve your issue, please submit an issue on GitHub.
