### NerdyDuck.CodedExceptions Wiki
# Introduction

## Motivation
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
