## Running Pssdiag

1. Once you have created a pssdiag package zip file.  If you haven't done so, [Creating Pssdiag Package](Creating PSSDiag Package)
2. Copy the .zip to the machine where SQL Server is running or active node if it's a cluster. Use a local drive (do not use network drives as it impacts performance)
3. Extract the contents of the .zip file
4. Open an admin command prompt and go to the folder.  run it from command prompt by typing "pssdiag"
5. Wait for pssdiag to completely initialize
5. To stop, press Ctrl+C
6. Files are captured in **output** directory. Zip and copy to a different machine for analysis. [SQL Nexus](http://sqlnexus.codeplex.com/) can be used for performance analysis.