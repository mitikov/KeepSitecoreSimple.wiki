### Scenario

Your boss reports an issue, and gently asks you to fix it:

![scenario](https://cloud.githubusercontent.com/assets/14172414/19995528/13ea55ca-a293-11e6-986e-3326fe0e20b0.png)

### Initial analysis

You do not know the location of the button (real button in elevator, or virtual in web), but it should be a virtual one as you are most likely a Sitecore developer if reading the blog.

You hope the button to be located in the site you manage, as why would your boss contact you otherwise ?

### Conclusion 

You **definitely** need more contextual information to resolve the case.

## Automated data collection

[Sitecore Support Package Generator](https://marketplace.sitecore.net/en/Modules/Sitecore_Support_Package_Generator.aspx) saves the day, since it can collect tons of data fast.

![image](https://cloud.githubusercontent.com/assets/14172414/19995645/488900b4-a294-11e6-8ccb-d619c0535905.png)

**BONUS** The [Sitecore Diagnostics Toolset](https://github.com/Sitecore/Sitecore-Diagnostics-Toolset) application can analyze SSPG packages for FAQ issues (f.e. Sitecore configuration omissions, known issues symptoms), so you might just need to review the resulting report and the issue resolved :)

## WHEN WHAT SSPG Option needed

**Sitecore configuration** - **Always**

It`s a good practice to have a snapshot of Sitecore configuration before, and after deployment.

SIM has `Showconfig` tool (produces showconfig) without actually starting the Sitecore.

Thereby you can compare `fresh` merged configuration with an `old` one, or one from `clean` CMS via [WinMerge](http://winmerge.org/) to find either omissions, or `non-standard` setting values.

***

**Sitecore logs** - **Always**

Thanks to Sitecore prints all exceptions to log [SCLA](https://marketplace.sitecore.net/en/Modules/S/Sitecore_Log_Analyzer.aspx) with time filter should be used find clues.

![image](https://cloud.githubusercontent.com/assets/14172414/20163982/cc68ac1c-a73b-11e6-9701-5c971422b4b9.png)

***

**Sitecore counters** - **Not really**

In vast majority of setups Sitecore does not have either permissions, or counters not installed =\

***

**Sitecore version information** - **Always**

Fastest way to see if any hotfix is installed.

***

**IIS Pool info** - **Always**

Corrupted indexes, file-based caches in case `Maximum Worker Processes` is not 1; Random CMS restarts if recycling section is mis-configured:

![iis_settings](https://cloud.githubusercontent.com/assets/14172414/20163741/cf1538c4-a739-11e6-840d-b9a0a904a107.jpg)

***

**List of assemblies** - **Always**

It easy to overwrite newer assembly version by building VS project into `bin` folder with `Copy Local` set for project reference assembly (f.e. project references CMS 7.2 Update 2 assemblies, but an upgrade to 7.2 Update 6 was performed yesterday).

You expect to have CMS 7.2 Update 6, whereas obsolete logic from Update 2 is actually used =\

![copy_local](https://cloud.githubusercontent.com/assets/14172414/20003402/41c95bca-a2c1-11e6-96d3-260bf6410be6.jpg)

***

**Global.asax** - **Always**

The main application class that directs ASP.NET processing, good to see expected value there.

F.e. Having class not based on `Sitecore.Web.Application` would result in no Analytics data is flushed, as `SessionEnd` pipeline is launched there.

***

**Machine hardware info** - **Always**

You want to ensure Sitecore is not launched on [Pentium II](http://www.computerhope.com/jargon/p/p2.htm) :)


![image](https://cloud.githubusercontent.com/assets/14172414/20163902/347f577a-a73b-11e6-9980-730887ce9b98.png)


***
**Windows Event logs** - **Always**

Logs carry Sitecore shutdown reasons. More details in [Why does site recycle or crash from IIS logs](https://github.com/mitikov/KeepSitecoreSimple/wiki/Why-does-site-recycle-or-crash-from-IIS-logs) post.

***
**IIS Logs** - **Not really**

You can get different statistics on incoming requests via [Microsoft IIS Log Parser](https://www.microsoft.com/en-us/download/details.aspx?id=24659) with SQL-like. 

Logs are usually massive, and ought be collected when a site slowness, or hack attempts were reported

***

**Information about all sites in IIS** - **Not really**

For performance-related issues only. You want to ensure single box does not host 100500 sites :)

***

**File system permission** - **Not really**

Only in case a setup is new, and Logs report a lack of file system permissions.

***

**Copies of all assemblies in the /bin folder** - **Always**

Each Sitecore solution has some amount of customization, it is important to review the code in nearby areas to ensure it is not the culprit.

***

**Framework files** - **Not really**

Only in case a memory snapshot was collected, and should be analysed on [another machine](https://github.com/mitikov/KeepSitecoreSimple/wiki/Opening-Memory-Snapshots-generated-on-other-machines-locally)

***

**Upgrade history** - **Not really**

Needed only in case you have performed an upgrade recently.

***

**List of all files & hash codes** - **Always**

Compare with a data collected from `clean` Sitecore solution to locate any file differences (f.e. JS, or CSS)

Any browser markup, or javascript error might be provoked by an obsolete file presence.