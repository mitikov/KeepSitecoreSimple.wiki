## One of the worst fears

Site crash in production is a real pain in the ass. 

Chances are extremely high that your boss wants this to be resolved by yesterday, otherwise you are so fired =\

## Investigation flow

### Ensuring IIS logs reason to Windows Event Logs

IIS can write reasons of an [application pool recycle](https://technet.microsoft.com/en-us/library/cc771318(v=ws.10).aspx) to Windows Event Logs.

You need to find Application Pool in which you application is hosted:

![find application pool](https://cloud.githubusercontent.com/assets/14172414/17886309/bfe503bc-6953-11e6-9b07-937414cd075a.jpg)

And enable all options in `Generate Recycle Event Log Entry`:

![application_pool_config](https://cloud.githubusercontent.com/assets/14172414/17886308/bfd5caf0-6953-11e6-8310-5a742ab5ac4d.jpg)

### Checking Windows Event Logs

We will use embedded into Windows [Event Viewer Application](https://technet.microsoft.com/en-us/library/cc766401(v=ws.11).aspx). You can type `view event logs` in quick search panel:

![launch_event_viewer](https://cloud.githubusercontent.com/assets/14172414/17886624/4064ef4c-6955-11e6-9854-ae9912e584be.jpg)

The Event Viewer UI would be like:

[![analyzing_application_logs](https://cloud.githubusercontent.com/assets/14172414/17887377/c208ab26-6958-11e6-9094-05354ded53e7.jpg)](https://cloud.githubusercontent.com/assets/14172414/17887377/c208ab26-6958-11e6-9094-05354ded53e7.jpg))

One will get old analyzing tons of records **without** filters.

I recommend to show records logged during `Last 12 hours`, all but `Verbose` Event level from given `Event sources`:
* .NET Runtime
* Application
* Application Error
* Application Hang
* ASP.NET 4.0.30319.0
* Windows Error Reporting
* WAS

**HINT** use `Page Up/Down` keyboard buttons to avoid spending a few minutes on scrolling.

## Results

Checking 4 records one by one from image has narrowed the problem to the following exception:

>Exception: System.Exception

>Message: Tuesday strike, sorry.

>StackTrace:    at SitecoreUtils.StartupProcessor.<NotWorkingOnTuesdays>b__7(Object o) in e:\8.2\code\Sitecore\Custom\SitecoreUtils\StartupProcessor.cs:line 92

We can inspect `StartupProcessor` code more precisely, find faulting code (why did strike take place on Tuesday), and become a white knight who resolved complicated problem.

### Check System Event Logs if Application did not help you

Under some circumstances ( f.e. [not replying to Ping](https://technet.microsoft.com/en-us/library/cc725836(v=ws.10).aspx?tduid=(307d1e1427308ccdf0967ad039fb4dae)(256380)(2459594)(XdSn0e3h3.k-U.QxfalLVEryLuqz6QLbLA)()) ), IIS/[WAS](https://technet.microsoft.com/en-us/library/cc735229(v=ws.10).aspx?tduid=(307d1e1427308ccdf0967ad039fb4dae)(256380)(2459594)(XdSn0e3h3.k-h_42z6KPI8Tvx.h63OvBuQ)) will recycle application, and [shut application down if number of failures exceeded maximum allowed count per interval](https://www.iis.net/configreference/system.applicationhost/applicationpools/add/failure).

A sample `WAS` message with `Warning` level:

> A process serving application pool 'your_pool' suffered a fatal communication error with the Windows Process Activation Service. The process id was '13728'.

Or with `Error` level showing too many failures:

> Application pool 'your_pool' is being automatically disabled due to a series of failures in the process(es) serving that application pool.

Thereby a memory snapshot during crash is needed.