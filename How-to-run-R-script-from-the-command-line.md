R script does not have compiled .exe version, so the script .R should be run using a runner: 
1) in command line find the runner: C:\Program Files\R\R-3.4.1\bin\x64> .\Rscript.exe
2) find C:/temp/dummyR.R
3) provide parameters 

C:\Program Files\R\R-3.4.1\bin\x64> .\Rscript.exe C:/temp/dummyR.R "Alex"

in the R script: 
``` R
args = commandArgs(trailingOnly=TRUE)
if(length(args) > 0){
  print(args)  
}else{
  print("NO PARAMS!")  
  stop("no args provided")
}
```
