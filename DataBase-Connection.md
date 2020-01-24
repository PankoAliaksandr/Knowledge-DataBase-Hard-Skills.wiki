# MVS - Model View Controller. Model = Data Base
Every single normal project contains server part. The server part uses data bases, that is why it is vital to know how to open data base connection.

# In R:
```R
FAFunc.GetDB <- function(database = "Aktienmodell") {
  
  ipak("RODBC")

  odbcDriverConnect(
      connection = paste(
         "Driver={SQL Server};server=sqltara;database=",
         database,
         ";trusted_connection=yes;",
         sep = "",
         collapse = ""
      )
   )
   
}
```