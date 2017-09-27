# Agenda

Our application randomly consumes 100500 % CPU:

![highcpu](https://cloud.githubusercontent.com/assets/14172414/17922444/9620d4a2-6a11-11e6-92ba-6eac688d4e8c.jpg)

We have a right to know why!

# Game plan

**A)** We'll use [ProcDump](http://technet.microsoft.com/en-us/sysinternals/dd996900.aspx) and `Processor` performance counters together to get snapshots just-in-time.

  1. ProcDump can be safely used in the Production environment since it does not need the installer. 

  1. It must be executed with **admin** permissions, though.

**B)** Expect to get 2-3 sequential snapshots within the short interval.

**C)** Gonna check how much CPU time did each thread spend, and find one what threads have high increment between snapshots.

**D)** Will see if threads are system ( like GC ), or user threads ( like [ThreadPool worker threads](https://msdn.microsoft.com/en-us/library/0ka9477y(v=vs.110).aspx) ).

**E)** Will compare call stacks of the most CPU time-consuming threads in both snapshots.

## Memory dump collection part

### Configuring ProcDump

The **ProcDump** is a powerful and lightweight tool by Sysinternals. We are going to launch it with following args:

`procdump64.exe -c 80 -s 2 -ma w3wp.exe -w -n 3`

![proc_dump](https://cloud.githubusercontent.com/assets/14172414/17922531/20f3f2e4-6a12-11e6-8c13-a1c332043283.jpg)

`-c 80` specifies the CPU load percent (`80%` in the case) to trigger the rule

`-s 2` number of seconds (`2` in the case) CPU load stays above limit

`-ma` produce full memory snapshot/userdump

`w3wp.exe` **name** or **ID** of the process to inspect

`-w` can wait if application has not started yet

`-n 3` create a number (`3` in the case) snapshots before exiting. 


### Notes

1. ProcDump must be running with `admin` credentials. 

1. [**At least 2** snapshots are needed to find out the cause of the high CPU.](https://github.com/mitikov/KeepSitecoreSimple/wiki/Myth-busting-Memory-Dumps.#faq)

1. The system should have enough free space ( at least 3 times more than process memory usage ).

1. The **exact** process would be monitored. Do not expect snapshots once **another** process started.

1. Since process must be fully suspended to create a memory snapshot, it will not reply to [IIS Ping command](https://technet.microsoft.com/en-us/library/cc725836(v=ws.10).aspx) and could be terminated before full snapshot produced.

# Investigation part

Please refer to [Opening Memory Snapshots generated on other machines locally](https://github.com/mitikov/KeepSitecoreSimple/wiki/Opening-Memory-Snapshots-generated-on-other-machines-locally) article in order to load snapshots into WinDbg.

Open a few instances of WinDbg with different memory snapshots.

### Getting time-related information

You can get snapshot generation time via `.time` command:

[![time](https://cloud.githubusercontent.com/assets/14172414/17920524/a4b2f7ca-6a07-11e6-97ef-df916f1e7549.jpg)](https://cloud.githubusercontent.com/assets/14172414/17920524/a4b2f7ca-6a07-11e6-97ef-df916f1e7549.jpg)

We have 2 snapshots produced in 10 seconds for the demo.

### Confirming high CPU

Next, we gonna check the CPU usage when the snapshot was created via `!ThreadPool` command:

[![threadpool](https://cloud.githubusercontent.com/assets/14172414/17920640/4fbc93c4-6a08-11e6-99b9-5e4894682aa1.jpg)](https://cloud.githubusercontent.com/assets/14172414/17920640/4fbc93c4-6a08-11e6-99b9-5e4894682aa1.jpg)

The CPU usage in both snapshots is more than `80` percent per ProcDump setting.

### Locating suspects

Wanna see what threads took CPU time? Easy with `!runaway` command:

[![runaway](https://cloud.githubusercontent.com/assets/14172414/17920765/f1429dd8-6a08-11e6-9d85-66dcbeca03d8.jpg)]
(https://cloud.githubusercontent.com/assets/14172414/17920765/f1429dd8-6a08-11e6-9d85-66dcbeca03d8.jpg)

There are 4 threads that took almost 5 sec of CPU time in 10 seconds.

Simple math shows 4 threads *5 seconds = 20 seconds [ not 10 :) ]. I have the multi-core processor, so it is okay.

### NOTES

The value is **aggregated time** taken by the thread from the moment of creation. The longer application works, the higher numbers you'll get.

It is vital to have at least 2 snapshots to measure aggregated time growth in the short interval.

The longer delay between snapshots, the higher chances not to meet the same operation in both snapshots.

As a result, snapshots may not bring closer to the reason.

### Do we suspect system threads?

Next we gonna find *system* threads ( f.e. GC, Finalizer... ) via `!threads -special` command:

[![threads_special](https://cloud.githubusercontent.com/assets/14172414/17920936/e4799074-6a09-11e6-80fc-0d71832a8f10.jpg)](https://cloud.githubusercontent.com/assets/14172414/17920936/e4799074-6a09-11e6-80fc-0d71832a8f10.jpg)

None of suspected time-consuming threads is the system. It means user code provokes CPU usage.

### NOTES

[GC threads](https://msdn.microsoft.com/en-us/library/ee787088(v=vs.110).aspx#workstation_and_server_garbage_collection) would take noticeable CPU time in applications that produce high memory pressure ( a lot of allocations & tons of short lived objects ).

The more objects stay in RAM, the more difficult it gets for GC to clean up.

### Examine suspects one by one

We need go to check call stacks for threads one by one ( via `!clrstack` or `!mk` (sosex) ), and check if same operation is being executed:
[![comparing_callstacks](https://cloud.githubusercontent.com/assets/14172414/17921428/4f8adb8c-6a0c-11e6-8dd8-331f9aa9034e.jpg)](https://cloud.githubusercontent.com/assets/14172414/17921428/4f8adb8c-6a0c-11e6-8dd8-331f9aa9034e.jpg)

Yes! Same operation and same object :) Although this is a thread without information who launched it, we can find who prevents an object from being collected via `!gcroot` command:

[![gcroot](https://cloud.githubusercontent.com/assets/14172414/17921900/cbaae462-6a0e-11e6-910e-9b667bdec825.jpg)](https://cloud.githubusercontent.com/assets/14172414/17921900/cbaae462-6a0e-11e6-910e-9b667bdec825.jpg)

It seems like `StartupProcessor` constructs an instance of `CpuLoadProducer` in the `GiveHighCPU` method.
The [regenerated code from snapshot](https://github.com/mitikov/KeepSitecoreSimple/wiki/Loading-application-code-from-Memory-Dump) confirms our findings:

>   private void GiveHighCPU()


>     using (new CpuLoadProducer(85))

>        Thread.Sleep(TimeSpan.FromMinutes(5));

### Why is StartupProcessor called?

Switching to `3248` thread (aka #3 from `!runaway` ) shows us the exact reason:

[![mk_for_callee](https://cloud.githubusercontent.com/assets/14172414/17922082/c061f6da-6a0f-11e6-9447-4c9aeafa9880.jpg)](https://cloud.githubusercontent.com/assets/14172414/17922082/c061f6da-6a0f-11e6-9447-4c9aeafa9880.jpg)


The `StartupProcessor` is located inside `initialize` pipeline that is executed when Application starts.

Case solved.

## Summary

1. [`ProcDump` tool was configured to capture snapshots just in time.](https://github.com/mitikov/KeepSitecoreSimple/wiki/Collecting-memory-snapshots-during-high-CPU-and-analyzing-them#configuring-procdump)
1. [Resulting snapshots were loaded into WinDbg](https://github.com/mitikov/KeepSitecoreSimple/wiki/Opening-Memory-Snapshots-generated-on-other-machines-locally
) and [ordered by time](https://github.com/mitikov/KeepSitecoreSimple/wiki/Collecting-memory-snapshots-during-high-CPU-and-analyzing-them#getting-time-related-information). [The high CPU was confirmed.](https://github.com/mitikov/KeepSitecoreSimple/wiki/Collecting-memory-snapshots-during-high-CPU-and-analyzing-them#confirming-high-cpu)
1. [CPU time accumulated per thread was compared between snapshots](https://github.com/mitikov/KeepSitecoreSimple/wiki/Collecting-memory-snapshots-during-high-CPU-and-analyzing-them#locating-suspects), and a few with maximum gain were added to `suspects` list.
1. `Suspects` are [not system threads](https://github.com/mitikov/KeepSitecoreSimple/wiki/Collecting-memory-snapshots-during-high-CPU-and-analyzing-them#do-we-suspect-system-threads-).
1. [Same operation by same object instance was performed](https://github.com/mitikov/KeepSitecoreSimple/wiki/Collecting-memory-snapshots-during-high-CPU-and-analyzing-them#examine-suspects-one-by-one) by `suspected` thread in both snapshots.
1. [The source code](https://github.com/mitikov/KeepSitecoreSimple/wiki/Loading-application-code-from-Memory-Dump) of the callee object class was regenerated.
1. The logic produced `suspected` object was located & [reason of a call was determined.](https://github.com/mitikov/KeepSitecoreSimple/wiki/Collecting-memory-snapshots-during-high-CPU-and-analyzing-them#why-is-startupprocessor-called-)

# Life is not that easy

The demo show is the simplest high CPU case, things will get complicated fast in real life.

I strongly encourage you to follow the same steps locally using the processor & configuration [under the link](https://github.com/mitikov/KeepSitecoreSimple/files/434378/SitecoreUtils.zip).

Good luck :)