## Creating Custom Collectors

At times, you need to create you own [custom collectors](http://diagmanager.codeplex.com/wikipage?title=Custom%20Collector) for use.  Here are a couple of walk-thrus that allow you to create your own custom collectors.

**Creating a TSQL Script collector.**

1. Create a TSQL Script for things you want to collect and save the file called myscript.sql.    You can put any TSQL script in the file.
2. Go to c:\Program Files\Microsoft\Pssdiag\CustomDiagnostics  or c:\Program Files(x86)\Microsoft\Pssdiag\CustomDiagnostics
3. Copy \_MyCollectors and rename it MyCollector (still in Customdiagnostics directory)
  - sql to the new folder.
  - Open CustomDiag.XML. Leave just one entry of customtask node and delete all other nodes.
  - Open the readme.rtf and change the content to suit your need for this custom collector.  this usually provides explanation or instruction.
4. Launch Diag Config Manager program
  - Right click &quot;MyCollector&quot; and choose &quot;details&quot;.
  - Add one entry by starting to type in the last row
  - Name -- &quot;My Script&quot;
  - Type -- choose &quot;TSQL\_Script&quot;
  - Collection Point -- choose &quot;Startup&quot;
  - Wait -- choose &quot;OnlyOnShutdown&quot;
  - Command:  enter &quot;Myscript.sql&quot;
  - Click OK.  this will save your configuration to customdiagl.xml
5. Test by selecting your collector to create a package to run. Pssdiag should  a file &lt;machine&gt;\_&lt;sql\_instance&gt;\_mycollector\_myscript.out.

**Creating a collector that would run your own utility**

1. Go to c:\Program Files\Microsoft\Pssdiag\CustomDiagnostics  or c:\Program Files(x86)\Microsoft\Pssdiag\CustomDiagnostics
2. Copy \_MyCollectors and rename it MyCollector (still in Customdiagnostics directory)
  - copy your utility (example myutility.exe)  to the new folder.
  - Open CustomDiag.XML. Leave just one entry of customtask node and delete all other nodes.
  - Open the readme.rtf and change the content to suit your need for this custom collector.  this usually provides explanation or instruction.
3. Launch Diag Config Manager program
  - Right click &quot;MyCollector&quot; and choose &quot;details&quot;.
  - Add one entry by starting to type in the last row
  - Name -- &quot;MyUtility&quot;
  - Type -- choose &quot;Utility&quot;
  - Collection Point -- choose &quot;Startup&quot;
  - Wait -- choose &quot;OnlyOnShutdown&quot;
  - Command:  enter MyUtility.exe &quot;%output\_name%.TXT&quot; 2&gt;&amp;1
  - Click OK.  this will save your configuration to customdiagl.xml
4. Test by selecting your collector to create a package to run. Pssdiag should  a file &lt;machine&gt;\_&lt;sql\_instance&gt;\_mycollector\_myutility.txt

  ** How to add a custom TSQL task to an existing group**

1. Launch Diag Manager
2. right click on the custom group under &quot;Custom Diagnositcs&quot; and click on Details
3. At the end of table start entering your information.
  - Name:  enter your task name
  - Type: chose &quot;TSQL\_Script&quot;
  - &quot;Collection Point&quot;: choose &quot;Startup&quot; or your own choice
  - &quot;Wait&quot;: select No
  - under command: enter your script name
4. Then put your script in the folder under %ProgramFiles%\Microsoft\PSSDiag\CustomDiagnostics\&lt;your custom diagnostics group&gt;.  In CustomerDiagnostics folder, there are many subdirctories.  These will show up under &quot;Custom Diagnostics&quot; in Diag Manager.
5. You are ready to use it.