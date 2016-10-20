## Creating a pssdiag package

Creating a pssdiag package means that you use the Pssdiag/SqlDiag manager to configure necessary collectors and package a cab file. Then you extract this cab file on a SQL Server machine to collect data for troubleshooting your SQL Server issues. Creating a pssdiag package involves the following

1. Select a SQL Server version
2. Select platform (x86, x64 or IA64)
3. Optional customization such as choosing custom collectors, perfmon counters or traces. By default, what was chosen is sufficient for most common needs
4. Choose where to save your cab file

### **Walk-thru: Creating a pssdiag package for 64 bit (x64) SQL Server 2008 R2**

**Step 1 Launch pssdiag configuration manager**
click: Start --&gt; All Programs --&gt; Pssdiag --&gt; &quot;Pssdiag Configuration Manager&quot;
**Step 2 Choose SQL Server version**
Click on &quot;SQL Server 2008&quot; tab (this is default). See red circle in the screenshot below.
[[/Images/sqlversion.png]]

**Step 3 Choose platform**
Click on the &quot;AMD 64&quot; icon on the left. See the red cicrle in the screenshot below
[[/Images/selectplatform.png]]

**Step 4 Enter Server and instance name**
If you are on a standard (non-cluster) server, you don&#39;t have to change &quot;Machine Name&quot; or &quot;Instance Name&quot;. Leaving it default will allow collecting data for all SQL Server instances from the machine where you run the package. Optionally, you can enter the target machine name and SQL Server instance name (if it&#39;s default instance, use &quot;mssqlserver&quot;) if you just want to collect data for a specific instance.
But for a clustered SQL Server, you must enter &quot;Machine Name&quot; and &quot;Instance Name&quot;. See [running pssdiag on a cluster](http://diagmanager.codeplex.com/wikipage?title=RunningCluster&amp;referringTitle=Creating%20Pssdiag%20Packag) for additonal instructions.

**Step 5 (optional) customize.**
You can select or deselect perfmon counters, traces or custom diagnostics. This step is not required as most commonly used diagnostics are already selected for you.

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