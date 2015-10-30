### NerdyDuck.CodedExceptions Wiki
# Platforms and Packages
The project is aimed at two platforms:
- The **Universal Windows Platform (UWP)** for Windows&reg; 10 and later, to be used in Windows&reg; Store Apps and [Windows&reg; 10 IoT](https://dev.windows.com/en-us/iot).
- **Classic desktop applications** using .NET Framework 4.6.0 and later, for services and desktop clients.

To use the full potential of both platforms, while avoiding redundant duplication of code, the source code of all classes resides in the UWP project (*CodedExceptionsUniversal*) and is linked into the desktop project (*CodedExceptionsDesktop*), with the exception of some types that are specific to the individual platform, namely the *Configuration* namespace.
Differences between the platforms in shared types (mainly the ability to serialize classes in desktop applications) are included (or excluded) using the *WINDOWS_DESKTOP* and *WINDOWS_UWP* conditional compilation symbols.

#### How to get
- Use the NuGet package from my [MyGet](https://www.myget.org) feed: [https://www.myget.org/F/nerdyduck-release/api/v2](https://www.myget.org/F/nerdyduck-release/api/v2]). The package is designed to reference the assemblies matching your project type.
- If you need to debug the library, get the debug symbols from my [SymbolSource](http://www.symbolsource.org) feed: [http://srv.symbolsource.org/pdb/MyGet/nerdyduck/c789556a-0301-4af8-8f5b-a3bbc806645d](http://srv.symbolsource.org/pdb/MyGet/nerdyduck/c789556a-0301-4af8-8f5b-a3bbc806645d).
- Download the binaries from the [Releases](../../releases/) page.
- Clone the repository and compile the libraries yourself (see [Modifying the project](Develop) for requirements).

All packages contain the assemblies for both platforms, as well as IntelliSense XML files. The UAP assemblies are available for the x86, x64 and ARM platforms. The desktop assemblies are compiled for "any platform".