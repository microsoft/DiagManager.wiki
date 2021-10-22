## Running Pssdiag

1. Locate your **Pssdiag** zip file.  If you do not have one, here are instructions on how to create one, see [Creating PSSDIAG Package](https://github.com/microsoft/DiagManager/wiki/Creating-PSSDiag-Package)
2. Copy the .zip to the machine where SQL Server is running or the active node if it's a cluster. 
3. Extract the contents of the .zip file to a folder (for example in `D:\pssd`)

   The folder must meet the following requirements:
    - SQL Server startup/service account has Full Control permission of this folder.
    - The drive should be fast performing and NOT a network-mapped drive. Preferably a dedicated drive, different from the where databases reside
    - The drive has sufficient disk space for the PSSDIAG data (run PSSDIAG for 1 minute to estimate how much output data is generated)

4. Open an admin Command Prompt and go to the folder.

   ```Command Prompt
   d:\>cd pssd
   ```

5. Run pssdiag.cmd from Command Prompt 

   ```Command Prompt
   d:\pssd>pssdiag.cmd
   ```

6. Wait for **Pssdiag** to completely initialize. You will see a message: `SQLDIAG Collection started. Press Ctrl+C to stop.`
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

>Note: 
>You may be prompted to press "Y" to complete the batch. 

       Terminate batch job (Y/N)? y

6. Zip the **\output** directory which contains the captured logs. 
7. Copy the zip file to a different machine and/or send for analysis. [SQL Nexus](http://sqlnexus.codeplex.com/) can be used for performance analysis.


## More Information

PSSDIAG.cmd executes a utility called [SQLDiag.exe](https://docs.microsoft.com/sql/tools/sqldiag-utility) which also ships with SQL Server. Therefore you can call PSSDIAG.CMD or SQLDiag.exe interchangeably.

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
   PSSDIAG /E +03:00:00 /L /Q
   ```

For more information on all these scenarios on how to run PSSDAIG/SQLDIAG utility, please review this [SQLDiag Utility article](https://docs.microsoft.com/sql/tools/sqldiag-utility)


## Alternative PSSDIAG execution

If for some reason you have issues with running Pssdiag.cmd and corresponding SQLDiag.exe, the tool offers an alternative way to gather the needed logs.

### ManualStart.cmd

This batch file is designed to execute all of the T-SQL scripts and Perfmon that PSSDIAG usually collects without having to rely on SQLDiag.exe collector. It simply invokes each script via SQLCMD.EXE or Logman.exe (for Perfmon) while you are reproducing the issue to be captured. The script is meaningful to use only in cases where you configured log collection for a single instance. This will allow SQLCMD.EXE to connect to the correct instance and run the data collection. If you configured your instances with "*" , meaning all instances, this method of log collection will not work.
Execute it by double-clicking on the file or running it from command prompt.

```cmd
ManualStop.cmd
```

Once you are ready to stop the log collection, you can invoke ManualStop.cmd



### ManualStop.cmd

Use this file to stop log collection that was initiated by **ManualStart.cmd** as well as gather any logs typically configured to be collected on PSSDIAG shutdown. Run it by double-clicking on the file or executing it from command prompt

```cmd
ManualStop.cmd
```