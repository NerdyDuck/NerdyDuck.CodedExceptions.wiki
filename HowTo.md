### NerdyDuck.CodedExceptions Wiki
# How to Use

In this document:
- [Namespaces](#Namespaces)
- [Types](#ExceptionTypes)
- [First Steps](#FirstSteps)
- [HRESULTs and facility identifiers](#HRESULTS)

#### <a href="#Namespaces"></a>Namespaces
Most classes reside in the *NerdyDuck.CodedExceptions* namespace.
Exceptions related to I/O operations can be found in the *NerdyDuck.CodedExceptions.IO* namespace.
The *NerdyDuck.CodedExceptions.Configuration* namespace contains types to override facility identifiers of other assemblies.

#### <a href="#ExceptionTypes"></a>Exception Types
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

#### <a name="FirstSteps"></a>First steps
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
In this example, the `HResult` of the `CodedArgumentOutOfRangeException` thrown would be 42 (or hex 0x2a). That is surely a identifiable value, but not looking like a classic HRESULT value.

#### <a name="HRESULTS"></a>HRESULTs and facility identifiers
According to [Microsoft](https://msdn.microsoft.com/en-us/library/cc231198.aspx), the five highest bits are flags that specify if the HRESULT is an error code and if it originates from a Microsoft application (and three bits that do not concern .NET applications). Due to those 5 bytes, almost all Microsoft error codes start with 0x8..., and custom error codes should start with 0xa... . There are also standard non-error HRESULTs, but this projects is concerned with exceptions, that means errors.

The following 11 bits specify the facility, that is the origin of the error. This may represent a whole application, or a specific assembly. You may as well split up the 11 bits again into an application and an assembly part (as I usually do). In the *CodedExceptions* project this part is called _Facility identifier_. The value may range between 0 und 2047 (2^11).

The lower 16 bits are used for the individual error code. It's up to you if you prefer to assign a new error code for every exception you throw, or if you use the same code for similar errors in different places of your code. You've got 65,535 possible codes, that should be sufficient for any approach.



### <a name="FacilityIds"></a>Facility identifiers
Sorry, currently only C# is supported, but I'm sure you can port the code into the language of your choice.
Also, the package adds a line of code to your *AssemblyInfo.cs/.vb* file (at least two languages supported!).
The first thing to do, if you want to use standardized HRESULT values, is to modify the new line in your *AssemblyInfo* file.

```csharp
// [assembly: NerdyDuck.CodedExceptions.AssemblyFacilityIdentifier(0x0000)]
```

Uncomment the line, and change the argument of the `AssemblyFacilityIdentifierAttribute` to a value between 0 and 2047.
This value is used to fill the lower bits of the higher two bytes of the HRESULT value if you use the `Errors.CreateHResult` method.
An example:

*AssemblyInfo.cs*
```csharp
[assembly: NerdyDuck.CodedExceptions.AssemblyFacilityIdentifier(0x0305)]
```

*In your code:*
```csharp
int i = Errors.CreateHResult(0x42);
// Value of i is 0xa3050042
// All custom HRESULT values begin with 0xa, followed by the facility identifier (0x305), and the individual error code (0x0042).
```

See [here](https://msdn.microsoft.com/en-us/library/cc231198.aspx) for more information on standard-conform HRESULT values.

Finally, an example on how to use the resulting HResult value in an exception:
```csharp
using NerdyDuck.CodedExceptions;

public double Divide(double dividend, double divisor)
{
    if (divisor == 0.0)
    {
        throw new CodedArgumentOutOfRangeException(Errors.CreateHResult(0x17), "divisor", divisor, "Divisor may not be 0.");
    }
    return dividend / divisor;
}
```

But there is no explicit need to adhere to Microsoft's HRESULT format. If you prefer simple numbers, just use the exceptions without using the `Errors` class (you can simply delete the file if you don't plan to use it):

```csharp
using NerdyDuck.CodedExceptions;

public double Divide(double dividend, double divisor)
{
    if (divisor == 0.0)
    {
        throw new CodedArgumentOutOfRangeException(42, "divisor");
    }
    return dividend / divisor;
}
```

If you need to know whether the exception may include a custom error code, include the *NerdyDuck.CodedExceptions* namespace in a `using` directive, and use the extension method for the `Exception` class:

```csharp
using NerdyDuck.CodedExceptions;

...

try
{
    // Your code here
}
catch (Exception ex)
{
    if (ex.IsCodedException())
    {
        Console.WriteLine("Custom error code: 0x{0:x}", ex.HResult);
    }
}
```

If you need to determine if a value is a custom error code, and not a Microsoft exception, use the `HResultHelper.IsCustomHResult` method.

### Overriding facility identifiers
TODO
If you have two libraries that use the same facility identifier (maybe a third-party library, where you cannot simply change the attribute) you can change the facility identifier using the app.config.
For information about the usage, please consult the section for the *NerdyDuck.CodedExceptions.Configuration* namespace in the project wiki or the documentation created by the project.