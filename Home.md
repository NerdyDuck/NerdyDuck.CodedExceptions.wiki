# NerdyDuck.CodedExceptions Wiki
#### Exceptions with custom HRESULTs for .NET 4.5+ and UAP

### Motivation
In any larger software project, clearly identifying errors is very important.
It helps customer service representatives to communicate with customers seeking for help, or forwarding bugs to the developers.
Using a knowledgebase to find help for a problem is much easier if you can use a unique identifier as a search pattern instead of a (possibly even localized) error message.

Since .NET 1.0, the [`System.Exception`](https://msdn.microsoft.com/en-us/library/System.Exception.aspx) class and its derived classes contained the `HResult` property to provide a unique error identifier.
The framework uses it mainly for operating system related error codes.
As it had no publicly accessible setter, and the exception classes had no public constructor that allowed setting `HResult`, it was of little use for a developer to identify the exceptions in his own code, unless you did it the hard way, by overwriting the property entirely.
In .NET 4.5, things were improved, because `Exception.HResult` got a protected setter, which allowed developers to modify the property.
Still, there are no public constructors to set the property, so developers are forced to create their own exceptions, which may mean a lot of work.

To leverage the new behavior, and relieve the developer's burden, this project aims to provide a set of the most common exceptions, with constructors allowing to set the `HResult` value.
In addition, it provides tools to create standardized error codes, and to discover if an exception is able to provide custom error codes.

### The project
#### Platforms
The project is aimed at two platforms:
- The **Universal App Platform (UAP)** and **Universal Windows Platform (UWP)** projects for Windows 10 and later, to be used in Windows Store Apps and [Windows 10 IoT](https://dev.windows.com/en-us/iot).
- **Classic desktop applications** using .NET Framework 4.5 and later, for services and desktop clients.

To use the full potential of both platforms, while avoiding redundant duplication of code, the source code of all classes resides in the UWP project (*CodedExceptionsUniversal*) and is linked into the desktop project (*CodedExceptionsDesktop*), with the exception of some types that are specific to the individual platform, namely the *Configuration* namespace.
Differences between the platforms in shared types (mainly the ability to serialize classes in desktop applications) are included (or excluded) using the *WINDOWS_DESKTOP* and *WINDOWS_UWP* conditional compilation symbols.

#### Namespaces
Most classes reside in the *NerdyDuck.CodedExceptions* namespace.
Exceptions related to I/O operations can be found in the *NerdyDuck.CodedExceptions.IO* namespace.
The 'NerdyDuck.CodedExceptions.Configuration* namespace contains types to override facility identifiers of other assemblies (see [Using the library](#HowTo))

#### Types
Exceptions that represent the "enhanced" version of an existing framework exception are prefixed with "Coded".
If possible, the classes are derived from its corresponding framework exceptions, so it is easy to catch them even without the knowing the derived class.
The following code would catch a `CodedFormatException` as well as a `FormatException`:

```csharp
try
{
    // Your code here
}
catch (FormatException ex)
{
    // Do the error handling
}
```
#### Documentation
A class reference for the Wiki is planned.

#### Other projects in the solution
*CodedExceptionsNuGet* creates a NuGet package, (using the [NuGet Packager extension](https://visualstudiogallery.msdn.microsoft.com/daf5c6db-386b-4994-bdd7-b6cd52f11b72)) including the library for both the UWP and the desktop platforms, and a symbols NuGet package for use in a symbol server.
*CodedExceptionsDesktopTests* and *CodedExceptionsUniversalTests* provide complete unit tests for both platforms.

## <a name="HowTo"></a>Using the library
### Getting the assemblies
- Download the NuGet package from my [MyGet](https://www.myget.org) feed ([https://www.myget.org/F/nerdyduck-release/api/v2](https://www.myget.org/F/nerdyduck-release/api/v2])) in Visual Studio (2015 or newer).
The assemblies matching your project's platform are referenced automatically.
- Download the binaries from the [Releases](releases/) page. The zip file contains the binaries, symbols and IntelliSense xml files for all supported platforms.
- You can clone the repository and compile the libraries yourself. See [below](#Develop) for requirements and setup steps.

### <a name="FirstSteps"></a>First steps
You can create the exceptions right out of the box:
```csharp
using NerdyDuck.CodedExceptions;

public double Divide(double dividend, double divisor)
{
    if (divisor == 0.0)
    {
        throw new CodedArgumentOutOfRangeException(42, "divisor", divisor, "Divisor may not be 0.");
    }
    return dividend / divisor;
}
```
In this example, the ´HResult´ of the ´CodedArgumentOutOfRangeException´ thrown would be 42 (or hex 0x2a). That is surely a identifiable value, but not looking like a classic HRESULT value. According to [Microsoft](https://msdn.microsoft.com/en-us/library/cc231198.aspx), all HRESULTs start with 0x80, if it is a Microsoft error code, and 0xa0, if it is a custom error code. There are also standard non-error HRESULTs, but this projects is concerned with exceptions, that means errors.

### <a name="FacilityIds"></a>Facility identifiers
