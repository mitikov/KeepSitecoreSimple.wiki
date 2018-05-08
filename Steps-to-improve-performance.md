## Remove WebActivatorEx assembly

[WebActivatorEx](https://www.nuget.org/packages/webactivatorex/2.0.0) was used by SPEAK to power startup code execution.

The price to pay is [loading/inspecting](https://github.com/davidebbo/WebActivator/blob/8a21247a5bdc61af3077bafceac602a9cb236875/WebActivator/ActivationManager.cs#L111) the whole `bin` folder. 

The Sitecore-way of executing code upon startup is `initialize` pipeline, and that what is done now.

**Impact**: Saves at least a few seconds: 

<img width="709" alt="webactivatorex" src="https://user-images.githubusercontent.com/14172414/39741049-cab1fe3c-52ca-11e8-9b41-aaa51f928340.png">

***

## Remove assemblies for non-used technologies 

Yes, assembly load time is minor. Do you want to be taxed a small amount each time, or prefer not to?

~300 minor timings together end up in a `noticeable` delay:

<img width="900" alt="assembly_load" src="https://user-images.githubusercontent.com/14172414/39741392-55928142-52cc-11e8-8a9b-3818fbfc5c47.png">

Compare timings Sitecore 7.2 (72 assemblies) **vs** 9.0 (338 assemblies):

<img width="676" alt="7vs9_assembly_laod" src="https://user-images.githubusercontent.com/14172414/39742462-22a5df96-52d0-11e8-89a1-e7d93fa3be44.png">

If you do not use SOLR, MongoDB session state, why to keep the assemblies in the 'bin' folder?

***

## Let database read data faster

Sitecore system items (`core` database) are expected have `read` workload - ratio of system update operations is miserable. 

Sitecore [reads item data](http://keepsitecoresimple.blogspot.my/2016/03/sitecore-sql-performance.html) by ItemID, thus [introducing primary key](http://keepsitecoresimple.blogspot.my/2016/03/speeding-up-item-loading-in-sitecore.html) for ItemID in core database will simplify its task = faster executions:

<img width="913" alt="clustered_index_rocks" src="https://user-images.githubusercontent.com/14172414/39744461-f2b5644e-52d6-11e8-9b9e-516ffcf351f8.png">

The query capable of adding clustered indexes:

`CREATE UNIQUE CLUSTERED INDEX IX_ItemsID on Items(ID)`

`CREATE CLUSTERED INDEX IX_SharedFields_ItemID on SharedFields(ItemID)`

`CREATE CLUSTERED INDEX IX_UnversionedFields_ItemID on UnversionedFields(ItemID)`

`CREATE CLUSTERED INDEX IX_VersionedFields_ItemID on VersionedFields(ItemID)`

***

## Read less data

Sitecore has the concept of system items that are to be used for every request processing, examples:
* Devices
* Layouts
* Templates
* Home

In order to prevent concurrent SQL requests, we'll execute them as 'initial' prefetch.

The list of items is defined in `App_Config\Prefetch` folder - reducing the count of entries impacts the initial prefetch speed = startup performance.

## Operate with less data

Every Sitecore item has a few `system` fields:
* created/created by
* updated/updated by
* revision
* owner

Over 95% versionedFields in `core` database belong to system technical debt [query](https://github.com/mitikov/KeepSitecoreSimple/files/1982873/how_many_system_versioned_fields.sql.txt)
:

<img width="439" alt="tons_of_versioned_debt" src="https://user-images.githubusercontent.com/14172414/39745531-138b7cbe-52da-11e8-93bd-56f79693a60a.png">

Leaving only one versioned field (f.e. `created` time) will allow indicate item versions exist. 

***

## ASP.NET Compilations 

[ASP.NET defines basic compilation settings](https://msdn.microsoft.com/en-us/library/s10awwz0(v=vs.100).aspx) as:

* OptimizeCompilations - well explained [here](http://www.dnnsoftware.com/community-blog/cid/135019/a-small-webconfig-setting-that-can-save-you-development-time) and [here](https://blogs.msdn.microsoft.com/davidebb/2009/04/15/a-new-flag-to-optimize-asp-net-compilation-behavior/)
* Batch - compile a batch of pages instead of one [link](http://geekswithblogs.net/shahed/archive/2006/11/16/97240.aspx) - pay more once **vs** pay less multiple times

## NGen?

While JIT gives a flexibility of moving code between platforms, it still needs to be converted into machine commands specific to the end machine:
 
<img width="829" alt="jit_is_expencive" src="https://user-images.githubusercontent.com/14172414/39746157-1c9a883e-52dc-11e8-9a2c-867e6ba75c1d.png">

Should we have admin access, NGen largest assemblies will be beneficial for us:

<img width="655" alt="ngen" src="https://user-images.githubusercontent.com/14172414/39746656-91261bf4-52dd-11e8-96e0-0f90b3f80457.png">

## Sitecore configurations

A) Do we need xslWatcher/media upload watchers locally? no = remove from web.config

B) Do we use [ExM](https://doc.sitecore.net/email_experience_manager)? no -> disable it by 'exmEnabled:define' in web.config. It is quite costly as brings [Rebus](https://github.com/rebus-org/Rebus) with own threadpool & constant CPU pressure =\

C) Do we need diagnostic data? No = modify settings:
* name="Counters.Enabled" value="**false**"
* name="Statistics.CollectRenderingData" value="**false**" 

D) Do we need diagnostics? No = remove any processor having 'Diagnostics' in its name:

* processor type="Sitecore.Pipelines.HttpRequest.BeginDiagnostics, Sitecore.Kernel"
* processor type="Sitecore.Pipelines.HttpRequest.EndDiagnostics, Sitecore.Kernel"
* hook type="Sitecore.Diagnostics.HealthMonitorHook, Sitecore.Kernel"
* hook type="Sitecore.Diagnostics.MemoryMonitorHook, Sitecore.Kernel"
* processor type="Sitecore.Pipelines.Loader.ShowVersion, Sitecore.Kernel"

***

### Summary

The system performance is proportional to the number of operations it must complete.

Less work = faster;

More computing power = faster;

## Local improvements

* Image load 57.4 sec -> 26.7 sec (!)
* Total MSec JIT compiling : 13,2 -> 2,363 sec (!)
* Home page load -> faster tahn 30 sec for 'cold' start
* No **csc** recorded

We are only getting started.