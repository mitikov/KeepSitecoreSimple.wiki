## Agenda

Sitecore application crashes randomly. No ideas why =\

## Preparations

Since process must be fully suspended to create a memory snapshot, it will not reply to IIS [Ping command](https://technet.microsoft.com/en-us/library/cc725836(v=ws.10).aspx) and could be terminated before full snapshot produced.

Thereby Ping command should be disabled during memory snapshot collection to avoid `corrupted` snapshot produced.

Secondly, a memory dump will have size similar or larger than memory used by process ( can be checked in Task Manager ). Please ensure there is enough space on hard drive to save the snapshot.

Thirdly, a tool to produce memory snapshots must be launched with `admin` credentials.

## Actions

We will install [DebugDiag](https://www.microsoft.com/en-us/download/details.aspx?id=49924) tool by Microsoft to collect a snapshot just in needed moment. 

We will start `DebugDiag 2 Collection` and configure it according to steps below:

[![debug_diag_rule](https://cloud.githubusercontent.com/assets/14172414/17889028/b6b66c9c-6960-11e6-9f96-e7d914010f7d.jpg)](https://cloud.githubusercontent.com/assets/14172414/17889028/b6b66c9c-6960-11e6-9f96-e7d914010f7d.jpg)

1. Click `Add Rule...`  in the `DebugDiag` main window
1. Select `Crash` type for `Specific IIS web application pool`
1. Ensure to set `Maximum userdump limit` (1-2 should be enough)
1. Ensure to select a folder with plenty of free space and activate the rule

`UserDump Count` column will be incremented once the rule produces a `userdump`.

## WinDBG part

### Open snapshot

Please refer to [Opening Memory Snapshots generated on other machines locally](https://github.com/mitikov/KeepSitecoreSimple/wiki/Opening-Memory-Snapshots-generated-on-other-machines-locally) article on steps to load userdump into WinDbg.

### Analyze

`!Threads` command (Sos.dll extension) should be executed first. It will show thread ID which produced exception:

[![threads](https://cloud.githubusercontent.com/assets/14172414/17889369/709f0668-6962-11e6-8210-e14042ca01b2.jpg)](https://cloud.githubusercontent.com/assets/14172414/17889369/709f0668-6962-11e6-8210-e14042ca01b2.jpg)

The exception was raised by 66 thread, so we will switch to the thread via `~66s` command and print callstack via `CLRStack` command:

[![clrstack](https://cloud.githubusercontent.com/assets/14172414/17889478/f8d8bace-6962-11e6-8a05-3ba04c137d42.jpg)](https://cloud.githubusercontent.com/assets/14172414/17889478/f8d8bace-6962-11e6-8a05-3ba04c137d42.jpg)

**NOTES or HINTS**

`!mk` command ( powered by [sosex](http://www.stevestechspot.com/) ) will produce cleaner output. Use `!mk -a` parameter to try match variable from stack to method arguments.

Use `!dumpstack` when `!mk` and `!clrstack` commands fail. It works better but produces *dirtier* output that is more difficult to read.

Use `kb` if you wanna see native code as well.

Try `!analyze -v` command some day.

Execute `!mdso` to dump all stack objects and investigate object data.

## Further steps

Once an exact code that throws exception is found, you can:

1. [Extract code from memory snapshot](https://github.com/mitikov/KeepSitecoreSimple/wiki/Loading-application-code-from-Memory-Dump)

1. Load it into reverse-engineering tool ([dotPeek](https://www.jetbrains.com/decompiler/) or [iLSpy](ilspy.net/))

1. Analyze code flow using objects from thread stack (`!mdso` command ), and finding out what is wrong.

Having exact objects (field values obtained via `!mdt address` command ) and regenerated source code should help to identify & eliminate an issue.

Have fun :)