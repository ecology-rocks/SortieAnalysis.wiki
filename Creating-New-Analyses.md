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

The rest of the code establishes variables that will be used throughout. **parName** is the keyword for your run. Generally, it should match the folder/file names. **filelocs** and **filemeans** are where the program will find your output files, and where it should put your summary CSV files, respectively. Finally, **charname** is a case/spelling specific description of the data that you want. Those four types of data are currently the only ones available from SORTIE-ND summary files. 

So, if you want to change the "default" location of the outputs and means, do it in the code above. 

# Step 3: Running the Analyses

Below, you'll find the code that does the bulk of the work. You'll see in the options that echo is FALSE so it won't print out to the PDF file, but eval is TRUE. After you run this the first time and the mean files are generated successfully, you can set eval to FALSE. That will save you some processing time. You can use the generic `?processTestPlot` in R to find out more about that function, but it handles a lot of code. If it breaks, check that your files are in the right location, named correctly, and are valid .out files. After that, you can contact me with issues if it's still not working. Generally, you shouldn't need to touch this code and you can just copy/paste between output analyses. 

One caveat is if you're setting up subplots. This code is currently designed to work with two subplots and the whole plot, which is why numsubplots=3 below. If you're adding or removing, just adjust accordingly. It should always be at least 1. The subplot id is which subplot you want to analyze. In this case, 0 is the whole plot, 1 is a small subplot, and 2 is the rest of the plot. I chose to analyze the small subplot representative of our actual data. 

You'll also notice that I overwrite store and then remove it with `rm()` at the end. I write to `store` because processTestPlot prints out diagnostics that I don't feel like seein on a day-to-day basis. If you're having issues, you might try printing the output directly to the screen.

## Code Chunk 3: Evaluation and Processing
```
<<eval=TRUE, echo=FALSE>>==
## bbbpipo
store <- processTestPlot("BBBPIPO", filelocs[1], 0,
                  charactername=charname[1],
                 writefile=paste(filemeans[1], "/BBBPIPO-SdlAbsDen.csv", sep=""),
                 numsubplots = 3, subplotid=1)

store <- processTestPlot("BBBPIPO", filelocs[1], 0,
                  charactername=charname[2],
                 writefile=paste(filemeans[1], "/BBBPIPO-SaplAbsDen.csv", sep=""),
                 numsubplots = 3, subplotid=1)

store <- processTestPlot("BBBPIPO", filelocs[1], 0,
                  charactername=charname[3],
                 writefile=paste(filemeans[1], "/BBBPIPO-AdultAbsBA.csv", sep=""),
                 numsubplots = 3, subplotid=1)

store <- processTestPlot("BBBPIPO", filelocs[1], 0,
                  charactername=charname[4],
                 writefile=paste(filemeans[1], "/BBBPIPO-AdultAbsDen.csv", sep=""),
                 numsubplots = 3, subplotid=1)
... etc etc
rm('store')
```

# Step 4: Summary Output

The rest of the code within the .Rnw files deals with displaying data that are already tabulated. So, if you're having trouble with these functions, just take the CSV files from the /means subfolders and run with those, instead. Let's take a look at the code.

## Code Chunk 4: Group Analysis

You'll see that in this code, fig is set to TRUE, meaning that this code chunk will result in a figure. In RNW files, only one figure can be shown for any particular chunk, so keep that in mind when you're designing your RNW file if you're trying to customize the graph output. You'll need to get creative (see Chunk 5) to display multiple graphs. 

```
\newpage

\section{Seedling Absolute Density}
<<fig=TRUE, echo=FALSE>>=

  store <- readCSVs(filemeans[1])
  eval(parse(text=store))

  ## Ok, let's look at absolute basal area
    PlotChars <- rbind(bbbpiposdlabsden, frpijesdlabsden, emridgesdlabsden,
                     pgabmasdlabsden, poflabmasdlabsden, sftrabmasdlabsden,
                     supilasdlabsden)
    #head(PlotChars)
   ## Means of simulated BA by step and species
   PlotMeans <- aggregate(PlotChars$simMean,
                              by=list(PlotChars$Step, PlotChars$Species),
                              FUN=mean, na.rm=T)
   #head(PlotMeans)
  ## Means of Expected/Actual BA by step and species
   PlotMeans$expmean <- aggregate(PlotChars$SdlAbsDen,
                                      by=list(PlotChars$Step, PlotChars$Species),
                                      FUN=mean, na.rm=T)[,3]
   ## Adjusting column names and writing file for later
   colnames(PlotMeans) <- c("Step", "Species", "SimAbsDen", "ExpAbsDen")
   write.csv(PlotMeans, file=paste(filelocs[1], "/093015-sdlden.csv", sep=""), row.names=F)
   #str(PlotMeans)
   #head(PlotMeans)
   #unique(PlotMeans$SimAbsDen)
   ## make the plot
  plot(PlotMeans[,"SimAbsDen"],PlotMeans[,"ExpAbsDen"],
        col=as.factor(PlotChars$Species),
        xlab="Simulated Means", ylab="Expected Means",
        main="Group Seedling Absolute Density")
   abline(0,1)
   legend("topleft",
          legend=as.factor(unique(PlotChars$Species)),
          fill=as.factor(unique(PlotChars$Species)))
   ## get the slope and r2 of the linear model line
   summary(lm(SimAbsDen ~ ExpAbsDen, data=PlotMeans))
@
```


## Code Chunk 5: Individual Species Analysis

```
Now, how are the individual species doing?

<<fig=TRUE, echo=F, out.height=10, fig.width=10, fig.height=10>>==
  uniquespp <- unique(PlotMeans$Species)
  par(mfrow=c(3,4))
   for(i in 1:length(uniquespp)){
     maxval <- ifelse(max(PlotMeans[PlotMeans$Species==uniquespp[i], "SimAbsDen"], na.rm=T) > max(PlotMeans[PlotMeans$Species==uniquespp[i], "ExpAbsDen"], na.rm=T), 
                      PlotMeans[PlotMeans$Species==uniquespp[i], "SimAbsDen"], 
                      PlotMeans[PlotMeans$Species==uniquespp[i], "ExpAbsDen"])
     plot(PlotMeans[PlotMeans$Species==uniquespp[i], "SimAbsDen"], 
          PlotMeans[PlotMeans$Species==uniquespp[i], "ExpAbsDen"], 
          xlab="Simulated Means", ylab="Expected Means", xlim=c(0, maxval), 
          ylim=c(0, maxval), main=uniquespp[i], asp=1)
     abline(0,1)
   }
  
  getSlope <- function(y, x){
    myModel <- glm(y ~ x)
    return(unname(myModel$coefficients[2]))
  }
  
  sppSlopes <- data.frame(species=uniquespp, stringsAsFactors=F)
  
  for(i in 1:length(uniquespp)){
    sppSlopes[i, "sdlDen"] <- getSlope(PlotMeans[PlotMeans$Species==uniquespp[i], "ExpAbsDen"], 
                                        PlotMeans[PlotMeans$Species==uniquespp[i], "SimAbsDen"])
  }
@
<<>>==
  sppSlopes
@

``