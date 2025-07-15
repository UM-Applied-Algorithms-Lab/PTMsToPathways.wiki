### Overview
Each page will begin with a section on what files they cover. This wiki will only cover things in the CCCN_CFN_Tools/R folder.
* MakeClusterList.R
<br>

### Objective
The objective of the MakeClusterList function is to take a ptmtable as input, and output both a Spearman correlation matrix of PTMs x PTMs and  3 lists of clusters.
<br>

### Packages
Often, we need to perform a complex operation, but instead of having to code it ourselves, a way to do it has already been created by another person. This is what is commonly referred to as a dependency, library, or in R's case, a package. Note that you don't need to know exactly how a package works in order to use it. The packages MakeClusterList uses are:
* [Rtsne](https://www.rdocumentation.org/packages/Rtsne/versions/0.17/topics/Rtsne) Allows us to perform T-SNE (t-Distributed Stochastic Neighbor Embedding)
* [Vegan](https://www.rdocumentation.org/packages/vegan/versions/2.7-1) We use this for plotting and analyzing graphs
* [plyr](https://www.rdocumentation.org/packages/plyr/versions/1.8.9) A package we will
With the exception of plyr, Rtsne and Vegan are only used in the MCL. However, plyr is used throughout our package. 
<br>

### The PTMtable
<br>

### Creating a Correlation Matrix
<br>

### Euclidian, Spearman, SED
<br>

### Creating Clusters
<br>
