In this tutorial, I will demonstrate how to create a new analysis from SORTIE output files.

Here are some things to understand before we get started. The **.gitignore** file in the repository is set to ignore the following extensions: .Rproj.user, .Rhistory, .RData, .out, .log, .synctex.gz, -concordance.tex, *-0*.pdf -- This means that the only things that will be committed and uploaded will be your final products, e.g., your production PDF, your .Rnw file, and any summary CSVs. The file structure will be intact, but the output files that you place, and all auxillary files will be ignored. In practice, this means that for each computer you work on, you'll need to put the .out files back in the folder structure if you want to re-analyze.

# Step 1: Copy an old .Rnw file

This is the easiest way to get started. Pick a folder name and make a duplicate from the last .Rnw file that was generated. I'll go through each chunk of the .Rnw file below so that you can see how it's structured and how to modify it without breaking the code.

```\documentclass{article}

\begin{document}
\SweaveOpts{concordance=TRUE}

\title{Addding Seedling Allometry Values}
\author{Samantha L. Davis}

\maketitle

\section{Summary}
This run is the first run in November. I kept the reduction of seed/ling mortality from the 103015 run, and added in a different allometric parameter for seedlings. The parameter is the slope of the relationship between diam10 and seedling height. The default parameter that the original program set was 0.03, when I ran ours, I actually found a value of about 0.22 across species. It didn't vary enough (plus or minus 0.02) for me to think that the differences were appreciable. That is the only change in this run.
```