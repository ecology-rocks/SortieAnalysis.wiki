In this tutorial, I will demonstrate how to create a new analysis from SORTIE output files.

Here are some things to understand before we get started. The **.gitignore** file in the repository is set to ignore the following extensions: .Rproj.user, .Rhistory, .RData, .out, .log, .synctex.gz, -concordance.tex, *-0*.pdf -- This means that the only things that will be committed and uploaded will be your final products, e.g., your production PDF, your .Rnw file, and any summary CSVs. The file structure will be intact, but the output files that you place, and all auxillary files will be ignored. In practice, this means that for each computer you work on, you'll need to put the .out files back in the folder structure if you want to re-analyze.

# Step 1: Copy an old .Rnw file

This is the easiest way to get started. Pick a folder name and make a duplicate from the last .Rnw file that was generated. I'll go through each chunk of the .Rnw file below so that you can see how it's structured and how to modify it without breaking the code.

# Step 2: Change the author, title, summary
## Code Chunk 1 (111015-SdlAllo.Rnw)

```\documentclass{article}

\begin{document}
\SweaveOpts{concordance=TRUE}

\title{Addding Seedling Allometry Values}
\author{Samantha L. Davis}

\maketitle

\section{Summary}
This run is the first run in November. I kept the reduction of seed/ling ...
```

The chunk above is the introductory stuff for the .Rnw file. You can change the title, author, section title, and text below that. You should leave `\documentclass`, `\begin{document}` and `\SweaveOpts` alone. I use the summary text to briefly describe what I was trying to accomplish in that run and if I saw anything unusual. The dates should always match the ouput dates in SortieOutputs, or should be identified in the summary text.

# Step 3: Put Output Files In Correct Locations

To run correctly, your .Rnw script needs to be able to find the output files. Now is the time when you should put the output files in their correct locations. If you're downloading from SortieOutputs, copy/paste those output files into the correct location, or be ready to modify the code to point it to the correct location. By default, I've been storing output files in the following location: **SortieAnalysis/MMDDYY-Keyword/RUNNAME (orig, a, b, etc)/** -- in each run folder, there is also a **means** folder that I create to store the summary files. Let's look at the code that supports this structure:

## Code Chunk 2: Setup
```
<<echo=FALSE>>=
## load library
library(SortieIO)
library(outliers)
library(disperseR)

parName <- "SdlAllo"
filelocs <- c("outfiles/orig")
filemeans <- paste(filelocs, "/means", sep="")
charname <- c("SdlAbsDen", "SaplAbsDen", "AdultAbsBA", "AdultAbsDen")
@
```

Now, the first line just says not to print out the following code. It also starts the R-code section. .Rnw files place any R code between `<<>>=` and `@` -- additionally, options can be placed in the `<<>>` section. Between those brackets, you see additional R-code. You'll need to be sure that the three libraries I load in the code above are installed already on your machine. You can install those packages with the following code:

```
install.packages('devtools', 'outliers')
install_github('ecology-rocks/disperseR')
install_github('ecology-rocks/SortieIO')
```

The rest of the code establishes variables that will be used throughout. **parName** is the keyword for your run. Generally, it should match the folder/file names.

**filelocs** and **filemeans** are where the program will find your output files, and where it should put your summary CSV files, respectively. Finally, **charname** is a case/spelling specific description of the data that you want. Those four types of data are currently the only ones available from SORTIE-ND summary files. 