## Running Pssdiag

1. Create a PSSDIAG zip file.  If you haven't done so, see [Creating PSSDIAG Package](https://github.com/microsoft/DiagManager/wiki/Creating-PSSDiag-Package)
2. Copy the .zip to the machine where SQL Server is running or active node if it's a cluster. 
3. Extract the contents of the .zip file to a folder (for example in `D:\pssd`)

   The folder must meet the following requirements:
    - SQL Server startup account has Full Control permission of this folder.
    - The drive should be fast performing and NOT a network-mapped drive. Preferably a dedicated drive, different from the where databases reside
    - The drive has sufficient disk space for the PSSDIAG data (run PSSDIAG for 1 minute to estimate how much output data is generated).

4. Open an admin Command Prompt and go to the folder.

   ```Command Prompt
   d:\>cd pssd
   ```

5. Run pssdiag.cmd from Command Prompt 

   ```Command Prompt
   d:\pssd>pssdiag.cmd
   ```

6. Wait for PSSDIAG to completely initialize. You will see a message: `SQLDIAG Collection started. Press Ctrl+C to stop.`
7. Re-create the problem that you want to trace
8. To stop PSSDIAG, press Ctrl+C once and wait for it to completely shutdown.  

9. You will see messages like this:

       SQLDIAG Ctrl+C pressed.  Shutting down the collector
       Shutting down the collector
       SQL Base: ClusterLogs UTCLast24Hrs
       SQL Base: DBCC LogInfo
       SQL Base: Errorlog.0
       SQL Base: Errorlog.1
       SQL Base: Errorlog.2
       SQL Base: Errorlog_All
       SQL Server Perf Stats: Perf Stats Snapshot
       SQL Server Perf Stats: Top CPU Query Show Plan XML
       Dumping the Application Eventlog...
       Dumping the Security Eventlog...
       Dumping the System Eventlog...
       SQLDIAG Ending data collection.  Please wait while the process shuts down and files are compressed (this may take several minutes)

  Note: You may be prompted to press "Y" to complete the batch shutdown. 

       Terminate batch job (Y/N)? y

6. Files are captured in **\output** directory. Zip and copy to a different machine for analysis. [SQL Nexus](http://sqlnexus.codeplex.com/) can be used for performance analysis.


## More Information

PSSDIAG.cmd executes a utility called SQLDIAG.EXE which also ships with SQL Server. Therefore you can either call PSSDIAG.CMD or SQLDIAG.EXE interchangeably.

More advanced scenarios on running PSSDIAG

* If you want to run PSSDIAG for a specific amount of time, say for 3 hours you can use /E:

   ```Command Prompt
   PSSDIAG /E +03:00:00
   ```
* To delay the start of the PSSDIAG collection for a specific amount of time, say 2 hours from now, you can use /B: 

   ```Command Prompt
   PSSDIAG /B +02:00:00`
   ```
* To configure PSSDIAG to restart every 3 hours and collect data continuously

   ```Command Prompt
   PSSDIAG.EXE /E +03:00:00 /L /Q
   ```

For more information on all these scenarios on how to run PSSDAIG/SQLDIAG utility, please review this [SQLDiag Utility article](https://docs.microsoft.com/sql/tools/sqldiag-utility)


