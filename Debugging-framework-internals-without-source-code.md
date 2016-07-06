## Problem

Getting unexpected results produced by frameworks (f.e. parsing data and getting `Null`) is a common thing nowadays.

From a developer perspective it looks like:

 `I'm doing everything right.`

From framework development team it looks like:

 `No, you do not do it right. Your data hits this sanity check in 67th line and returns Null as incorrect input.`

![im-right-youre-wrong](https://cloud.githubusercontent.com/assets/14172414/16614654/fbee3dc6-43a4-11e6-8515-a5b2497635f0.jpg)


If only a developer that ran into a problem could [debug](https://en.wikipedia.org/wiki/Debugging) framework code execution step-by-step as if it was his own =\

## What stops us from debugging ?

A lack of [PDB files](https://msdn.microsoft.com/en-us/library/ms241903(v=vs.90).aspx) that hold debugging information is a main showstopper ( [Why PDB](http://stackoverflow.com/questions/3899573/what-is-a-pdb-file) and [Know PDB](http://www.codeproject.com/Articles/349076/Know-Program-Database-file-PDB) to have more information), and runtime optimizations.

PDBs are typically generated on compile time, however they can be re-created/re-generated from assembly itself.

Runtime optimization can be disabled by asking .NET to load assembly with debug data.

## Step Uno. Re-create PDBs

You can either use free [dotPeek](https://www.jetbrains.com/decompiler/features/) or not free [Reflector](http://www.red-gate.com/products/dotnet-development/reflector/). Lets take a closer look on a free tool first.

### Using dotPeek

1) Need to load **exact** assembly as referenced in project via `File -> Open:`

![dotpeek_right_reference](https://cloud.githubusercontent.com/assets/14172414/16612795/6628d606-439b-11e6-9971-b67b587cc44a.jpg)

Picking a different version then referenced in VS project will not allowed the re-generated PDB to be loaded during debugging.

***

2) Select [Generate PDB](https://www.jetbrains.com/help/decompiler/10.0/Generating_PDB_Files.html) on loaded assembly. Use a cache folder (f.e. `c:\symbols`) rather than solution `bin` to reuse PDB across multiple solutions:


![regenerate](https://cloud.githubusercontent.com/assets/14172414/16613143/47249752-439d-11e6-8d42-cffcb6a9cec3.jpg)


***

3) Setup [dotPeek to act as Symbol Server](https://www.jetbrains.com/help/decompiler/2016.1/Using_product_as_a_Symbol_Server.html) to generate PDBs on fly per debugger request ( [killer feature](https://en.wikipedia.org/wiki/Killer_feature) ):

![dotpeek_symbolserver](https://cloud.githubusercontent.com/assets/14172414/16613395/6d4e0340-439e-11e6-8008-b9fa03a3b823.jpg)


***

4) Let Visual Studio know about PDB cache folder, and Symbol Server:

![visual_studio_sympath](https://cloud.githubusercontent.com/assets/14172414/16613578/5a1a9cd8-439f-11e6-8295-b91377ace9a2.jpg)

***

5) Disable [runtime optimizations](https://msdn.microsoft.com/en-us/library/9dd8z24x(v=vs.110).aspx) by putting a `*.ini` file with same name as assembly ( in our case `Sitecore.Kernel.ini` ) with following content:

> [.NET Framework Debugging Control]

> GenerateTrackingInfo=1

> AllowOptimize=0

It will allow to disable a part of code translation optimizations thereby enable watching values of local variables.

***

6) Attach to running process, and load assembly symbols via `Debug -> Windows -> Modules -> Right click on correct assembly -> load symbols`. You can ask VS to load symbols automatically each time:

![load_symbols](https://cloud.githubusercontent.com/assets/14172414/16613904/07cb5da8-43a1-11e6-9846-aafeb11640a2.jpg)

If assembly is shown as optimized, create `ini` file in the folder where assembly was loaded from, and restart application.

**NOTES** I have disabled [shadowCopyBinAssemblies](https://msdn.microsoft.com/en-us/library/ms228159(v=vs.85).aspx) in a local solution to speedup application start a bit. 

Your assembly would be loaded from a `%windows%\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\` folder, thus `ini` file ought be added there.

### Results with dotPeek

Having PDBs loaded, and optimization disabled allows debugger to inspect framework internal code flow, thereby understanding the output produced:

[![summary](https://cloud.githubusercontent.com/assets/14172414/16614357/63aa2dbe-43a3-11e6-80fa-3a9cdee52015.jpg)](https://cloud.githubusercontent.com/assets/14172414/16614357/63aa2dbe-43a3-11e6-80fa-3a9cdee52015.jpg)

### Using Reflector 

The only difference is that Reflector has VS plugin that allows to generate PDB from VS interface:

![reflector](https://cloud.githubusercontent.com/assets/14172414/16614460/f4f591b4-43a3-11e6-91b8-86d2dd18c062.jpg)

And will automatically put PDBs into `%app_data%\Local\Red Gate\.NET Reflector 9\Cache\` folder. 

Thereby you need to put this folder as PDB source for VS.