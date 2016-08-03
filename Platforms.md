### NerdyDuck.CodedExceptions Wiki
# Platforms and Packages
The project is aimed at three platforms:

- The **Universal Windows Platform (UWP)** for Windows&reg; 10 and later, to be used in Windows&reg; Store Apps and [Windows&reg; 10 IoT](https://dev.windows.com/en-us/iot).
- The **.NET Core 1.0** platform for platform independent projects, e.g. with ASP.NET Core.
- **Classic desktop applications** using .NET Framework 4.6.0 and later, for services and desktop clients.

To use the full potential of both platforms, while avoiding redundant duplication of code, the source code of all classes resides in the .NET Core project (*CodedExceptionsCore*) and is linked into the desktop and UWP projects (*CodedExceptionsDesktop*, *CodedExceptionsUniversal*), with the exception of some types that are specific to the individual platform, namely the *Configuration* namespace.
Differences between the platforms in shared types (mainly the ability to serialize classes in desktop applications) are included (or excluded) using the *WINDOWS_DESKTOP*, *WINDOWS_UWP* and *NETCORE* conditional compilation symbols.

#### How to get
- Use the NuGet package from my [MyGet](https://www.myget.org) feed: [https://www.myget.org/F/nerdyduck-release/api/v3/index.json](https://www.myget.org/F/nerdyduck-release/api/v3/index.json]). The package is designed to reference the assemblies matching your project type.
- If you need to debug the library, get the debug symbols from the same feed: [https://www.myget.org/F/nerdyduck-release/symbols/](https://www.myget.org/F/nerdyduck-release/symbols/).
- Download the binaries from the [Releases](../../releases/) page.
- Clone the repository and compile the libraries yourself (see [Modifying the project](Develop) for requirements).

All packages contain the assemblies for all platforms, as well as IntelliSense XML files. The UAP assemblies are available for the x86, x64 and ARM platforms. The desktop and core assemblies are compiled for "any platform".