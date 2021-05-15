## Running Pssdiag

1. Create a PSSDIAGpackage zip file.  If you haven't done so, see [Creating PSSDIAG Package](https://github.com/microsoft/DiagManager/wiki/Creating-PSSDiag-Package)
2. Copy the .zip to the machine where SQL Server is running or active node if it's a cluster. Use a local drive preferably a dedicated drive different from the where databases reside. Do not use network drives as this will impact performance.
3. Extract the contents of the .zip file (for example in `D:\pssd`)
4. Open an admin Command Prompt and go to the folder.

   `d:\>cd pssd`

5. Run pssdiag.cmd from Command Prompt 

   `d:\>pssdiag.cmd`

6. Wait for PSSDIAG to completely initialize. You will see a message: `SQLDIAG Collection started. Press Ctrl+C to stop.`
7. Re-create the problem that you want to trace
5. To stop PSSDIAG, press Ctrl+C once and wait for it to completely shutdown.  You may be prompted to press "Y" to complete the batch shutdown.
6. Files are captured in **\output** directory. Zip and copy to a different machine for analysis. [SQL Nexus](http://sqlnexus.codeplex.com/) can be used for performance analysis.


## More Information

pssdiag.cmd executes a collector called SQLDIAG.EXE which also ships with SQL Server. For more advanced scenarios on how to run PSSDAIG/SQLDIAG, please review this [SQLDiag Utility article](https://docs.microsoft.com/sql/tools/sqldiag-utility)

- [Automatically Starting and Stopping SQLdiag](https://docs.microsoft.com/sql/tools/sqldiag-utility?#automatically-starting-and-stopping-sqldiag)
