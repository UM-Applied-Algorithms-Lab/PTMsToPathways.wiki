### The Problem
Cells are constantly taking in information from other cells. They integrate all of this information into cell signaling networks, which we call _pathways_, which are made up of smaller cell signaling pathways, which we call Genes. These _pathways_ are triggered by post-translational modifications on one protein that causes post-translational modifications on another protein, and so on. A signal can cause a cell to grow, replicate, or undergo apoptosis (planned death). Cancer cells do not respond appropriately to these signals. They continue to grow and replicate – one of the biggest problems of the disease. Understanding how these cells hijack their own cell signaling networks is a major element of understanding cancer, as well as counteract it. 
<br><br>

### Terminology 
This is an overview of the things we work with in this project. 
* **PTM** (Post-Translational Modification) 
<br><img width="972" height="133" alt="2025-07-15_10-38" src="https://github.com/user-attachments/assets/2659f744-11e9-43b3-8c1c-953da03760e5" /><br>
A PTM from the dataset _ex.ptmtable_. PTMs are structured like _Protein + modification + Amino Acid_ The ptmtable is the starting dataset, gotten from researchers. It provides a list of PTMs and, also included in the image, various drugs. The numbers are a value that correspond to how strongly the given PTM reacts to that specific drug.  
* **Cluster and Co-Clusters** 
<br><img width="1239" height="205" alt="2025-07-15_10-23" src="https://github.com/user-attachments/assets/9ef75d83-9036-4c80-b3c0-bf4e995cf3ee" /><br>
One of the 39 clusters (circled) found from SED in _ex.clusters.list_. Clusters are either lists of PTMs or just the Protein from those PTMs that we have found to be connected (regardless, we store them as character vectors, disregard the group number for now). Know that clusters are generally in a data structure that contains other clusters, which can lead to complex nested lists. In the screenshot above, we use a data structure that sorts clusters based on the method they were found: Euclidean, Spearman, or the average (SED). Co-Clusters are specific clusters that are introduced in _Making Correlation Network_, but they are the same as normal clusters. 
* **Signal Pathway**
<br><img width="816" height="118" alt="2025-07-15_10-49" src="https://github.com/user-attachments/assets/6f71b236-6109-41a3-b83e-826f1df20e5e" /><br>
The first 3 pathways in _ex.pathways.list_ (1657 total pathways). Pathways are, as explained in the _Home_ portion, a chain reaction of protein interactions. We get all our pathway interactions from a database called _Bioplanet_, which you can read more about in _Making Pathway Crosstalk Network_. In this project, it isn't important in what order they interact, just that they do. Thus, a pathway is stored as a named list, with the name referring to the name of the pathway. 
<br>

### The Goal
We analyze `PTM -> Protein -> Pathway` in that order. This project was created to help study how the terms defined above interact with eachother. That is to say, we make observations about PTMs, then use those to make observations about their respective proteins, then use those observations to make observations about their respective pathways. Our analysis majorly consists of comparing two data structures and seeing what Proteins or PTMs they have in common. This will be elaborated on in their respective chapters, but the key takeaway is that our objective is to gather evidence that there is an interaction between two of the defined terms. <br><br>
This is the end of the introductory material, next, we will dive into how the package actually works. 

