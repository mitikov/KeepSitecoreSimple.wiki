# What is that ?

User-mode memory dump is a snapshot of a single process. It contains selected data records: full or partial (filtered) process memory; list of the threads with their call stacks and state (such as registers or TEB); information about handles to the kernel objects; list of loaded and unloaded libraries.

## What can be seen there ?

Form a single memory dump we can see:
* Threads call stacks
* Time taken by thread in user/kernel modes
* Thread stack objects
* Objects count by types
* Exact object properties ( like sting values )
* Who is waiting or owns Monitors ( [C# locks](https://msdn.microsoft.com/en-us/library/c5kehkcz.aspx) )
* Why exact object is not picked by Garbage Collector
* Current exception ( if any )

However a translator that will transform binary data into human-understandable entities is needed.


.NET Framework "clr.dll" and "sos.dll" assemblies of same version as on machine that produced memory snapshot are needed. Luckily can be collected by [SSPG .NET Framework assemblies](https://marketplace.sitecore.net/en/Modules/Sitecore_Support_Package_Generator.aspx), or manually from `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\` folder.

### FAQ
**Q:** Can I find out why my solution is slow from a single snapshot ? 

 **ANSWER**: NO. At least 2 memory snapshots collected in near interval can give a clue.

Having 2 snapshots would allow to find a thread that had taken most of all CPU time, and start investigating its call stack.

***

**Q:** Can I check cache statistics ? 

**ANSWER** If a cache is based on an Object, than yes. Typically caches are based on Hashtables, or Concurrent collections, thus finding a correct collection object instance and examine its state can bring needed information.

***

**Q:** How can I open file manually ?