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

Compare timings Sitecore 7.2 (72 assemblies) vs 9.0 (338 assemblies):

<img width="676" alt="7vs9_assembly_laod" src="https://user-images.githubusercontent.com/14172414/39742462-22a5df96-52d0-11e8-89a1-e7d93fa3be44.png">

If you do not use SOLR, MongoDB session state, why to keep the assemblies in the 'bin' folder?

What about other platform features ?!

***

## Let database read data faster