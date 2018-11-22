## NuGet Package 

Add-ins can be deployed through [NuGet](http://nuget.org/) packages. 

 * The package should contain two weaver assemblies in the folders `netclassicweaver` and `netstandardweaver` to support both .Net Classic and .Net Core.
 * The package should contain a runtime library, compiled for every supported framework, under the `lib` folder.
 * The package should contain an MSBbuild .props file in the `build` folder that registers the weaver at compile time. 
   The name of the file must be  the package id with the `.props` extension. See [Addin Search Strategies](AddinSearchPaths) for details.
 * The id of the package and the name of the weaver assembly should be the same and be suffixed with ".Fody". 
   For example the [Virtuosity NuGet package](https://nuget.org/packages/Virtuosity.Fody/) is named `Virtuosity.Fody` and 
   contains the weaver assembly `Virtuosity.Fody.dll` and the run time assembly `Virtuosity.dll`.
 * The package should have a single dependency on **only** the [Fody NuGet package](https://nuget.org/packages/Fody/).  **Do not add any other NuGet dependencies as Fody does not currently support loading these files at compile time.**

Here is the contents of the  [Virtuosity NuGet package](https://nuget.org/packages/Virtuosity.Fody/)

![VirtuosityNuget.png](VirtuosityNuget.png)


See Also

 * [HowToWriteAnAddin](HowToWriteAnAddin)