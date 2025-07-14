### Steps Philosophy and Example Data
Some important things to note when starting out. First, the package is structured by segmenting related parts into "steps" (1 step per file), such as Step 1: Make Cluster Lists, Step 2: Make Correlation Network, etc. We generally choose to separate after we create data that may be helpful for a biologist to analyze, i.e. after the Correlation Network because a biologist may want to view that data. Please keep this in mind if you add functions to the package. The package contains examples of all this data along with some intermediate steps. They can be viewed as long as the package is installed (either directly or with devtools::document()). You can see all example data by clicking global environment -> package::cccn.cfn.tools in the _Environments_ tab. 
<img width="549" height="389" alt="2025-07-14_13-31" src="https://github.com/user-attachments/assets/73b732d3-cc04-4d5f-98cc-1586f80e62d4" /> 
<br>

All example data starts with "ex." Everything else is a function. You can view any of these by running the view command in your R console, such as:
> View(ex.ptmtable) <br>
