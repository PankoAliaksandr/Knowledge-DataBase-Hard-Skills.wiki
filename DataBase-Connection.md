# MVS - Model View Controller. Model = Data Base
Every single normal project contains server part. The server part uses data bases, that is why it is vital to know how to open data base connection.

# In R:
```R
get_data_base <- function(database = "default_db_name") {
  
  ipak("RODBC")

  odbcDriverConnect(
      connection = paste(
         "Driver={SQL Server};server=server_name;database=",
         database,
         ";trusted_connection=yes;",
         sep = "",
         collapse = ""
      )
   )
   
}
```

# In C

```C#
   string connetionString;
   SqlConnection cnn;
   connetionString = @"Data Source=WIN-50GP30FGO75;Initial Catalog=Demodb;User ID=sa;Password=demol23";
   cnn = new SqlConnection(connetionString);
   cnn.Open();
```

But overall, it works automatically when you create the first table adapter. VS asks about the connection and you need to provide the connetionString 
```C#
connetionString = @"Data Source=WIN-50GP30FGO75;Initial Catalog=Demodb;User ID=sa;Password=demol23";
```