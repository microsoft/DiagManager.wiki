DiagManager is scenario driven.  You choose a scenario, it will automatically select necessary traces, XEvents, custom diagnostics to package.

1.  After downloading, simply launch DiagManager.exe.
2. Choose a scenario you want to use. For example, "General Performance" automatically picks necessary Xevents or profiler trace, DMV scripts to collect.
3. enter your server name and instance name.  For default instance, use mssqlserver.
4. click on Save and it will package a zip file called pssd.zip.
5. ship the packaged file to your SQL Server machine and run pssdiag.cmd.  
6. Once pssdiag is completely initialized.
7. Reproduce your problem.
8. To stop issue Ctrl+C.
9. Gather output folder for SQL Nexus analysis.

Note<br>
1. The machine you will run pssdiag on need to have .Net framework 2.0 installed.   We are working to remove that requirement.<br/>
2. Currently DiagManager defaults to collect XEvent, but RML Utilities public release which SQL Nexus doesn't process XEvent yet.  You will need to choose Profiler Trace when collecting data.<br/>
