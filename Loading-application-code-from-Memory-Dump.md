## INTRO

A memory dump represents all memory taken by the process at a set of time.

As the code (modules/assembles) to be executed must be loaded into process, there should be a chance to find them in a snapshot.

## Getting started

The entry point on travelling via memory snapshots is [SOS Debugging Extension](https://msdn.microsoft.com/en-us/library/bb190764(v=vs.110).aspx), and I would hope it has something might be useful for us: 

`SaveModule <Base address> <Filename>`

The command writes an image, which is loaded in memory at the specified address, to the specified file.

All is left to find a mystic `Base address` - place where module is located in memory.


To cut a long story short 'for_each_module' command is exactly what we need, thus resulting WinDBG script would look like:

`!for_each_module .if ($spat ("${@#ImageName}","*.exe")) { !SaveModule ${@#Base} C:\Dumps\${@#ModuleName}.exe } .else { !SaveModule ${@#Base} C:\Dumps\${@#ModuleName}.dll }`