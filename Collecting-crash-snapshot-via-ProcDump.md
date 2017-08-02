# Agenda
.NET Application crashes randomly - need to figure out why.

## Symptoms

Unhandled exception popup:

![site_crash_message](https://user-images.githubusercontent.com/14172414/28856250-6c33d90c-7774-11e7-95c8-b49c200a6dd3.png)

Hard restarts (process didn't receive a restart notice from hosting environment) are reported in Sitecore Logs:

![hard_restart](https://user-images.githubusercontent.com/14172414/28856266-969b1f84-7774-11e7-9ad5-33934ca1be40.png)

# Action plan

## Setup automatic snapshot collection

[ProcDump](https://docs.microsoft.com/ru-ru/sysinternals/downloads/procdump) is a tool to collect full memory snapshot once [unhandled exception](https://docs.microsoft.com/en-us/dotnet/standard/threading/exceptions-in-managed-threads) occurs in the application process. 

### All it needs is:

* To be launched with administrator privileges
* To know which process to monitor:

![correct_appid](https://user-images.githubusercontent.com/14172414/28856338-f0aabb7e-7774-11e7-8ff3-78a84b8dc47d.png)

* To know conditions [when to collect snapshots](https://docs.microsoft.com/ru-ru/sysinternals/downloads/procdump)

![arrange_procdump](https://user-images.githubusercontent.com/14172414/28856690-49aff552-7777-11e7-913e-070aba85a44b.png)

`-e` param specifies an unhandled exception triggers capturing

`-ma` param specifies full memory dump is requested instead of _mini_

`9460` is the process ID to monitor. We can also specify process name.

Once all set up, the monitoring is active:

![procdump_active](https://user-images.githubusercontent.com/14172414/28856363-1dbfe828-7775-11e7-8c37-93b0adf32da1.png)

## Wait till memory dump is collected

The snapshot would be collected to the same folder from which ProcDump had been executed:

![capture_on_unhandled](https://user-images.githubusercontent.com/14172414/28856454-c1a5f34c-7775-11e7-9680-6e940823992c.png)

## Open the snapshot and locate the code that had thrown an exception

WinDBG notifies you about an exception inside:

`This dump file has an exception of interest stored in it.`

`The stored exception information can be accessed via .ecxr.`

You'll need to load [.NET Framework files from target machine](https://github.com/mitikov/KeepSitecoreSimple/wiki/Opening-Memory-Snapshots-generated-on-other-machines-locally) to execute `!DumpStack` command. 

It will print the code that has thrown the exception:

![analyze_crash](https://user-images.githubusercontent.com/14172414/28856482-fa59bde0-7775-11e7-84e5-58d28e0b5b32.png)