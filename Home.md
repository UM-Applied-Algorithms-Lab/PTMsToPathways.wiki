### Welcome to the CCCN_CFN_Tools wiki!
This wiki is meant to be the first step for anyone who intends to develop the CCCN_CFN_Tools R package, especially if they have minimal (or no) understanding of the R programming language and/or is not a dedicated biologist. As such, this wiki aims to provide a detailed explanation for both the biological processes this package works with and the corresponding technical processes we currently take (as of 2025) to obtain the desired data. Note that this is mainly written with Applied Algorithms employees in mind, so some information (such as suggested git and coding practices) may not be helpful for solo developers.  
<br>

### Helpful Sources
Links you will likely be re-visiting these links multiple times during your development process as they contain extremely useful information for understanding elements of this project.
* [Mark's Paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010690): The biology paper the science for these tools comes from. 
* [Git Resources](https://github.com/UM-Applied-Algorithms-Lab/Institutional-Memory/wiki/Git#resources-for-learning-git): Contains information on how to use Git and Github (required). 
* [Hellgate](https://github.com/UM-Applied-Algorithms-Lab/Institutional-Memory/wiki/Hellgate-Cluster): May also be helpful for you, please ask your employer for more information.
* [R Textbook](https://r-pkgs.org): Good if you're new to R. We've taken a few things from this textbook, such creating a website and package.
* [Howard](https://media.discordapp.net/attachments/1286468458829053993/1394369586299932732/IMG_7013.jpg?ex=68768f5f&is=68753ddf&hm=fb2a2891f8060f724849182e3fa6840dfd4d6b9f42d8dd62087dbf9c808f0f2c&=&format=webp&width=1053&height=790): For moral support.
<br>

### Getting Ready
Copying the steps from Readme.md will not allow to edit the package directly. To work on the package, you first need to clone from the github repository by running:
> git clone https://github.com/UM-Applied-Algorithms-Lab/CCCN_CFN_Tools <br>

This will create a local version of your package. The _Helpful Sources_ section has some tutorials on git, so it is recommended to watch those before making changes to the package, as this wiki will not cover that topic. Next, _you will need to open a new R console_. This can be done with the command 
`R` in your terminal
Or, if you have _R Studio_, the console there is an R console by default. This console will allow you to run R commands and functions included in the package. Now, in the R console, change your working directory (It must be in the CCCN_CFN_Tools directory) and install the package devtools, which is required to document the package:
> setwd("CCCN_CFN_Tools") <br>
> install.packages("devtools") <br>

You can now make changes to the code. However, changing your copy of the code will not affect the package itself. To load your copy of the code as a package, run this command in your R console:
> devtools::document() <br>

Note if you want to test how your _package_ works, you will need to run devtools::document() after every change. If you are just testing code, you should _source_ whatever function are testing to the global enviroment, then run it on the R console (More on this later). 

<br>

### Steps Philosophy and Example Data
Some important things to note when starting out. First, the package is structured by segmenting related parts into "steps" (1 step per file), such as Step 1: Make Cluster Lists, Step 2: Make Correlation Network, etc. We generally choose to separate after we create data that may be helpful for a biologist to analyze, i.e. after the Correlation Network because a biologist may want to view that data. Please keep this in mind if you add functions to the package. The package contains examples of all this data along with some intermediate steps. They can be viewed as long as the package is installed (either directly or with devtools::document()). You can see all example data by clicking global environment -> package::cccn.cfn.tools in the _Environments_ tab. 
<img width="549" height="389" alt="2025-07-14_13-31" src="https://github.com/user-attachments/assets/73b732d3-cc04-4d5f-98cc-1586f80e62d4" /> 
<br>

All example data starts with "ex." Everything else is a function. You can view any of these by running the view command in your R console, such as:
> View(ex.ptmtable) <br>
<br>

Good luck!