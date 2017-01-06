## Creating a pssdiag package

Creating a pssdiag package means that you use the Pssdiag/SqlDiag manager to configure necessary collectors and package a cab file. Then you extract this cab file on a SQL Server machine to collect data for troubleshooting your SQL Server issues. Creating a pssdiag package involves the following

1. Select a SQL Server version
2. Select platform (x86, x64 or IA64)
3. Choose one or more Scenarios
3. Optional customization such as choosing custom collectors, perfmon counters or traces. By default, what was chosen is sufficient for most common needs
4. Choose where to save your zip file

### **Walk-thru**

**Step 1 Launch pssdiag configuration manager**
double click DiagManager.exe

**Step 3 Choose platform**

enter your server name and instance name.  for default instance, use mssqlserver
choose platform and version of sql server

[[/Images/SelectNamePlatVersion.png]]

**Step 4 choose one or more scenarios**
Note that scenarios will appear and disappear when you choose different versions of SQL Server because some scenarios are not applicable to the version you choose.  For example In-Memory OLTP scenario is only applicable to SQL Server 2014 or above
[[/images/select_scenarios.png]]

**Step 5 (optional) customize.**
You can select or deselect perfmon counters, traces or custom diagnostics. This step is not required as most commonly used diagnostics are already selected for you.
[[/images/select_trace_perfmon_customdiag.png]]


**Step 6 Save package**
Click on Save button at top left. A diaglog will prompt you where you should save your package
[[/Images/savelocation.png]]

**Step 7 SQL Server 2008/R2 Option**
If you are configuring the PSSDIAG package using the SQL 2008 tab for data collection on a SQL Server 2008 or SQL Server 208 R2 instance, then you will see an additional option box to choose the appropriate release SQL Server 2008 or SQL Server 2008 R2.

[[/Images/2008or2008r2.png]]

**Step 8 Final package**
Final dialogue will tell you where the final package (.CAB file) is saved.
[[/Images/finaldialogue.png]]

**Step 9 Running the package**
Now you can ship this .CAB file to be extracted on the machine which has the SQL Server instance installed from which you want to capture data. See [RunningPssdiag](http://diagmanager.codeplex.com/wikipage?title=Running%20Pssdiag&amp;referringTitle=Creating%20Pssdiag%20Packag) for more information.