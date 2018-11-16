### Agenda

Server restarts randomly saying `Shutdown message: CONFIG change` while you are confident files were not changed:

![config_change](https://user-images.githubusercontent.com/14172414/48611074-6eff0700-e9c0-11e8-8e67-176c00019d3e.jpg)

### Technical aspects

[ASP.NET monitors configuration files](https://blogs.msdn.microsoft.com/tmarq/2007/11/01/asp-net-file-change-notifications-exactly-which-files-and-directories-are-monitored/) to restart application whenever anything changes.

It uses set of [file changes monitors](https://referencesource.microsoft.com/#System.Web/FileChangesMonitor.cs,6f54eea3ef844c77,references) under the hood. 

The code leaving `CONFIG change` is [subscribed to ASP.NET file modification event](https://referencesource.microsoft.com/#System.Web/Configuration/HttpConfigurationSystem.cs,105) - ASP.NET quite confident change indeed took place.

### Logging file system write operations

We'll use [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) to subscribe to the Windows file-system events, and will log only writes taking place in configuration files under the `website` folder:

1. Start `Process Monitor` under admin
1. Stop capturing if enabled (either from UI or `CTRL+E` hotkey)
1. `Filter` menu -> select `Drop Filtered Events` not to consume clog RAM with useless events
1. `File` -> `Backing Files` -> use named file (will accumulate all write occurrences)
1. Leave only `File System Activity` selected in icons on top
1. `Tools` -> `Filter` -> Add new rules:


 `Category` `is not` `Write` then `Exclude`

 `Path` `excludes` `C:\inetpub\wwwroot\sc82u7\Website` then `Exclude`

 `Path` `ends with` `config` `Include`

![proc_mon_configuration](https://user-images.githubusercontent.com/14172414/48613967-10d62200-e9c8-11e8-9a9a-47cd2e4aea9a.PNG)

Start capturing (`CTRL+E`) to start the hunt.

### Demo

* Launch Sitecore instance
* Start the collection
* Change configuration file

![write_sample](https://user-images.githubusercontent.com/14172414/48614513-65c66800-e9c9-11e8-8d83-addc48ccce06.PNG)

If an event is logged - all good, can be moved to `faulting` environment.

Double-click on the event to see the stack trace causing the change.

## Further steps

Once your application restarted for no good reason, you can locate the offensive process from `backing` file picked in the fourth step.

Chances are it could be [OS itself](https://kb.sitecore.net/articles/669309) bringing you down, or global configuration changes...

[Troubleshooting with the Windows Sysinternals Tools](https://www.amazon.com/Troubleshooting-Windows-Sysinternals-Tools-Russinovich-ebook/dp/B01MAU3YND) book is much recommended to be read as shows great techniques to investigate unexpected behaviors.