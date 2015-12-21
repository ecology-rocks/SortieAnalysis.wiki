# Welcome to the SortieAnalysis wiki!

This wiki is designed to help you get started using and extending the SortieAnalysis (SA) git repository. The SortieAnalysis repository is where I've analyzed outputs from SORTIE-ND, a forest modeling program. We are currently trying to build a model to represent Californian montane forests. 

SA is primarily broken into date-labeled folders, usually following the format MMDDYY-Keyword, although there may be deviations from that format. In each date-labeled folder, you will find a .Rnw document, the resulting PDF file, and a folder called "outfiles" -- the outfiles folder is where the original SORTIE output files should be stored. 

Especially in later dates, but sometimes earlier folders, you will find the outputs split by run title, e.g., "a" "b" or "orig" -- these are because I have run batches trying different things. Inside each of these set folders is where you should put output files if you are creating new runs. Finally, within each of these set folders is a folder called "means" that stores summary CSV files from each dataset. You can use these to perform further analyses or customize your graph outputs. 

Using the other pages of this wiki, you can discover how to create new analyses in detail, open old analyses, and modify the code as needed. 