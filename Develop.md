### NerdyDuck.CodedExceptions Wiki
# Modifying the project

#### Other projects in the solution
*CodedExceptionsNuGet* creates a NuGet package, (using the [NuGet Packager extension](https://visualstudiogallery.msdn.microsoft.com/daf5c6db-386b-4994-bdd7-b6cd52f11b72)) including the library for both the UWP and the desktop platforms, and a symbols NuGet package for use in a symbol server.
*CodedExceptionsDesktopTests* and *CodedExceptionsUniversalTests* provide complete unit tests for both platforms.
#### Documentation
The *CodedExceptionsDoc* project uses [Sandcastle help file builder](https://shfb.codeplex.com/) (SHFB) to compile a help website, a compiled help manual (*.chm), and markdown pages for the wiki on GitHub.



## Compiling the solution
The libraries receive a strong name during compilation, but the strong name key (*NerdyDuck.snk*) is not part of the repository.
So, compiling the solution without modification will fail. You can either specify your own strong name key, or remove strong naming altogether.
In any case, remember to update the `[assembly: InternalsVisibleTo("...")]` line in the *AssemblyInfo.cs* file in the *CodedExceptionsUniversal* project.
If you do not have the [Sandcastle help file builder](https://shfb.codeplex.com/) or the (NuGet Packager extension)[https://visualstudiogallery.msdn.microsoft.com/daf5c6db-386b-4994-bdd7-b6cd52f11b72] installed, deactivate the projects, if Visual Studio did not do this autmatically when loading the solution.
After that, compiling should work.

## Creating own exceptions
If you derive a new exception from an exception in the library, or create a new coded exception from scratch, you should remember the following steps:
- Decorate your new exception with the `CodedExceptionAttribute` to make clear that the exception provides custom error codes.
- To adhere Microsoft's coding conventions, implement the default constructors for exceptions, in addition to the constructors requiring the HRESULT as argument: a parameterless constructor, a constructor requiring a message, and a constructor requiring a message and an inner exception.
- If you create an exception for desktop applications, decorate the exception with the `SerializableAttribute`, create an appropriate constructor, and override the `GetObjectData` method, if necessary.
